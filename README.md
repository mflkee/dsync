# dsync

**Multi-machine dotfiles & project sync across your fleet — git-driven, hub-coordinated, no public SSH needed.**

[![CI](https://github.com/mflkee/dsync/actions/workflows/ci.yml/badge.svg)](https://github.com/mflkee/dsync/actions/workflows/ci.yml)
[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Crates.io](https://img.shields.io/badge/crates.io-soon-orange.svg)](https://crates.io)

`dsync` keeps the same git repos (dotfiles, configs, projects) in sync across all
your machines. It runs inside your private network (NetBird, Tailscale, WireGuard,
a VPN, or a VPS) and never exposes SSH to the public internet.

```
┌──────────────┐   QUIC    ┌──────────────┐        ┌──────────────┐
│  desktop     │ ────────▶ │   hub        │ ──────▶ │  notebook    │
│  (client)    │           │ (coordinator)│  SSH    │  (client)    │
└──────────────┘           └──────┬───────┘        └──────────────┘
         ▲                        │                    ▲
         └── git push/pull ───────┴── git pull + post_pull hooks
```

## Why dsync?

- **Fleet-wide, not single-host.** chezmoi/yadm/dotbot sync *one* machine.
  `dsync` *pushes a change once* and the hub triggers `git pull` + `post_pull`
  on every other machine in your fleet.
- **No public SSH, no cloud agent.** All traffic stays inside your private mesh.
- **Just git underneath.** Each project is a normal git repo (GitHub, Gitea,
  cgit, or a bare repo on the hub). Content transport is battle-tested git;
  `dsync` adds the orchestration.
- **Zero learning curve for dotfiles.** `dsync init` sets everything up for you
  — it can even install and drive [chezmoi](https://www.chezmoi.io/) under the
  hood, so you never have to learn a second tool.
- **Guard rails on top of plain git pull:** shell-quoted remote commands, hard
  SSH timeouts so dead machines can't hang the hub, atomic state storage.

## Quickstart

```sh
# Install (crates.io): soon
cargo install dsync            # or: cargo install --git https://github.com/mflkee/dsync

# Walk through setup: machine name, hub address, machines, projects, scheduler
dsync init

# Push your state to the hub — the hub then pulls + applies on all other machines
dsync push

# See what happened anywhere
dsync status
dsync doctor
dsync tui
```

## Commands

| Command | Description |
|---------|-------------|
| `dsync init` | Interactive setup wizard (machine, hub, remotes, projects, scheduler) |
| `dsync push [machine]` | Commit local changes, push to git origin, notify hub. Also captures live dotfile edits (see `dsync capture`) |
| `dsync capture <path>...` | Instant capture of chezmoi-managed live files (or `~/dotfiles` source edits) into dotfiles repo, then push fleet state — no `chezmoi edit` needed |
| `dsync pull [machine]` | Fetch fleet state from the hub |
| `dsync status` | Show online/offline machines, their sync state, last per-project SSH-pull outcomes, hub version and local state (seq/failing/dead-letter). `--json` for monitoring |
| `dsync state list` | Local non-git state index: seq, failing items, dead letters |
| `dsync state retry [channel:key]` | Re-queue dead-letter items for the next pull |
| `dsync deploy --machine <m> [--project <p>] [--force]` | Deploy a project (or all applicable) on a machine now via the hub; `--force` bypasses change-detection |
| `dsync doctor` | Diagnose config, SSH keys, hub auth token, SSH host trust, network, hub reachability, hub/client version drift, state store, orphan tmp files, opencode V1/V2 |
| `dsync tui` | Full TUI: dashboard, projects, machines, doctor, log, config editor |
| `dsync hub` | Run the hub daemon (QUIC server + SSH-pull coordinator) |
| `dsync watch` | Background sync loop (poll+push+pull on an interval) |
| `dsync trust list` / `rm <addr>` | Manage trusted hub fingerprints (TOFU) |
| `dsync trust ssh list` / `rm <host:port>` | Manage trusted SSH host keys the hub uses for pulls |
| `dsync bot` | Telegram bot: exec / shell / opencode commands on fleet machines |
| `dsync dotfiles ...` | chezmoi wrapper: `add`, `apply`, `diff`, `status`, `edit` |

## Config

`dsync` looks for `dsync.toml` (repo-local), `~/.config/dsync/dsync/config.toml`,
or `/etc/dsync/config.toml` — in that order.

```toml
config_version = 1

[machine]
name = "desktop"

[hub_connect]
address = "100.89.126.211:42069"   # hub inside your private network
token = "67c6f0a1..."              # per-machine token issued by the hub ([hub] tokens)

[projects.dotfiles]
path = "~/dotfiles"
branch = "main"
machines = ["desktop", "notebook", "server"]
post_pull = "chezmoi apply --force"

[projects.dsync]
path = "~/projects/dsync"
branch = "main"
machines = ["desktop", "notebook", "server"]
# rebuild the client and (if this machine runs the hub) schedule a hub restart
post_pull = "bash ~/projects/dsync/scripts/post-pull.sh"

# Auto-discovery: любая новая папка с .git в root анонсируется флоту при push —
# hub клонирует её на машины без каталога (bootstrap), дальше обычный pull.
# exclude — имена (скретч/учёба), которые не раскатываются. Автокоммит
# «project sync: …» остаётся только за явными [projects.*].
[auto_projects]
root = "~/projects"
branch = "main"
machines = ["desktop", "notebook", "server"]
exclude = ["rustlings", "git-tutorial", "study"]

[remote.desktop]
host = "192.168.1.10"
port = 22
user = "me"

# When running the hub on this machine:
[hub]
bind = "0.0.0.0:42069"
data_dir = "~/.local/share/dsync-hub"
# Per-machine auth tokens (required; the hub refuses to start without them):
tokens = { "desktop" = "67c6f0a1...", "notebook" = "9f2b8c1d...", "server" = "d4a71e03..." }
max_message_size = 8388608        # 8 MiB request cap
max_concurrency = 32              # in-flight pulls/tasks bound
retention_days = 30               # prune machines not seen for N days (0 = never)
pull_retries = 2                  # extra SSH-pull attempts after the first (backoff 5s·2ⁿ, cap 60s)
pull_timeout_secs = 300           # exec window for `git pull && post_pull` (builds!) — connect stays 30s
pull_only_on_change = true        # skip a pull when that commit is already deployed there
offline_skip_after_secs = 2700    # don't SSH into machines silent for >45 min (0 = always)
state_pull_page_bytes = 6291456   # page size for state_pull (6 MiB)

# Non-git fleet state (tmux snapshot + opencode sessions) — synced via the hub.
# tmux layouts are per machine (the item key is the machine name): a machine
# never applies another machine's snapshot to its live tmux.
[state]
tmux = true
tmux_restore = false              # auto-restore into the LIVE tmux — off; use prefix+Ctrl-r
retry_limit = 3                   # apply attempts before an item goes to dead-letter
# [state.opencode]
# projects = ["~/projects/mushroomwars"]  # default: all [projects.*]
# projects = []                           # explicit off: neither export nor apply
```

### Web panel

`web/` — локальная Next.js-панель (BFF над `dsync` CLI): Dashboard, Machines,
Projects, State, Doctor, Activity, Settings. Запуск: `cd web && pnpm install &&
pnpm dev` → `http://127.0.0.1:3133`. Действия выполняются фоновыми задачами;
`dsync deploy` требует proto 3. Подробности — `web/README.md`.

### Machine-readable output (`--json`)

Diagnostic commands emit exactly one JSON document on stdout; logs go to
stderr, so pipes stay parseable. Every document has an integer
`schema_version` (currently `1`); fields may be added within a schema version,
while removals/renames bump it.

```bash
dsync status --json | jq -r '.machines | to_entries[] | "\(.key) \(.value.online) \(.value.version)"'
dsync doctor --json | jq -r '.checks[] | select(.status != "ok") | "\(.id): \(.status)"'
dsync state list --json | jq '.dead_letters'
```

- `status --json`: `client_version`, `hub_version`, `machines` (online, last
  push/seen, version, per-project pull outcomes) and `local_state`
  (`seq`, `applied`, `failing`, `dead_letter`).
- `doctor --json`: `checks[]` with stable `id`, `label`, `status`
  (`ok|warn|fail|skip`), optional `detail`/`error`; exit code is non-zero only
  when at least one check is `fail`.
- `state list --json`: local index `seq`, `applied`, `failures[]`,
  `dead_letters[]` — metadata only, never payloads or secrets.

On failure stdout stays empty, the reason goes to stderr, and the exit code is
non-zero.

### State sync troubleshooting

The hub stores non-git state as immutable payloads with a global `seq`; each
client keeps its own cursor in `~/.local/share/dsync/state.json`. Pulls are
paginated by bytes, and already-applied items are skipped, so retries cannot
re-trigger a `tmux-resurrect restore` or re-import a session.

If an item cannot be applied (e.g. `opencode session import` is unavailable —
opencode **V1** at `/usr/bin/opencode` instead of V2 in `~/.opencode/bin`), it
is attempted `retry_limit` times and then parked in a dead-letter list — one
poison item no longer blocks the whole channel or forces re-downloading the
store every cycle.

```bash
dsync state list            # seq, applied, failing, dead-letter items + reasons
dsync state retry           # re-queue all dead letters
dsync state retry opencode:ses_abc   # or a single item
dsync doctor                # also checks the opencode binary for `session import`
```

Each project's git `origin` is where content actually lives (your GitHub/Gitea
repo, or a bare repo on the hub). The hub only coordinates: it records each
machine's state and triggers SSH pulls with `post_pull` hooks. Since v0.1 the
pull command is clone-if-missing: machines without the project directory get a
`git clone` from the origin URL reported by the pushing machine (bootstrap),
machines that have it get `git pull --rebase --autostash` (WIP is stashed and
restored, never lost).

## Capturing live dotfile edits (no `chezmoi edit`)

Plain `git add/commit` only sees changes **inside repos**. Editing a live file
like `~/.zshrc` or `~/.config/nvim/init.lua` never touches the `dotfiles` repo,
so it used to go nowhere. `dsync` fixes that by driving chezmoi under the hood:

- **Periodic (catches anything — bash, sed, scripts, nvim):** every `dsync
  push` / `dsync watch` compares sha256 of live files against a snapshot
  (`~/.local/share/dsync/capture-state.json`) and `chezmoi re-add`s whatever
  changed before committing. Edits to `~/dotfiles/dot_config/...` sources are
  `chezmoi apply --force`-d locally so the live file follows immediately.
- **Instant:** an optional nvim `BufWritePost` hook calls `dsync capture <path>`
  on save, so the fleet gets the change right away.

Behavior controls in `[capture]` (all optional):

```toml
[capture]
watch   = ["~/.zshrc", "~/.config", "~/.local/bin"]   # default: all chezmoi-managed files
exclude = ["~/.config/ghostty/themes"]                # never auto-captured
```

Skipped by default: files whose source ends `.tmpl` (template output — edit the
template instead), generated `~/.local/share/applications`/themes, media
(`~/Pictures`), nested git repos, and anything not managed by chezmoi so
`dsync capture` never pollutes the dotfiles repo with random project files.

## Running the hub

```sh
dsync hub          # foreground
# or as a service: systemd user unit (Linux), LaunchAgent (macOS),
# Task Scheduler (Windows), or plain `dsync watch`-driven loop
```

The hub needs SSH access to every machine (an `ed25519` key is generated by
`dsync init` if missing; install the public key on each target). It also needs
`[hub] tokens` for every machine in the fleet — the hub will not start without
them (run `dsync init` with the hub role to generate the map).

## Security: trust on first use (TOFU)

The hub runs a self-signed QUIC/TLS certificate (persisted in its data dir, so
the fingerprint is stable across restarts). Clients use **TOFU**: the first
connection remembers the hub's certificate fingerprint in
`~/.local/share/dsync/known_hosts.toml`, every later connection verifies it.

- A changed fingerprint (new hub, reinstall, or MITM) **fails the connection**
  with an actionable error instead of silently accepting.
- Manage trust: `dsync trust list` shows known fingerprints,
  `dsync trust rm <addr>` forgets one (next connect re-trusts).
- `dsync doctor` reports whether the configured hub is already trusted.
- Want real CA-verified TLS instead? Point `[hub] cert` / `[hub] key` at a
  certificate issued by a CA you trust — the client still requires the
  fingerprint to match unless you remove the entry.

## Security: hub token auth

Every request the hub serves is authenticated with a **per-machine token**:

- `[hub] tokens = { "<machine>" = "<token>", ... }` on the hub
  (`dsync init` with the hub role generates them); the hub **refuses to start**
  if the map is missing or empty.
- Each client carries its token in `[hub_connect] token` and sends it on every
  `push` / `pull` / `status` request. Unknown machines and wrong tokens get an
  explicit `authentication failed` error and change nothing on the hub.
- Comparison is constant-time (SHA-256 + `subtle::ConstantTimeEq`); tokens are
  never logged, printed by `status`, or shown in the TUI.

> **Migration to v2 auth (breaking):** once the new hub binary is deployed,
> the old clients without tokens are rejected.
> 1. On the hub host: stop `dsync-hub.service`; add `[hub] tokens` (run
>    `dsync init` with the hub role, or write the map by hand) and note the
>    client tokens.
> 2. Deploy the new `dsync-hub` binary and start the service — it only accepts
>    config with tokens, so the config must be correct first.
> 3. Deploy the new `dsync` client and add `[hub_connect] token` to each client
>    config. If you manage configs with chezmoi, ship the token via an
>    `age`-encrypted secret (never commit it).
> 4. Verify: `dsync doctor` (auth + trust) → `dsync push` → hub triggers pulls
>    → `dsync status` / TUI shows pull outcomes.
> 5. Rollback: redeploy the previous binaries; the additive schema means the old
>    binary ignores the new fields.

## Security: SSH host-key trust for hub pulls

The hub logs into fleet machines over SSH to run `git pull` + `post_pull`.
Like the QUIC layer, it does not blindly accept host keys: after a successful
first pull it records each `host:port` fingerprint in
`~/.local/share/dsync-hub/ssh_known_hosts.toml` and verifies it on later pulls.

- **First contact (TOFU):** trusted, fingerprint persisted after the pull
  succeeds (never after a failed auth or unreachable host).
- **Unchanged key:** accepted silently.
- **Changed key:** the pull **fails** with a clear *stored vs presented*
  message (new machine, reinstall, or MITM). Accept a legitimate change with
  `dsync trust ssh rm <host:port>` (next pull re-trusts).
- `dsync trust ssh list` shows stored fingerprints; `dsync doctor` reports the
  trust state per configured remote (trusted / untrusted-first-contact / mismatch).

## Running on Android (omalauncher, proot)

dsync builds and runs inside [omalauncher](https://github.com/SimonSchubert/omalauncher) —
an Arch Linux ARM userland under proot, i.e. no systemd, no `CAP_NET_ADMIN` and no
usable `/dev/net/tun`. Measured on a phone (aarch64, 8 cores):

| Step | Result |
|---|---|
| `cargo build --release` | ~4.3 min cold, 21 MB binary |
| `cargo test --release` | all pass, incl. `tests/quic_e2e.rs` (hub↔client over QUIC on loopback) |
| local hub + client on `127.0.0.1` | works — loopback UDP is available |

So editing, building, unit tests and loopback integration tests are fine; a phone is a
usable development machine for dsync.

What does **not** work there is being a live fleet peer:

- WireGuard needs a TUN device and `CAP_NET_ADMIN`, neither of which proot grants.
- Userspace mode (`NB_USE_NETSTACK_MODE=true` with NetBird, SOCKS5 listener) carries
  **TCP only** — SSH, git and HTTP work, but the hub speaks QUIC/UDP, so `push`, `pull`
  and `watch` cannot reach it.
- ICE cannot enumerate interfaces there either (`netlinkrib: invalid argument`), so peer
  discovery falls back to relays, which is fragile.

To make a phone a real peer, give it a proper tunnel outside proot — e.g. the NetBird
Android app (one VPN slot, so it replaces any other VPN) or a plain LAN route — and
keep the Linux side on that network namespace.

Without systemd, run the loop in a terminal that stays open:

```bash
dsync watch --interval 900
```

## Requirements


- Rust 1.80+ to build; git + an SSH server on target machines at runtime.
- Works on Linux, macOS, Windows.

## License

MIT. See [LICENSE](LICENSE).