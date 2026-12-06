# Getting Started

**English** · [Español](Primeros-Pasos) · [Português (Brasil)](Primeiros-Passos) · [Wiki Home](Home)

Set up **Atlas Evolution `0.14.2`** in a single profile or across an entire multi-profile Hermes installation in under five minutes.

## 1. Requirements

- **Hermes Agent `>= 0.23.1`** (verified up to `0.23.6`, multi-profile gateway ready).
- `git` (used by Hermes' own plugin installer).
- Zero external Python dependencies (Python `3.11–3.14` standard library only).

## 2. Install

```bash
# Single profile — from the Hermes Plugin Catalog (reviewed pin)
hermes plugins install hermes-atlas-evolution
hermes plugins enable hermes-atlas-evolution

# Or directly from GitHub
hermes plugins install sesantanajr/hermes-atlas-evolution --enable

# Every profile at once — via install.sh (runs only Hermes' own commands)
git clone https://github.com/sesantanajr/hermes-atlas-evolution.git
sh hermes-atlas-evolution/install.sh --all --yes --install-missing
```

Installing hot-loads into a running gateway without restarting. Two minutes after load (or immediately via `hermes -p default evolution learn`), the first learning pass replays up to **14 days** of local `state.db` history read-only so scores and lessons start populated.

## 3. Explore the Terminal Menu & Web Panel

![15-screen interactive terminal menu in v0.14.2](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/terminal-menu-en.png)

```bash
hermes -p default evolution                # 15-screen interactive terminal menu
hermes -p default evolution fleet          # every profile, gateway memory & post-update drift
hermes -p default evolution fleet auto on  # Auto mode across all profiles (undo: fleet auto off)
hermes -p default evolution owner          # mark your Telegram / Discord / API sender IDs
```

![Dashboard Overview in v0.14.2](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/panel-overview-en.png)

Next: [Evolution Loop & Index](Evolution-Loop-and-Index) · [Zero-Conflict Compatibility](Zero-Conflict-Compatibility)
