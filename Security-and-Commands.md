# Security, Runtime Guard & CLI Reference

**English** · [Español](Seguridad-y-Comandos) · [Português (Brasil)](Seguranca-e-Comandos) · [Wiki Home](Home)

## 1. Security & Privacy Boundaries

- **Zero conversation content stored:** Prompts, messages, tool arguments, and raw log lines never enter SQLite. Only counters, filtered 32-char identifiers, hashed session IDs, lessons, decisions, and `<= 300`-char redacted reflector excerpts (14d) are stored under `<profile>/evolution/` (`0700` / `0600`).
- **Zero credentials touched:** Never reads, stats, or backs up `.env`, `*.env`, or `auth.json`. Child processes always strip `HERMES_YOLO_MODE`, `HERMES_YOLO`, and `HERMES_ACP_AUTO_APPROVE`.
- **Operator-only decisions:** CLI approvals/undo/settings verify `/proc` ancestry, cgroups, and session env vars so an agent shell is always refused. Unauthenticated dashboards stay strictly read-only and mask non-template lesson text.
- **Config trust boundary:** Trust-widening settings (`mode` != `manual`, `runtime_guard: false`, `tool_hints: true`, `agent_tools: true`, `owner_*`, `reflector_daily_limit > 6`, `overlay_pins`) count **only** from `config.yaml`, never from `<profile>/evolution/settings.json`.
- **Runtime Guard (`guard.py`):** Blocks agent terminal commands (up to `8` nested shell/interpreter levels in `< 0.7 s`) that would stop/kill the gateway, delete/overwrite Hermes or its Python runtime, or disable this plugin.

![Settings tab in v0.14.2 showing Mode, fleet_managed, and overlay_pins](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/panel-settings-en.png)

## 2. Quick Command Cheat Sheet

`hermes -p <profile> evolution <command> [--lang en|pt] [--format md|json]`

| Command | Summary |
|---|---|
| `evolution` / `evolution menu` | 15-screen interactive operator menu (`status` in pipes/agent shells) |
| `evolution status` | Attention items, Evolution Index (`0–100`) & drivers, hook `p50`/`p95`, health |
| `evolution fleet [show \| check \| auto \| report \| schedule]` | Multi-profile table, Auto-for-all switch, 24h report, daily cron |
| `evolution report [--days 7]` | Weekly digest vs. prior period |
| `evolution learn` | Immediate learning pass |
| `evolution lessons [list \| review \| approve \| retire \| add \| export \| import]` | Manage and share lessons across profiles |
| `evolution proposals [list \| approve <id> \| reject <id>]` | Review and apply reversible proposals |
| `evolution decisions [list \| undo <id>]` | Audit trail and one-step undo |
| `evolution environment [show \| scan \| catalog]` | Cross-profile plugin/skill audit & AST zero-conflict scan |
| `evolution care [check \| doctor \| pm-doctor \| fix \| gc \| fix-gateway \| undo-gateway]` | Hermes health checks & gateway unit repair |
| `evolution update [--all \| --list \| --install-missing]` | Update plugin across profiles via Hermes' own commands |
| `evolution system [check \| plan \| upgrade \| repair \| report]` | Root-only Debian/Ubuntu `apt` planning, upgrade & recovery |
| `evolution owner` · `skills` · `experiments` · `usage` · `schedule-digest` | Chat ownership, skill churn, verdicts, cost & weekly cron |
