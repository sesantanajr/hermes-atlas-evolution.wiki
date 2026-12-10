# Security, Hardened Runtime Guard & CLI Reference

**English** · [Español](Seguridad-y-Comandos) · [Português (Brasil)](Seguranca-e-Comandos) · [Wiki Home](Home)

## 1. Security & Privacy Boundaries (`0.14.3`)

- **Zero conversation content stored:** Prompts, messages, tool arguments, and raw log lines never enter SQLite. Only counters, filtered 32-char identifiers, intra-turn CLI recovery program names (`recovery_daily`), hashed session IDs, lessons, decisions, and `<= 300`-char redacted reflector excerpts (14d) are stored under `<profile>/evolution/` (`0700` / `0600`).
- **Zero credentials touched:** Never reads, stats, or backs up `.env`, `*.env`, or `auth.json`. Opens `state.db` strictly via `?mode=ro` URI (Hermes Rule HX015). Child processes strip `HERMES_YOLO_MODE`, `HERMES_YOLO`, and `HERMES_ACP_AUTO_APPROVE`.
- **Memory restore threat scanning (`0.14.3`):** `memory_care.restore` checks Hermes 1.0's `_scan_memory_content` guard (`unsafe_content`) before restoring any backup entry.
- **Operator-only decisions & config trust boundary:** CLI approvals/undo/settings verify `/proc` ancestry, cgroups, and session env vars so an agent shell is always refused. Unauthenticated dashboards stay strictly read-only. Trust-widening settings count **only** from `config.yaml`, never from `<profile>/evolution/settings.json`.
- **Hardened Runtime Guard (`guard.py`, `0.14.3`):** Inspects up to `8` nested shell/interpreter levels in `< 0.7 s`, including quote-aware balanced nested command substitutions, allowing benign `kill -0` probes while blocking inline interpreter (`python -c`, `node -e`, `ruby -e`, `perl -e`) lethal `kill` and protected-path deletion calls, and blocking agent-invoked mutating `hermes evolution` subcommands.

![Settings tab in v0.14.3 showing Mode, fleet_managed, and overlay_pins](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-settings-en.png)

## 2. Quick Command Cheat Sheet

`hermes -p <profile> evolution <command> [--lang en|pt] [--format md|json]`

| Command | Summary |
|---|---|
| `evolution` / `evolution menu` | 15-screen interactive operator menu (`status` in pipes/agent shells) |
| `evolution status` | Attention items, 5-part Evolution Index (`0–100`) & drivers, hook `p50`/`p95`, health |
| `evolution fleet [show \| check \| auto \| report \| schedule]` | Multi-profile table, Auto-for-all switch, 24h report, daily cron |
| `evolution report [--days 7]` | Weekly digest vs. prior period |
| `evolution learn` | Immediate learning pass |
| `evolution lessons [list \| review \| approve \| retire \| add \| export \| import]` | Manage and share lessons (`%/call` or `/day` basis) |
| `evolution proposals [list \| approve <id> \| reject <id>]` | Review and apply reversible proposals |
| `evolution decisions [list \| undo <id>]` | Audit trail and one-step undo |
| `evolution environment [show \| scan \| catalog]` | Cross-profile plugin/skill audit & 51-hook AST zero-conflict scan |
| `evolution care [check \| doctor \| pm-doctor \| fix \| gc \| fix-gateway \| undo-gateway]` | Hermes health checks & gateway unit repair |
| `evolution update [--all \| --list \| --install-missing]` | Update plugin across profiles via Hermes' own commands |
| `evolution system [check \| plan \| upgrade \| repair \| report]` | Root-only Debian/Ubuntu `apt` planning, upgrade & recovery |
| `evolution owner` · `skills` · `experiments` · `usage` · `schedule-digest` | Chat ownership, skill churn, verdicts, cost & weekly cron |
