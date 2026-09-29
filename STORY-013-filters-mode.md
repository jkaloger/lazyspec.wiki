# STORY-013 — Filters Mode

🟢 `accepted` · [[story|Stories]] · 2026-03-05 · jkaloger · edited 2026-03-27
[[#tui|Tag-tui]]

> **Implements** [[RFC-006|RFC-006-tui-progressive-disclosure]] TUI Progressive Disclosure 🟢

## Context

As document counts grow, browsing the full list per type becomes unwieldy. The store already supports filtering by status and tag, but the TUI doesn't expose this. Filters mode replaces the type panel with filter controls and applies them to the document list in real time.

## Acceptance Criteria

### AC1: Filter controls panel

- **Given** the TUI is in Filters mode
  **When** the screen renders
  **Then** the left panel shows filter fields for status and tag

### AC2: Navigate filter fields

- **Given** the TUI is in Filters mode
  **When** the user presses `Tab/Shift-Tab`
  **Then** focus moves between filter fields

### AC3: Cycle filter values

- **Given** a filter field is focused
  **When** the user presses `h/l`
  **Then** the field cycles through available values (including "all" as the default)

### AC4: Document list filters in real time

- **Given** one or more filters are active
  **When** the filter value changes
  **Then** the document list on the right updates immediately to show only matching documents

### AC5: Filtered count display

- **Given** filters are active
  **When** the document list renders
  **Then** the title shows the filtered count and total (e.g. "Documents (3 of 12)")

### AC6: Clear filters

- **Given** one or more filters are active
  **When** the user selects "clear filters" and presses Enter
  **Then** all filters reset to their defaults and the document list shows all documents

### AC7: Preview and relations work with filtered list

- **Given** filters are active and a filtered document is selected
  **When** the user views the Preview or Relations tab
  **Then** the preview shows the selected filtered document's content

## Scope

### In Scope

- Filter state fields on App (status, tag)
- Filter controls panel rendering and interaction
- Filter application to the document list

### Out of Scope

- Free-text filter input (values are cycled from available options)
- Saving filter presets
- Type filtering (the Types mode type selector serves this purpose)

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-026|ITERATION-026-minimal-filters-mode]] Minimal Filters Mode

**Implements**

- 🟢 [[RFC-006|RFC-006-tui-progressive-disclosure]] TUI Progressive Disclosure

**Related to**

- 🟡 [[SPEC-021|SPEC-021-tui-filters-view]] TUI Filters View

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_026["ITERATION-026 Minimal Filters Mode"]
  RFC_006["RFC-006 TUI Progressive Disclosure"]
  SPEC_021["SPEC-021 TUI Filters View"]
  STORY_013["STORY-013 Filters Mode"]
  STORY_013 -->|implements| RFC_006
  ITERATION_026 -->|implements| STORY_013
  SPEC_021 -->|related-to| STORY_013
  style STORY_013 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-013-filters-mode.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/stories/STORY-013-filters-mode.md) · mirror, do not edit here</sub>
