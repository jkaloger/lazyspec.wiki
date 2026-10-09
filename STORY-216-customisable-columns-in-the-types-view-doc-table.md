# STORY-216 — Customisable columns in the types view doc table

🟢 `complete` · [[story|Stories]] · 2026-07-17 · agent · edited 2026-07-18

## Value

As a lazyspec user, the doc-list table in the types view shows the columns I choose — including custom attributes — instead of the hardcoded seven.

## Context

- Types-view doc table is hardcoded: gutter, tree, ID, DOC, STATUS, TAGS, PROVENANCE (`src/tui/views/panels.rs` `doc_table_widths`, header ~860).
- Graph view already has the pattern to copy: `[tui.graph] columns` (`GraphConfig`, `src/engine/config.rs`), where unknown column ids resolve as custom attribute names (`graph_column_cell`).

## Acceptance Criteria

- AC1: `.lazyspec.toml` supports column config for the types-view doc table (e.g. `[tui.table] columns = [\"status\", \"tags\", \"provenance\"]`), same id semantics as graph columns: built-ins plus any custom attribute name.
- AC2: default column set matches today's table — no visual change without config.
- AC3: gutter, tree, ID, DOC remain fixed leading columns; configured columns follow.
- AC4: `lazyspec config --json` exposes the column config; config write round-trips it.
- AC5: README documents the config block.

## Out of scope

Interactive column toggling from inside the TUI; per-type column sets.

---

## Relations

**Implemented by** — 2/2 complete

- 🟢 [[ITERATION-303|ITERATION-303-configurable-doc-table-columns-via-tui-table]] Configurable doc-table columns via tui.table
- 🟢 [[ITERATION-313|ITERATION-313-wrap-mode-row-height-measures-only-configured-columns]] Wrap-mode row height measures only configured columns

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_303["ITERATION-303 Configurable doc-table columns via tui.table"]
  ITERATION_313["ITERATION-313 Wrap-mode row height measures only configured columns"]
  STORY_216["STORY-216 Customisable columns in the types view doc table"]
  ITERATION_303 -->|implements| STORY_216
  ITERATION_313 -->|implements| STORY_216
  style STORY_216 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-216-customisable-columns-in-the-types-view-doc-table.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/stories/STORY-216-customisable-columns-in-the-types-view-doc-table.md) · mirror, do not edit here</sub>
