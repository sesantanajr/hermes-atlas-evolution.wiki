# Getting Started

**English** · [Español](Primeros-Pasos) · [Português (Brasil)](Primeiros-Passos) · [Wiki Home](Home)

Set up or upgrade **Atlas Evolution `0.14.3`** in a single profile or across an entire multi-profile **Hermes Agent (`0.23.1` – `1.0.0+`)** installation in under five minutes.

## 1. Requirements

- **Hermes Agent `>= 0.23.1`** (fully optimized through **`1.0.0+` "The Olympus Release"**, single-process multiplex gateway ready).
- `git` (used by Hermes' own plugin installer).
- Zero external Python dependencies (Python `3.11–3.14` standard library only, including `yaml_lite` standalone fallback).

## 2. Install or Upgrade to `0.14.3`

```bash
# Single profile — from the Hermes Plugin Catalog (reviewed pin)
hermes plugins install hermes-atlas-evolution
hermes plugins enable hermes-atlas-evolution

# Or directly from GitHub
hermes plugins install sesantanajr/hermes-atlas-evolution --enable

# Every profile at once — via install.sh or evolution update
git clone https://github.com/sesantanajr/hermes-atlas-evolution.git
sh hermes-atlas-evolution/install.sh --all --yes --install-missing
# Or when already installed in default:
hermes -p default evolution update --all --yes
```

Installing hot-loads into a running gateway without restarting and prewarms AST transform metadata off-thread. Two minutes after load (or immediately via `hermes -p default evolution learn`), the first pass replays up to **14 days** of local `state.db` history via `?mode=ro` URI so scores and lessons start populated.

## 3. Explore the Terminal Menu & Web Panel

![15-screen interactive terminal menu in v0.14.3](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/terminal-menu-en.png)

```bash
hermes -p default evolution                # 15-screen interactive terminal menu
hermes -p default evolution fleet          # every profile, gateway memory & post-update drift
hermes -p default evolution fleet auto on  # Auto mode across all profiles (undo: fleet auto off)
hermes -p default evolution owner          # mark your Telegram / Discord / API sender IDs
```

![Dashboard Overview in v0.14.3 showing the 5-part Evolution Index breakdown](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-overview-en.png)

Next: [Evolution Loop & Index](Evolution-Loop-and-Index) · [Zero-Conflict Compatibility](Zero-Conflict-Compatibility)
