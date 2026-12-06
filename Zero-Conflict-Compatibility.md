# Zero-Conflict Compatibility (`0.14.2`)

In production Hermes Agent fleets — where dozens of plugins run side by side (token deduplicators, terminal noise sanitizers, search rankers such as Jev, security scanners such as `security-guidance`, skill routers, and MCP guards) — a self-improvement plugin must **make the agent better without ever blocking, silencing, or colliding with any other plugin**.

In `0.14.2`, **Atlas Evolution** combines a **cooperative runtime** with **deep AST static analysis** so it never conflicts at runtime and never cries wolf on compatible plugin pairs.

---

## 1. How `transform_tool_result` Works in Hermes

In Hermes Agent (`0.23.1+`), hooks like `pre_llm_call` are **additive** (Hermes joins every plugin's returned context string with `\n\n`).  
Transform hooks (`transform_tool_result`, `transform_terminal_output`, `transform_llm_output`) follow a **first-wins** rule:

1. Enabled plugins load in `requires_plugins` topological waves, sorted alphabetically by manifest `name` within each wave.
2. Hermes invokes callbacks in order and keeps **only the first non-`None` `str`**; callbacks returning `None` pass through untouched.

---

## 2. Cooperative Runtime Coexistence (Zero Lost Transforms)

When `tool_hints: true` is enabled in Hermes' configuration, Atlas Evolution's `with_lesson` callback enforces three guarantees:

```mermaid
flowchart TD
    A["Tool Result Enters transform_tool_result"] --> B{"status in (error, blocked) and JSON != success:true?"}
    B -- "No (succeeding call)" --> C["Return None immediately (zero interference with caches, search rankers, or write scanners)"]
    B -- "Yes (real failure with active lesson)" --> D{"Does any plugin loaded AFTER Atlas Evolution transform non-ok results for this tool?"}
    D -- "No" --> E["Attach lesson hint directly to the failing tool result mid-turn"]
    D -- "Yes (e.g. later error redactor/transformer)" --> F["Yield transform_tool_result (return None) and deliver the hint additively on pre_llm_call"]
```

1. **Plugins loaded before Atlas Evolution (`a`..`g`, e.g. `atlas-jev-research`, `atlas-token-cache`):** Hermes already runs them first. If they return a string, theirs wins; when they return `None` (as they do on errors), Atlas Evolution delivers its hint.
2. **Success-only plugins loaded after (`security-guidance`):** Atlas Evolution runs strictly on `status in ("error", "blocked")` and refuses JSON envelopes with `{"success": true}`, never competing with success-path transforms.
3. **Error-transforming plugins loaded after (`i`..`z`):** `_Plugin` inspects the profile's later-loaded plugins via read-only AST metadata (cached per `config.yaml` stamp: `0 ms` on subsequent calls). Whenever a later plugin also transforms non-`ok` outcomes for that tool, `with_lesson` **yields `transform_tool_result` (`return None`)** so the later plugin's transform is preserved, and queues the lesson hint for **additive** delivery on the next `pre_llm_call` (`before_turn`).

---

## 3. Deep AST Static Compatibility Engine (`environment.py` & `radar.py`)

Without ever importing or executing third-party code, `code_hooks()` parses enabled plugins' Python ASTs:

### 3.1. Wrapper Unwrapping & Helper Tracking
- Unwraps registration wrappers such as `ctx.register_hook("transform_tool_result", measured("transform_tool_result", plugin.with_lesson))` while keeping zero-argument factories (`make()`) conservatively marked `unknown`.
- Follows `self.<helper>(tool_name)` / `cls.<helper>(tool_name)` and local variable aliases derived from tool name parameters.

### 3.2. Outcome Disjointness (`outcomes: "ok" | "error"`)
- Detects when a transform callback runs strictly on **success** (`outcomes = "ok"`, e.g. `status not in OK_SET`, `payload.get("success") is not True`, or skipping `{"error": ...}` envelopes as in `security-guidance`) vs. strictly on **failure** (`outcomes = "error"`, e.g. `payload.get("status") not in ("error", "blocked")`).
- When one callback is `"ok"` and the other is `"error"`, their runtime call sets are disjoint (`{"ok"} ∩ {"error"} = ∅`) and `overlap()` reports `("none", [])`.

### 3.3. Multi-Helper Unions & Regex Predicate Matchers
- When a callback delegates return values across multiple helpers (such as a read-only deduplicator `dedup.avaliar(...)` plus a `terminal`/`execute_code` noise cleaner), the analyzer computes the exact union of their tool sets and `re.compile(...)` allow/veto predicates.
- Read-only caches that veto `write_file`, `patch`, and `skill_manage` are never falsely flagged against `security-guidance`, while genuine overlaps (such as two plugins both transforming successful `web_search` calls) remain accurately reported.

---

## 4. Pinned Commits, `+local` Patched Builds & Hosted Scope Isolation

- **Pinned commits matching the lead (`pinned == self_sha`):** profiles pinned with `--ref <sha>` to the exact commit the lead profile runs are recognized as current and never re-flagged in an update loop.
- **Preserving `+local` patched builds:** plugins carrying a SemVer / PEP 440 local build label (such as `0.8.0+atlas.1`) are never queued for catalog overwrite.
- **Hosted/pooled scope safety (`ScopeSwitchRefused`):** when `pinned_profile(home)` cannot switch profiles in a pooled host, `_read_hermes_config` verifies `get_config_path()` and falls back to reading the target profile's `config.yaml` directly instead of returning the host profile's config.
