# ITERATION-304 — Custom attributes in preview header

🟢 `complete` · [[iteration|Iterations]] · 2026-07-17 · agent · edited 2026-07-17

> **Implements** [[STORY-217|STORY-217-surface-custom-attributes-in-the-tui]] Surface custom attributes in the TUI 🟢

## Objective

Preview/detail header lists doc's custom attributes.

## Satisfies

[[STORY-217|STORY-217-surface-custom-attributes-in-the-tui]] AC1–AC4.

## Context

- Touch: `build_preview_header_lines` (`src/tui/views/panels.rs:932-996` — shows title/type/status/author/date/tags/provenance, skips attributes)
- Data: `DocMeta.attributes` (`src/engine/document.rs:327`), format via `attr_value_display` (`panels.rs:1724-1734`)

## Tasks

1. Header lines: one `name: value` per attribute, `attr_value_display` formatting, after tags/provenance.
2. Empty map → no rows. `AttrValue::Raw` displays too.
3. Test: header lines include attrs; empty attrs unchanged. `cargo test`.

## Out of scope

Editing attrs in TUI. Table columns (ITERATION under [[STORY-216|STORY-216-customisable-columns-in-the-types-view-doc-table]]).

## Verification

`cargo test`. Manual: doc w/ attrs → visible in preview pane, all stores.

---

## Relations

**Implements**

- 🟢 [[STORY-217|STORY-217-surface-custom-attributes-in-the-tui]] Surface custom attributes in the TUI

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_304["ITERATION-304 Custom attributes in preview header"]
  STORY_217["STORY-217 Surface custom attributes in the TUI"]
  ITERATION_304 -->|implements| STORY_217
  style ITERATION_304 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-304-custom-attributes-in-preview-header.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/iterations/ITERATION-304-custom-attributes-in-preview-header.md) · mirror, do not edit here</sub>
