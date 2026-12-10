# Hermes 1.0 & Zero-Conflict Compatibility

**English** · [Español](Compatibilidad-Cero-Conflicto) · [Português (Brasil)](Compatibilidade-Zero-Conflito) · [Wiki Home](Home)

In Hermes Agent, multiple plugins subscribe to `pre_llm_call` and `post_tool_call` additively, **but `transform_tool_result` (plus Hermes 1.0's `transform_api_error_classification` and `pre_verify`) keeps only the first non-`None` return value**. Atlas Evolution `0.14.3` is engineered for sub-millisecond, zero-conflict coexistence across **Hermes Agent `0.23.1` – `1.0.0+`**.

## 1. Cooperative Runtime Deferral & Off-Thread Prewarm (`integration.py`, `hints.py`)

```mermaid
sequenceDiagram
    participant T as Failing Tool Call
    participant AE as Atlas Evolution (with_lesson)
    participant LP as Later Plugin (transform_tool_result)
    participant LLM as Next pre_llm_call

    T->>AE: status in ("error", "blocked") & not {"success": true}
    alt Later enabled plugin transforms errors on this tool (prewarmed off-thread)
        AE-->>LP: return None (yields transform_tool_result in ~0 ms!)
        LP-->>LLM: Later plugin's transform preserved intact
        AE->>LLM: Delivers lesson hint additively in pre_llm_call
    else No later error-transform plugin on this tool
        AE-->>LLM: Appends 1-line lesson hint once per session
    end
```

- **Zero cold AST stall (`0.14.3`):** `compute_later_transforms()` prewarms asynchronously on `_preload` at startup and yields conservatively if config is unread — zero synchronous AST scans on live turns.
- **Error-only & JSON-safe:** `hints.attach()` strictly skips `ok` calls and refuses `{"success": true}` envelopes — so success-only plugins (`atlas-token-cache`, `security-guidance`, `atlas-jev-research`) are never touched.
- **Hermes 1.0 Multiplex Lineage:** Process-wide `_process_lineage` + read-only `state.db` parent fallback preserves owner trust across `advanced-delegation` `profile_routes`, `delegation.auto_resume`, and continued Inbox routines without leaking to strangers.

## 2. 51-Hook Outcome & `BoolOp` AST Scanner (`environment.py`, `knowledge/`)

Static scanning parses up to `4 MB` of each plugin's `.py` source via `ast` (never importing or executing code):

| Analysis Layer | What `0.14.3` Understands | Result |
|---|---|---|
| **51 Hermes 1.0 hooks & wrappers** | Positional & keyword `register_hook`, `measured(...)` wrappers, parameter-seeded `_tool_vars_of` | Exact scope with zero false variable tainting |
| **Outcome & `BoolOp` disjointness** | `BoolOp(Or/And)` tool guards, flattened `elif`, `ok`-only vs `error`-only handlers | `atlas-token-cache` + `security-guidance` + `tool_hints` = **zero conflict** |
| **Rewriters, Hub skills & `+local`** | `atlas-rtk` / `rtk-rewrite` binaries, `SKILL.md` frontmatter `name`, `.hub/lock.json`, SemVer 2.0, `+local` builds | Zero false `missing_dependency` or catalog overwrite proposals |

![Environment tab in v0.14.3 showing offline doctor 1.0 checks and zero-conflict scan](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-environment-en.png)
