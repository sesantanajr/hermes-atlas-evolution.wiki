# Evolution Loop & Index

**English** · [Español](Ciclo-de-Evolucion-e-Indice) · [Português (Brasil)](Ciclo-de-Evolucao-e-Indice) · [Wiki Home](Home)

How Atlas Evolution turns recurring tool errors into statistically verified lessons and computes a transparent `0–100` daily score per profile.

## 1. Closed-Loop Architecture

```mermaid
flowchart LR
    A["Hermes Hooks + 14d History"] --> B["22 Failure Classes (No Raw Text)"]
    B --> C["14 Built-in Templates"]
    B -.-> D["Reflector (<= 6/day, Redacted)"]
    C --> E["Playbook (Active / Candidate)"]
    D -.->|"Quarantine"| E
    E --> F["System Prompt & Cooperative Hints"]
    B --> G["Poisson Measurement & Evolution Index"]
    G --> H["Reversible Proposals & Auto Retirement"]
```

1. **Privacy-safe classification:** Failing tool calls become `(tool, failure_class, short_filtered_hint)`. Conversation text, prompts, and raw tool arguments are never stored.
2. **Templates & Quarantine Reflector:** A signature repeating `>= 3` times across `>= 2` sessions or days activates a concise template lesson (once your own turns hit it twice in `lessons: auto`). Untemplated owner errors get a JSON-checked reflector draft (`<= 300` redacted chars) that stays in **quarantine** until you approve it.
3. **Real measurement (`lesson_measure`):** Measured from the first timestamp the agent reads the lesson:
   - **Effective (`helps`):** Baseline predicts `>= 3.0` failures after exposure and observed failures fall with one-sided Poisson `p < 0.10`.
   - **Provisional credit (`0.14.2`):** Active lessons read for `>= 3` days that cut failure rate by `>= 50%` contribute `0.5` weight before reaching `3.0` expected failures.
   - **Retired (`auto`):** Lessons that fail to reduce errors across `>= 30` calls or whose tool goes unused for 30 days are retired automatically.

![Lessons tab in v0.14.2 with instant search bar and measured failure-rate drops](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/panel-lessons-en.png)

## 2. The Evolution Index (`0–100`)

| Component | Weight | What it tracks | Min 7d sample |
|---|---:|---|---|
| `tools` | `30%` | Share of non-failing tool calls | `40` calls |
| `turns` | `25%` | Completed, non-slow turns | `20` turns |
| `feedback` | `15%` | Owner corrections vs. positive signals | `20` owner turns |
| `lessons` | `15%` | Effective (`1.0`) + provisional 3d (`0.5`) lessons | `1` lesson |
| `health` | `15%` | Gateway, SQLite WAL, context size, plugins | Active check |

## 3. Modes & Proposals

- **Assist** *(default)*: Removes exact duplicate entries between `MEMORY.md` and `USER.md` (with backup); everything else becomes a proposal.
- **Auto** *(opt-in)*: Also locks curator-churned skills, retires ineffective lessons, moves failed `.install-*` folders to 30d trash, repairs dead user gateway systemd Python paths, runs weekly `hermes pm gc` when safe, and installs itself by catalog name in active profiles.
- **Manual**: Measures and proposes only.

![Proposals tab in v0.14.2 with instant filter bar and risk badges](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/panel-proposals-en.png)
