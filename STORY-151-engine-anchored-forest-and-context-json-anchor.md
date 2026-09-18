# STORY-151 — Engine anchored forest and context --json --anchor

🟢 `accepted` · [[story|Stories]] · 2026-06-23 · jkaloger · edited 2026-06-24

> **Implements** [[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]] Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping 🟢

<!-- intent: define a vertical slice of value with testable acceptance criteria -->

## Context

[[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]]: graph re-rooting must live in the engine, not the TUI (dictum 3), and be reachable by agents (principle 2). Today `resolve_forest` (`context.rs:171`) emits the whole-store forest with all DAG roots, lineage hardcoded to `implements`. There is no way to anchor on a type.

## Acceptance Criteria

- **Given** an anchor type
  **When** `resolve_forest(store, anchor: Option<&str>)` is called with `Some(type)`
  **Then** roots = all docs of that type, each followed by its `implements`-descendant subtree; docs above the anchor are excluded

- **Given** no anchor
  **When** `resolve_forest(store, None)` is called
  **Then** behaviour is identical to today (all DAG roots)

- **Given** `--anchor <type>`
  **When** `lazyspec context --json --anchor story` runs
  **Then** it emits the anchored forest; without `--anchor` it emits the whole-store forest

- **Given** a diamond (a doc with two anchor-type ancestors)
  **When** anchored
  **Then** the doc appears under each anchor root without infinite recursion (existing cycle/seen-set guard holds)

## Scope

### In Scope

- `resolve_forest` anchor parameter + descendant pruning
- `context --json --anchor <type>` CLI flag + help + README
- Reuse existing `topo_order` / cycle handling

### Out of Scope

- Lineage relation parameterisation (stays `implements`)
- TUI consumption ([[STORY-153|STORY-153-graph-view-pivot-sidebar-for-anchor-type-selection]])

---

## Relations

**Implemented by** — 0/1 complete

- 🟡 [[ITERATION-206|ITERATION-206-implement-engine-anchored-forest-and-context-anchor]] Implement engine anchored forest and context --anchor

**Implements**

- 🟢 [[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]] Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_206["ITERATION-206 Implement engine anchored forest and context --anchor"]
  RFC_049["RFC-049 Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping"]
  STORY_151["STORY-151 Engine anchored forest and context --json --anchor"]
  STORY_151 -->|implements| RFC_049
  ITERATION_206 -->|implements| STORY_151
  style STORY_151 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-151-engine-anchored-forest-and-context-json-anchor.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/stories/STORY-151-engine-anchored-forest-and-context-json-anchor.md) · mirror, do not edit here</sub>
