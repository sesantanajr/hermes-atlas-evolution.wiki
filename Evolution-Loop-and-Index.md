# Evolution Loop & Index (`0–100`)

At the core of **Atlas Evolution** is a closed feedback loop that turns recurring tool failures into concise, statistically verified lessons — without storing conversation text or burning tokens.

---

## 1. From Failure to Lesson

1. **Low-overhead observation (`35 ms` SQLite WAL budget):** every tool call updates daily counters and, on owner-turn errors, records a normalized signature `(tool, class, safe_hint)` — reading only the final exception of tracebacks and the tail of long outputs.
2. **Derivation:** once a signature recurs across distinct days in the owner's turns:
   - Known failure classes (`missing_arg`, `not_found`, `json_invalid`, `rate_limited`, `blocked_by_policy`, etc.) produce a single-sentence template lesson (`active` under `lessons: auto`, `candidate` under `suggest`).
   - Untemplated failures, when the **reflector** is enabled (at most 6 calls/day by default through Hermes' `evolution_reflector` auxiliary task), send a scrubbed `<= 300`-char error excerpt to produce a quarantined draft that **always waits for operator approval**.
   - User-denied approvals (`approval_refused`) and external plugin faults (`plugin_fault`, `rewritten_command`) **never** become lessons.

---

## 2. Poisson Statistical Measurement & `0.14.2` Fairness

Measurement begins **only from the moment the agent first saw the lesson** (`lesson_measure`: via system prompt or `tool_hints`).

- **Formal `effective` verdict:** requires the prior baseline to predict at least **3.0 expected failures** after exposure, at least a 50% drop in failure rate, and a **Poisson tail probability `p <= 0.1`**.
- **`ineffective` verdict:** failures continue at the prior rate (3+ in 14 days) while the agent reads the lesson (automatically retired in Auto mode).
- **Provisional credit in `0.14.2`:** active lessons shown for **3+ days** that cut their failure rate by 50% or more while still accumulating 3.0 expected failures contribute **half weight (`0.5`)** to the `lessons` subscore (capped at `85` until at least one lesson reaches formal `effective`), preventing a single unpreventable locked-resource failure from zeroing out a working playbook.
- **Cross-profile sharing:** in Auto mode, formally `effective` lessons are offered to sibling profiles on the same Hermes install as reviewable candidates.

---

## 3. The Evolution Index (`0–100`)

Computed daily per profile across five components with zero model calls:

| Component | What it measures |
|---|---|
| **Tools (`tools`)** | Tool call success rate across the profile. |
| **Turns (`turns`)** | Share of turns completing without failure and within `slow_turn_seconds`. |
| **Owner (`owner`)** | Owner corrections and repeated questions vs. smooth turns and positive signals. |
| **Lessons (`lessons`)** | Effective + provisional working lessons vs. ineffective lessons. |
| **Health (`health`)** | Operational health of Hermes and its session store. |

Whenever the index moves, `insights.py` explains **which component moved it and why** (e.g. `lessons 0 → 56`) and ranks up to **3 next actions** by potential index gain, alongside same-day `failure_spike` alerts.

---

## 4. Skill Churn & Outcome Tracking

Atlas Evolution reads `skills/.usage.json` and Hermes' curator ledger:
- Flags skills caught in curator rewrite **churn** or **flip-flops**, locking them in Auto mode via `hermes -p <profile> curator lock <skill>` (undoable via `curator unlock`).
- Tracks turn outcomes per loaded skill (`skill_outcomes`), highlighting skills whose turns fail or trigger owner corrections significantly more often than the profile baseline.
