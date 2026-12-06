# Security, Privacy & Command Reference

**Atlas Evolution** is engineered to run inside Hermes Agent under strict security boundaries: zero network access of its own, zero credential contact, and strict operator-only control over decisions and protections.

---

## 1. Security & Privacy Guarantees

- **Zero own network & zero telemetry:** the plugin opens no network connections of its own and never self-updates. New code arrives solely through Hermes' own `plugins install` / `plugins update`.
- **Zero credential file contact:** `.env`, `*.env`, and `auth.json` are never opened, read, or even touched with `stat`/`lstat`.
- **Zero conversation text stored:** prompts, messages, and tool arguments never enter `evolution.sqlite3` (`0600` inside a `0700` directory). When the reflector is on, at most one scrubbed (`<= 300`-char) error excerpt per untemplated owner failure is kept for up to 14 days.
- **Strict operator boundary:** only the operator (in an interactive terminal outside the agent's process tree, or logged into a password/OAuth-authenticated dashboard with `X-Atlas-Evolution: 1`) can approve lessons, apply proposals, or widen settings. Agent-writable `settings.json` can only narrow; trust-widening keys (`mode`, `tool_hints`, `agent_tools`, `owner_sender_ids`, `owner_platforms`, `runtime_guard: false`, `reflector_daily_limit > 6`) count exclusively from Hermes' `config.yaml`.
- **Clean child environments:** child commands strip approval-bypass variables (`HERMES_YOLO_MODE`, `HERMES_YOLO`, `HERMES_ACP_AUTO_APPROVE`, etc.).

---

## 2. Runtime Guard (`pre_tool_call`)

Enabled by default (except under `plugins.isolation: host`, where it stays off so a host crash can never block tools), the guard inspects terminal commands up to 8 nesting levels (`bash -c`, `eval`, `$(...)`, `systemd-run`, `watch`, `busybox`, here-docs, `python -c`) in under `0.7 s` and blocks three accident classes:

1. **`gateway_stop`:** agent commands that would stop, restart, or kill `hermes-gateway` (`systemctl`, `pkill`, `kill`, `hermes gateway restart|stop`).
2. **`runtime_removal`:** deleting, moving, truncating, or changing permissions on the running Python interpreter, Hermes' source tree, `.hermes` root, or the profile directory.
3. **`plugin_settings`:** agent attempts to disable/remove `hermes-atlas-evolution` or rewrite `config.yaml` / `plugins.entries.hermes-atlas-evolution`.

---

## 3. Quick Command Reference

Run `hermes -p <profile> evolution <command>` (`--lang en|pt`, `--format md|json`):

| Command | Purpose |
|---|---|
| *(none)* / `menu` | Opens the 15-screen interactive terminal menu (prints `status` in agent shells or pipes). |
| `status` | Full profile snapshot: Needs attention, Evolution Index (`0–100`), prioritized next steps, hook latency in ms, health, and profiles. |
| `report [--days N]` | `N`-day comparative digest (`7` by default), separating profile plugins from Hermes' bundled plugins. |
| `learn` | Runs one learning pass immediately. |
| `lessons list \| review \| approve <id> \| retire <id> \| add \| export \| import` | Manages lessons and exports/imports packs across profiles. |
| `proposals list \| approve <id> \| reject <id>` | Lists and applies proposals (automatically scoping `-p <profile>` on named profiles). |
| `decisions list \| undo <id>` | Full manual and automatic decision log with step-by-step undo. |
| `fleet [show \| check \| report \| schedule]` | Consolidated view of all profiles, post-update drift, gateway memory, and daily no-agent schedule. |
| `fleet auto [status \| on \| off]` | Enables or reverts Auto mode across every profile at once. |
| `environment [show \| scan \| catalog]` | Scans plugins, real conflicts, `+local` builds, unused/duplicate skills, and Hermes' catalog. |
| `care [check \| doctor \| pm-doctor \| fix \| gc \| fix-gateway \| undo-gateway]` | Safe Hermes health checks, cleanup, and gateway systemd unit repair/undo. |
| `update [--all \| --profiles a,b] [--install-missing] [--list] [--yes]` | Updates the plugin across selected profiles via Hermes' own CLI. |
| `system [check \| plan \| upgrade \| repair \| report]` | Operator-initiated Debian/Ubuntu (`apt`) system updates as root. |
| `schedule-digest [--deliver <target>]` | Schedules the weekly no-agent digest (staggered across named profiles). |
| `owner`, `usage`, `skills`, `experiments` | Chat owner configuration, model/tool cost accounting, skill churn, and before/after verdicts. |
