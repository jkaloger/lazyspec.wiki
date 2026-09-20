# ITERATION-078 — Widen TUI ID column for sqids IDs

🟢 `accepted` · [[iteration|Iterations]] · 2026-03-18 · agent · edited 2026-03-27

> **Implements** [[STORY-064|STORY-064-sqids-numbering-and-config]] Sqids numbering and config 🟢

## Context

[[ITERATION-077|ITERATION-077-fix-sqids-distributed-collision-timestamp-entropy]] changed sqids IDs from ~3 chars to ~6 chars (timestamp-based input). The longest display ID is now `ITERATION-<6chars>` = 17 chars. The TUI ID column is hardcoded at 14 chars, which will truncate sqids IDs on longer prefixes.

## Changes

### Task 1: Widen ID column and format string

**Files:**
- Modify: `src/tui/ui.rs`

**What to implement:**

In `doc_table_widths()` (line 250), change the ID column constraint from `Constraint::Length(14)` to `Constraint::Length(18)`. This accommodates `ITERATION-` (10 chars) + 6-char sqids ID + 2 chars padding for the `! ` duplicate prefix.

In `doc_row_cells()` (line 272), update the format string from `format!("{:<14}", id)` to `format!("{:<18}", id)` to match.

**How to verify:**
```
cargo test
```
Then visually confirm with `cargo run` that IDs render without truncation.

## Test Plan

- All existing TUI tests pass (column width change doesn't break layout logic)
- Visual: `ITERATION-077` and longer sqids IDs render fully in the ID column

## Notes

The agent session ID column also uses `Constraint::Length(14)` but agent session IDs are a fixed format unrelated to document IDs, so it should not be changed.

---

## Relations

**Implements**

- 🟢 [[STORY-064|STORY-064-sqids-numbering-and-config]] Sqids numbering and config

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_078["ITERATION-078 Widen TUI ID column for sqids IDs"]
  STORY_064["STORY-064 Sqids numbering and config"]
  ITERATION_078 -->|implements| STORY_064
  style ITERATION_078 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-078-widen-tui-id-column-for-sqids-ids.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/iterations/ITERATION-078-widen-tui-id-column-for-sqids-ids.md) · mirror, do not edit here</sub>
