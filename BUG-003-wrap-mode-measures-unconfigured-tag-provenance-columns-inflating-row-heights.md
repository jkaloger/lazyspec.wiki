# BUG-003 — Wrap mode measures unconfigured tag/provenance columns, inflating row heights

⚪ `fixed` · [[bug|BUGs]] · 2026-07-18 · unknown · edited 2026-07-18

## Summary

In wrap mode, TUI list rows grow taller than needed: row height calculation measures tag and provenance column wrap heights even when those columns are not in the configured column set. Non-default column configs only.

## Reproduction

1. Configure TUI columns without tags/provenance.
2. Enable wrap mode.
3. View a doc with many tags or provenance entries — row takes extra vertical lines despite columns not rendering.

## Expected

Row height reflects only configured, rendered columns.

## Actual

`row_content_lines` (src/tui/views/panels.rs:449, called at :818) measures tags and provenance wrap heights unconditionally, so hidden columns still contribute to the row's line count.

## Fix direction

Gate tag/provenance measurement on the columns actually configured — height calculation and rendering must consult the same column set.

---

## Relations

**Related to**

- 🟢 [[ITERATION-313|ITERATION-313-wrap-mode-row-height-measures-only-configured-columns]] Wrap-mode row height measures only configured columns

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_003["BUG-003 Wrap mode measures unconfigured tag/provenance columns, inflating row heights"]
  ITERATION_313["ITERATION-313 Wrap-mode row height measures only configured columns"]
  ITERATION_313 -->|related-to| BUG_003
  style BUG_003 stroke-width:3px
```

</details>

<sub>Source: [docs/bugs/BUG-003-wrap-mode-measures-unconfigured-tag-provenance-columns-inflating-row-heights.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/bugs/BUG-003-wrap-mode-measures-unconfigured-tag-provenance-columns-inflating-row-heights.md) · mirror, do not edit here</sub>
