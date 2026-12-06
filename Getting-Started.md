# Getting Started

**Atlas Evolution** (`hermes-atlas-evolution`) requires **Hermes Agent `0.23.1` or later** (tested through `0.23.6`) and Python `3.11`–`3.14`, using the Python standard library only (zero third-party runtime dependencies).

---

## 1. Installation

### Single profile (Catalog or GitHub)

```bash
# From the Hermes plugin catalog (reviewed pin)
hermes plugins install hermes-atlas-evolution
hermes plugins enable hermes-atlas-evolution
hermes evolution

# Or directly from GitHub
hermes plugins install sesantanajr/hermes-atlas-evolution --enable
```

For a named profile, add `-p <profile>`:

```bash
hermes -p work plugins install sesantanajr/hermes-atlas-evolution --enable
```

### Every profile at once (`install.sh`)

```bash
git clone https://github.com/sesantanajr/hermes-atlas-evolution.git
sh hermes-atlas-evolution/install.sh --all --install-missing --yes
```

`install.sh` runs only Hermes' own commands (`plugins update` where installed, `plugins install` where missing). On its first pass, the plugin replays up to **14 days of history** read-only so it does not start cold.

---

## 2. Operating Modes

| Mode | What it does by itself | What waits for you |
|---|---|---|
| **Assist (`assist`)** *(default)* | Removes only memory entries repeated word-for-word between `MEMORY.md` and `USER.md` (keeping a backup copy first). | Everything else becomes a concise proposal with undo. |
| **Auto (`auto`)** *(opt-in)* | Retires ineffective or unused-tool lessons; shares proven lessons across profiles (arriving for review); locks skills the curator keeps rewriting; moves broken `.install-*` folders to its 30-day trash; repairs a broken gateway systemd Python path when no gateway is alive; runs weekly `hermes pm gc`; installs itself by catalog name in active new profiles (when lead is catalog). | Disabling/removing/updating plugins, archiving skills, or anything destructive. |
| **Manual (`manual`)** | Nothing. Measures and proposes only. | Everything. |

Turn **Auto mode on across every profile at once** (saving each profile's prior settings for instant rollback):

```bash
hermes -p default evolution fleet auto on
# Restore every profile's previous settings:
hermes -p default evolution fleet auto off
```

---

## 3. Owner Identity in Chats (`owner`)

On messaging channels (Telegram, WhatsApp, Discord, Slack, `api_server`), custom/reflector lessons and automatic lesson activation apply only to turns serving **you**:

```bash
hermes -p <profile> evolution owner
```

Or configure it directly in the **Settings** tab of the **Evolution** panel in the Hermes Dashboard (with login).

---

## 4. Terminal Menu & Web Dashboard

- **Interactive terminal menu (15 screens):** `hermes -p <profile> evolution`
- **All profiles in one view:** `hermes -p default evolution fleet`
- **Web Dashboard / Hermes Desktop:** **Evolution** tab in the sidebar (Overview, Lessons & Proposals with instant search/filter, Fleet, Health, Environment, Settings including `overlay_pins` and `fleet_managed`, and History with **Undo**).
