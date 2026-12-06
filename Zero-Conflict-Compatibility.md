# Zero-Conflict Compatibility

**English** · [Español](Compatibilidad-Cero-Conflicto) · [Português (Brasil)](Compatibilidade-Zero-Conflito) · [Wiki Home](Home)

In Hermes Agent, multiple plugins can subscribe to `pre_llm_call` and `post_tool_call` additively, **but `transform_tool_result` keeps only the first non-`None` return value**. Atlas Evolution `0.14.2` is engineered so it never breaks or shadows your other plugins — and never raises false conflict alarms.

## 1. Cooperative Runtime Deferral (`integration.py`, `hints.py`)

```mermaid
sequenceDiagram
    participant T as Failing Tool Call
    participant AE as Atlas Evolution (with_lesson)
    participant LP as Later Plugin (transform_tool_result)
    participant LLM as Next pre_llm_call

    T->>AE: status in ("error", "blocked") & not {"success": true}
    alt Later enabled plugin transforms errors on this tool
        AE-->>LP: return None (yields transform_tool_result!)
        LP-->>LLM: Later plugin's transform preserved intact
        AE->>LLM: Delivers lesson hint additively in pre_llm_call
    else No later error-transform plugin on this tool
        AE-->>LLM: Appends 1-line lesson hint once per session
    end
```

- **Off by default (`tool_hints: false`):** `transform_tool_result` is not even registered unless you explicitly enable `tool_hints: true` in `config.yaml`.
- **Error-only & JSON-safe:** Even with `tool_hints: true`, `hints.attach()` strictly skips `ok` calls and refuses JSON envelopes carrying `{"success": true}` — so success-only plugins (`security-guidance`, citation enrichers, read caches) are never touched.
- **Automatic cooperative yield:** If an enabled plugin loaded *after* `hermes-atlas-evolution` also transforms non-`ok` (`"error"` or `"any"`) results on that tool, `with_lesson` returns `None` on `transform_tool_result` and queues the lesson hint for additive delivery on the next `pre_llm_call`.

## 2. Deep Outcome & Regex-Predicate AST Scanner (`environment.py`, `radar.py`)

Static scanning parses up to `4 MB` of each plugin's `.py` source via `ast` (never importing or executing code):

| Analysis Layer | What `0.14.2` Understands | Result |
|---|---|---|
| **Wrapper unwrapping** | `measured("transform_tool_result", plugin.with_lesson)` and `self.<helper>(tool_name)` | Exact tool scope instead of `unclear` |
| **Outcome disjointness** | `status not in OK_SET`, `payload.get("success") is not True`, `"error" in parsed` vs. error-only guards | `ok`-only + `error`-only = **zero conflict** |
| **Multi-helper regex predicates** | Module `frozenset`/`set` constants + `re.compile` allow/veto regexes (`VERBOS_LEITURA`, `VETO_EFEITO`) | Read-only caches vs. `write_file`/`patch` security scanners = **zero conflict** |
| **`+local` & `--ref` awareness** | SemVer `+local` patched builds (`0.8.0+atlas.1`) & aligned `--ref` commit pins | Local patches preserved; zero reinstall loops |

![Environment tab in v0.14.2 showing offline doctor checks and genuine overlap detection](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/panel-environment-en.png)
