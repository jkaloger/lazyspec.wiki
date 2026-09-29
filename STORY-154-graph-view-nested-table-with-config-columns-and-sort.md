# STORY-154 — Graph view nested table with config columns and sort

🟢 `accepted` · [[story|Stories]] · 2026-06-23 · jkaloger · edited 2026-06-24

> **Implements** [[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]] Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping 🟢

<!-- intent: define a vertical slice of value with testable acceptance criteria -->

## Context

[[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]] payoff: render the graph as a nested table (matching the types-view nested doc grammar), with config-declared columns and sibling sort by attribute. Depends on attributes ([[STORY-150|STORY-150-custom-frontmatter-attribute-schema-capture-and-validation]]) and the pivot ([[STORY-153|STORY-153-graph-view-pivot-sidebar-for-anchor-type-selection]]).

## Acceptance Criteria

- **Given** `tui.graph.columns` in config (default `["status","related"]`)
  **When** the graph renders
  **Then** the DOC column keeps tree indentation/connectors and each declared column renders aligned beside it

- **Given** a column naming an attribute not declared on a visible type
  **When** rendering
  **Then** that cell is empty for those rows (no crash)

- **Given** `tui.graph.sort` default and a cycle key (`o` to cycle, `O` to reverse — `s` is taken by status)
  **When** the user cycles sort
  **Then** siblings reorder by the active column within each subtree, ties broken by path (total, stable); the header shows the active column + direction

- **Given** siblings where some lack the sort attribute
  **When** sorted
  **Then** missing values sort last (deterministic)

## Scope

### In Scope

- Nested-table renderer replacing connector-art-only graph render (`panels.rs:1555`)
- `tui.graph.columns` + `tui.graph.sort` config, with defaults
- Sort cycle/reverse keybinds (`o`/`O`) + header indicator
- Sibling-scoped sort comparator with path tiebreaker

### Out of Scope

- Column-header click-to-sort
- Attribute schema ([[STORY-150|STORY-150-custom-frontmatter-attribute-schema-capture-and-validation]]), pivot picker ([[STORY-153|STORY-153-graph-view-pivot-sidebar-for-anchor-type-selection]])

---

## Relations

**Implemented by** — 0/1 complete

- 🟡 [[ITERATION-209|ITERATION-209-implement-graph-view-nested-table-with-columns-and-sort]] Implement graph view nested table with columns and sort

**Implements**

- 🟢 [[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]] Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_209["ITERATION-209 Implement graph view nested table with columns and sort"]
  RFC_049["RFC-049 Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping"]
  STORY_154["STORY-154 Graph view nested table with config columns and sort"]
  STORY_154 -->|implements| RFC_049
  ITERATION_209 -->|implements| STORY_154
  style STORY_154 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-154-graph-view-nested-table-with-config-columns-and-sort.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/stories/STORY-154-graph-view-nested-table-with-config-columns-and-sort.md) · mirror, do not edit here</sub>
