# ITERATION-209 — Implement graph view nested table with columns and sort

🟡 `draft` · [[iteration|Iterations]] · 2026-06-23 · jkaloger · edited 2026-06-24

> **Implements** [[STORY-154|STORY-154-graph-view-nested-table-with-config-columns-and-sort]] Graph view nested table with config columns and sort 🟢

<!-- intent: plan the concrete changes that satisfy a story's acceptance criteria -->

## Changes

- Depends [[ITERATION-205|ITERATION-205-implement-custom-frontmatter-attribute-schema-and-validation]] (attrs), [[ITERATION-208|ITERATION-208-implement-graph-view-pivot-sidebar]] (pivot).
- `src/engine/config.rs` tui config: add `tui.graph.columns: Vec<String>` (default `["status","related"]`), `tui.graph.sort: String` (default `"path"`). Serde defaults.
- `src/tui/views/panels.rs` `draw_graph` (`:1555`): render nested table.
  - DOC col = existing tree indent/connectors (`graph_node_spans` `:1501`).
  - Each config column -> cell. Col ids: `status`, `related`, attr names. Unknown-for-row attr -> empty cell.
  - Use ratatui `Table`/aligned columns.
- Sort: `src/tui/state/graph.rs` `flatten_forest` (`:43`) sibling sort (`:55`):
  - comparator keyed by active sort col, tiebreak `path`. Missing attr -> sort last.
  - `App`: `graph_sort_col`, `graph_sort_rev` state.
- `src/tui/views/keys.rs` `handle_graph_key` (`:662`): `o` cycle sort col over `path|status|<attrs>`, `O` reverse. (`s` reserved = status picker.)
- `src/tui/views/keybinds.rs`: register `o`/`O`. Header shows active col + dir arrow.
- README: `tui.graph.columns`, `tui.graph.sort`, keys.

## Test Plan

- AC1: columns config -> table renders DOC + declared cols aligned. render test.
- AC2: col = attr undeclared on a row's type -> empty cell, no panic. render test.
- AC3: `o` cycles sort, `O` reverses; siblings reorder by col, tiebreak path; header shows col+dir. key+state test.
- AC4: siblings w/ missing sort attr -> sort last, deterministic. unit on comparator.

## Notes

- Sort = presentation (TUI), sibling-scoped; engine emits stable topo order.
- Config-declared cols (not auto-all) bounds table width.
- `o`/`O` chosen — `s` taken. Confirm w/ user if other key preferred.

---

## Relations

**Implements**

- 🟢 [[STORY-154|STORY-154-graph-view-nested-table-with-config-columns-and-sort]] Graph view nested table with config columns and sort

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_209["ITERATION-209 Implement graph view nested table with columns and sort"]
  STORY_154["STORY-154 Graph view nested table with config columns and sort"]
  ITERATION_209 -->|implements| STORY_154
  style ITERATION_209 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-209-implement-graph-view-nested-table-with-columns-and-sort.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/iterations/ITERATION-209-implement-graph-view-nested-table-with-columns-and-sort.md) · mirror, do not edit here</sub>
