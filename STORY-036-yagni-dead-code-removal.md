# STORY-036 — YAGNI Dead Code Removal

🟢 `accepted` · [[story|Stories]] · 2026-03-06 · jkaloger · edited 2026-03-27
[[#refactor|Tag-refactor]]

> **Implements** [[RFC-012|RFC-012-architecture-review-yagni-dry-cleanup]] Architecture Review: YAGNI/DRY Cleanup 🟢

## Context

The codebase contains speculative code that was never completed or abstractions
that serve no purpose. `ViewMode::Metrics` renders empty placeholder blocks.
`resolve_editor_from` is an indirection layer only called by its own wrapper.
`list.rs` and `search.rs` expose `run_json()` functions alongside `run()`
which already handles JSON output internally.

## Acceptance Criteria

- **Given** the `ViewMode` enum
  **When** the Metrics variant is examined
  **Then** it no longer exists (removed along with `draw_metrics_skeleton`)

- **Given** `tui/app.rs`
  **When** editor resolution is examined
  **Then** `resolve_editor_from` is inlined into `resolve_editor` (one function, not two)

- **Given** `cli/list.rs` and `cli/search.rs`
  **When** JSON output is examined
  **Then** there is a single code path for JSON output, not a separate `run_json` function

- **Given** the existing test suite
  **When** all dead code is removed
  **Then** all tests pass (updated where function signatures changed)

## Scope

### In Scope

- Removing `ViewMode::Metrics` and `draw_metrics_skeleton`
- Collapsing `resolve_editor_from` into `resolve_editor`
- Unifying `run`/`run_json` in list.rs and search.rs
- Updating affected tests

### Out of Scope

- Adding new view modes to replace Metrics
- Changing CLI output format
- Modifying other ViewMode variants

---

## Relations

**Implements**

- 🟢 [[RFC-012|RFC-012-architecture-review-yagni-dry-cleanup]] Architecture Review: YAGNI/DRY Cleanup

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_012["RFC-012 Architecture Review: YAGNI/DRY Cleanup"]
  STORY_036["STORY-036 YAGNI Dead Code Removal"]
  STORY_036 -->|implements| RFC_012
  style STORY_036 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-036-yagni-dead-code-removal.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/stories/STORY-036-yagni-dead-code-removal.md) · mirror, do not edit here</sub>
