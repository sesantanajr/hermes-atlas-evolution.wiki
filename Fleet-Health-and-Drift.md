# Fleet, Health & Post-Update Drift

**English** · [Español](Flota-Salud-y-Deriva) · [Português (Brasil)](Frota-Saude-e-Deriva) · [Wiki Home](Home)

Look after every profile of a **Hermes Agent (`0.23.1` – `1.0.0+`)** installation from one screen — without invoking an agent or spending tokens.

## 1. Unified Fleet View & Polite Drain (`hermes evolution fleet`)

![Dashboard Fleet tab in v0.14.3](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-fleet-en.png)

- **All profiles in one table:** Plugin version, mode (`Auto`, `Assist`, `Manual`, `config unread`, `off`), last pass age, active/waiting lessons, 7d failures, 7d turns (and slow turns), and 7d automatic actions.
- **One-switch Auto for all:** `hermes -p default evolution fleet auto on` enables Auto mode across every profile via `hermes config set` while snapshotting each profile's previous values for `fleet auto off` (respecting `fleet_managed: false`).
- **Polite-drain deferral (`0.14.3`):** Automatically pauses background passes while `hermes update` is draining or updating (`gateway_state: "draining"` / `.updating`).
- **Gateway memory vs. cache budget:** Compares live RSS/Anon memory, systemd `MemoryHigh`/`MemoryMax`, and cgroup v2 limits against Hermes' `agent_cache` budget.

![Terminal output of hermes evolution fleet in v0.14.3](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/terminal-fleet-en.png)

## 2. Post-Update Drift Care (`drift.py`)

After every `hermes update` (and every 6 hours), the lead profile checks:
1. **Stale runtime overlays:** Modules loaded outside Hermes' tree (`runtime-overlays.json`) whose upstream file changed.
2. **Builder SHA-256 pins (`overlay_pins`):** Reads (never runs) your builder scripts (`EXPECTED = "<sha256>"`) and alerts when Hermes' file changed.
3. **Parked git stashes & disabled plugins:** Local edits left in git stashes and plugins disabled during an update.
4. **Plugin git provenance (`drift_plugin_provenance`):** Flags plugins whose folder lost `.git` according to `plugin-check` receipts.

## 3. Daily Offline Doctor 1.0, OverlayFS Lock Check & Linux `apt`

![Health tab in v0.14.3](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-health-en.png)

- **Offline `hermes doctor` 1.0 (`0.14.3`):** Recognizes Hermes 1.0 checks (`custom_providers`, `retired_session_reset`, `dashboard_sign_in`), isolates missing tool API keys to `tool_keys`, skips host-only checks on secondary profiles, adopts fresher lead `system_check` readings, and verifies `/proc/<pid>/fd` on Linux OverlayFS/containers.
- **Gateway unit repair:** `hermes -p default evolution care fix-gateway` fixes `status=203/EXEC` when a Hermes update replaces its bundled Python, keeping a `.bak` copy for `care undo-gateway`.
- **Safe Debian/Ubuntu updates:** Root-only `evolution system check | plan | upgrade | repair | report` runs inside a dedicated systemd unit with `/etc` backup and service post-checks.
