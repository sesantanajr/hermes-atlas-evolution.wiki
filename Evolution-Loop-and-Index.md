# Evolution Loop & Index

**English** · [Español](Ciclo-de-Evolucion-e-Indice) · [Português (Brasil)](Ciclo-de-Evolucao-e-Indice) · [Wiki Home](Home)

How Atlas Evolution `0.14.3` tracks causal same-turn recoveries, turns recurring tool errors into prompt-cache-safe measured lessons, and computes a transparent 5-part `0–100` daily score per profile.

## 1. Causal Closed-Loop Architecture

```mermaid
flowchart LR
    A["Hermes Hooks + 14d History"] --> B["Clean Signatures & Causal Recoveries"]
    B --> C["14 Concise Templates"]
    B -.-> D["Reflector (<= 6/day, Causal Priority)"]
    C --> E["Deterministic Playbook (Sorted by ID)"]
    D -.->|"Quarantine"| E
    E --> F["Cache-Safe Prompt & Cooperative Hints"]
    B --> G["Poisson / Provisional Eval & 5-Part Index"]
    G --> H["Reversible Proposals & Auto Retirement"]
```

1. **Clean, causal classification:** Failing tool calls become `(tool, failure_class, short_filtered_hint)` with zero conversation text stored. Benign `grep`/`rg`/`diff`/`cmp` exit code `1` is ignored, `command_failed` hints carry the CLI program (`git_exit_128`, `rg_exit_2`), and intra-turn error→success recoveries (`recovery_daily`) tell the reflector which CLI program actually solved the failure.
2. **Cache-safe playbook & Quarantine Reflector:** Top-K active lessons render in deterministic `lesson.id` order so `prompt_caching.cache_ttl: auto` prefixes never thrash. Untemplated owner errors get a JSON-checked reflector draft (`<= 300` redacted chars) that stays in **quarantine** until you approve it.
3. **Basis-aware real & provisional measurement (`lesson_measure`):** Measured from first exposure (`%/call` or `/day`):
   - **Effective (`helps`):** Baseline predicts `>= 3.0` failures and observed failures drop with one-sided Poisson `p < 0.10`.
   - **Live provisional measurement (`0.14.3`):** `evaluate()` persists `rate_before`, `rate_after`, and `basis` while `verdict` is `None`; active lessons read `>= 3` days cutting failure rate `>= 50%` show `measuring (...)` and contribute `0.5` weight (capped at `85`).
   - **Memory, skills & confounding:** Flags single-value numeric memory contradictions (`conflict`), threat-scans memory restores (`unsafe_content`), stratifies skills on tool-using turns (`with_tools`), and tags `>= 5` simultaneous changes as `confounded`.

![Lessons tab in v0.14.3 with basis-aware per-call measured effects](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-lessons-en.png)

## 2. The 5-Part Evolution Index (`0–100`)

| Component | Weight | What it tracks | Min 7d sample |
|---|---:|---|---|
| `tools` | `30%` | Share of non-failing tool calls | `40` calls |
| `turns` | `25%` | Completed, non-slow interactive turns | `20` turns |
| `you` | `20%` | Low owner corrections & re-asks | `20` interactive turns |
| `lessons` | `10%` | Effective (`1.0`) + provisional 3d (`0.5`) lessons | `1.0` weight |
| `health` | `15%` | Gateway, SQLite WAL, disk/memory/swap, OS health | Active check |

## 3. Modes & Proposals

- **Assist** *(default)*: Removes exact duplicate entries between `MEMORY.md` and `USER.md` (with backup); everything else becomes a proposal.
- **Auto** *(opt-in)*: Also locks curator-churned skills, retires ineffective lessons, moves failed `.install-*` folders to 30d trash, repairs dead user gateway systemd Python paths, runs weekly `hermes pm gc` when safe, and installs itself by catalog name in active profiles.
- **Manual**: Measures and proposes only.

![Proposals tab in v0.14.3 with instant filter bar and risk badges](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-proposals-en.png)
