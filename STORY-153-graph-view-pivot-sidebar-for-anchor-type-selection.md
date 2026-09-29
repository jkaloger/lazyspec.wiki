# STORY-153 — Graph view pivot sidebar for anchor type selection

🟢 `accepted` · [[story|Stories]] · 2026-06-23 · jkaloger · edited 2026-06-24

> **Implements** [[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]] Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping 🟢

<!-- intent: define a vertical slice of value with testable acceptance criteria -->

## Context

[[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]]: the graph view's left column is a dead empty " Graph " block (`views.rs:1555`). It becomes a pivot picker reusing the types-view sidebar grammar (`move_type_prev/next`, `selected_type` at `app.rs:441`). Depends on the engine anchor from [[STORY-151|STORY-151-engine-anchored-forest-and-context-json-anchor]].

## Acceptance Criteria

- **Given** the graph view
  **When** it renders
  **Then** the left column lists the document types (navigable), replacing the empty block

- **Given** the pivot picker
  **When** the user presses `h`/`l`
  **Then** selection moves between types, same grammar as the types view

- **Given** a selected anchor type
  **When** selection changes
  **Then** `rebuild_graph` calls `resolve_forest(store, Some(anchor))` and the graph re-roots; no re-rooting logic lives in the TUI

- **Given** no anchor selected (default)
  **When** the graph renders
  **Then** it shows the whole-store forest as today

## Scope

### In Scope

- `App.graph_anchor` state + `h`/`l` handling in `handle_graph_key`
- Left-column type-list renderer for the graph view
- `rebuild_graph` passes the anchor to the engine
- Keybind registry entry

### Out of Scope

- Engine anchoring ([[STORY-151|STORY-151-engine-anchored-forest-and-context-json-anchor]])
- Table columns / sort ([[STORY-154|STORY-154-graph-view-nested-table-with-config-columns-and-sort]])

---

## Relations

**Implemented by** — 0/1 complete

- 🟡 [[ITERATION-208|ITERATION-208-implement-graph-view-pivot-sidebar]] Implement graph view pivot sidebar

**Implements**

- 🟢 [[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]] Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_208["ITERATION-208 Implement graph view pivot sidebar"]
  RFC_049["RFC-049 Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping"]
  STORY_153["STORY-153 Graph view pivot sidebar for anchor type selection"]
  STORY_153 -->|implements| RFC_049
  ITERATION_208 -->|implements| STORY_153
  style STORY_153 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-153-graph-view-pivot-sidebar-for-anchor-type-selection.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/stories/STORY-153-graph-view-pivot-sidebar-for-anchor-type-selection.md) · mirror, do not edit here</sub>
