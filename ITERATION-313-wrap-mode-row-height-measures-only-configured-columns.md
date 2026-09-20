# ITERATION-313 — Wrap-mode row height measures only configured columns

🟢 `complete` · [[iteration|Iterations]] · 2026-07-18 · unknown · edited 2026-07-18

> **Implements** [[STORY-216|STORY-216-customisable-columns-in-the-types-view-doc-table]] Customisable columns in the types view doc table 🟢
>
> **Related to** [[BUG-003|BUG-003-wrap-mode-measures-unconfigured-tag-provenance-columns-inflating-row-heights]] Wrap mode measures unconfigured tag/provenance columns, inflating row heights ⚪

## Objective

Wrap-mode TUI list row height counts tag/provenance wrap lines only when those columns configured. Fixes [[BUG-003|BUG-003-wrap-mode-measures-unconfigured-tag-provenance-columns-inflating-row-heights]].

## Satisfies

[[BUG-003|BUG-003-wrap-mode-measures-unconfigured-tag-provenance-columns-inflating-row-heights]] (defect under [[STORY-216|STORY-216-customisable-columns-in-the-types-view-doc-table]]). No new [[STORY-216|STORY-216-customisable-columns-in-the-types-view-doc-table]] AC — bug in the configurable-columns machinery [[STORY-216|STORY-216-customisable-columns-in-the-types-view-doc-table]] added.

## Context

- Layer: TUI only (src/tui). Engine/CLI untouched.
- Bug: `row_content_lines` (src/tui/views/panels.rs:449, called :818) measures tag+provenance wrap heights unconditionally → hidden columns inflate row lines. Non-default column configs only.
- Column set = `[tui.table] columns` ([[STORY-216|STORY-216-customisable-columns-in-the-types-view-doc-table]], `GraphConfig`/table config in src/engine/config.rs). Height calc + render must consult SAME set.

## Tasks

1. Test-first: TUI unit test — `row_content_lines` with columns config excluding tags+provenance on doc w/ many tags/provenance → height == configured-columns-only, NOT inflated. Add complementary case: columns INCLUDING tags/provenance still measured.
2. Gate tag-wrap + provenance-wrap measurement in `row_content_lines` (panels.rs:449) on configured column set (built-ins + custom-attr ids, same semantics as render at :818).
3. Confirm render path + height path read one shared column list (no divergence).

## Out of scope

- Non-wrap mode (already correct).
- Column config semantics/schema (owned by [[STORY-216|STORY-216-customisable-columns-in-the-types-view-doc-table]] base work).

## Principles/conventions

- CLAUDE.md: TUI depends on engine, never on CLI. TUI-only change.
- caveman comments: comment only non-obvious gating rationale.

## Verification

Config columns w/o tags/provenance + wrap mode + doc w/ many tags → row height unchanged vs a doc w/ none. `cargo test`.

---

## Relations

**Implements**

- 🟢 [[STORY-216|STORY-216-customisable-columns-in-the-types-view-doc-table]] Customisable columns in the types view doc table

**Related to**

- ⚪ [[BUG-003|BUG-003-wrap-mode-measures-unconfigured-tag-provenance-columns-inflating-row-heights]] Wrap mode measures unconfigured tag/provenance columns, inflating row heights

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_003["BUG-003 Wrap mode measures unconfigured tag/provenance columns, inflating row heights"]
  ITERATION_313["ITERATION-313 Wrap-mode row height measures only configured columns"]
  STORY_216["STORY-216 Customisable columns in the types view doc table"]
  ITERATION_313 -->|implements| STORY_216
  ITERATION_313 -->|related-to| BUG_003
  style ITERATION_313 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-313-wrap-mode-row-height-measures-only-configured-columns.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/iterations/ITERATION-313-wrap-mode-row-height-measures-only-configured-columns.md) · mirror, do not edit here</sub>
