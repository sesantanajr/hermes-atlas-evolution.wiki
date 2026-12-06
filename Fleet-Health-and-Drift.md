# Fleet, Health & Post-Update Drift

On real production servers where a single multiplexed `hermes-gateway` serves ten or more profiles, checking each profile by hand does not scale. **Atlas Evolution** brings the entire fleet into one view.

---

## 1. Every Profile in One View (`fleet`)

```bash
hermes -p default evolution fleet           # read consolidated state across all profiles
hermes -p default evolution fleet check     # refresh drift, gateway memory, and log warnings now
hermes -p default evolution fleet report    # 24-hour activity & learning summary across all profiles
hermes -p default evolution fleet schedule  # daily no-agent, zero-token Hermes cron report
```

In the CLI, menu screen 15, or the dashboard's **Fleet** tab, every profile row displays:
- installed plugin version on disk and loaded version in the running gateway;
- active mode (`Auto`, `Assist`, `Manual` — or `config unread` when run without PyYAML outside Hermes);
- time since last learning pass (and whether it is overdue);
- active and waiting lessons, 7-day tool failures, turns and slow turns, and automatic actions.

> **Lead profile (bold):** a single active profile (`default` by default) runs host-wide checks once for the whole installation. Set `fleet_managed: false` in any profile that the lead should never modify automatically.

---

## 2. Staggered Passes & Schedules

- **In-process pass slot:** a process-wide lock (`hermes_atlas_evolution_process_shared`) guarantees **at most one learning pass at a time per interpreter**, running at `nice +10` on Linux with staggered clock startups (`0–5 min`).
- **Weekly digest crons (`schedule-digest`):** in `0.14.2`, named profiles deterministically stagger their cron minute (`01`–`55`) while `default` stays at `0 8 * * 1`, preventing Monday `08:00:00` multi-profile CPU stampedes.

---

## 3. What a Hermes Update Left Behind (`drift.py`)

Strictly read-only, the lead profile inspects:
1. **Update receipts (`logs/update_receipts/`):** before/after versions, outcomes, plugins disabled during updates, and created stashes.
2. **Plugin provenance drift (`pm_*-plugin-check-*.json` — new in `0.14.2`):** surfaces `drift_plugin_provenance` when a plugin directory lost its `.git` or diverges from Hermes' install sidecar (causing `hermes plugins update` to skip it), storing safe identifiers only and clearing automatically once repaired on disk.
3. **Runtime overlays & builder pins (`overlay_pins`):** warns when a Hermes module loaded from outside Hermes' tree went stale after an update, or when a builder script's pinned `sha256` (`EXPECTED = '...'`) no longer matches Hermes' current file (now also editable in the dashboard's **Settings** tab).
4. **Hermes checkout & schema:** unapplied `git stash` entries and `config.yaml` schema lag.

---

## 4. Gateway Memory, Log Signals & Server Care

- **Gateway memory vs. budget:** compares gateway RSS and anonymous memory against the agent cache budget and systemd cgroup `MemoryHigh`/`MemoryMax`.
- **Hermes warnings explained (`agent.log`):** translates recurring Hermes log signals into plain guidance (event-loop stalls, safe `capability_check decision=deny` notes, browser port refusals, known session close race `#94736`).
- **Daily offline `hermes doctor`:** runs in an isolated `-I` child Python with a 120 s timeout, waiting whenever machine or cgroup free memory is below `600 MB`.
- **Gateway repair & Linux `apt` care:** fixes orphaned Python paths in user systemd units when no gateway is alive (keeping a 40-entry journal for `undo-gateway`), and provides operator-run Debian/Ubuntu upgrades (`evolution system plan | upgrade | repair`) with `0700` pre-upgrade `/etc` backups.
