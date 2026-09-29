# STORY-010 — Read-Only Relations Tab

🟢 `accepted` · [[story|Stories]] · 2026-03-05 · jkaloger · edited 2026-03-27

> **Implements** [[RFC-005|RFC-005-tui-flat-navigation-model]] TUI Flat Navigation Model 🟢

## Context

The Relations tab previously used a REVERSED highlight on the selected relation, which was visually heavy. The tab should be navigable (j/k to select, Enter to jump) but with a lighter visual treatment that makes it clear focus has shifted away from the document list.

## Acceptance Criteria

### AC1: Subtle selection indicator in relations

- **Given** a document with relations is selected and the Relations tab is active
  **When** the relations list renders
  **Then** the selected relation shows a cyan `>` prefix and bold cyan title, without REVERSED styling

### AC2: j/k navigate relations when Relations tab is active

- **Given** the Relations tab is active
  **When** the user presses `j` or `k`
  **Then** the relation selection changes (not the document list)

### AC3: Enter navigates to selected relation

- **Given** the Relations tab is active and a relation is selected
  **When** the user presses `Enter`
  **Then** the view navigates to the related document and switches back to Preview tab

### AC4: Relations display grouped by type

- **Given** a document with relations is selected
  **When** the user switches to the Relations tab with `Tab`
  **Then** all relations are listed grouped by type, with title and status

### AC5: Document list dims when Relations tab is active

- **Given** the Relations tab is active
  **When** the document list renders
  **Then** all document list items render in dark gray (filenames, status, tags) to indicate focus is elsewhere

## Scope

### In Scope

- Navigable relations with j/k and Enter
- Cyan `>` indicator and bold title for selected relation (no REVERSED)
- Dimmed document list when Relations tab is active
- Relations box gets cyan border when active

### Out of Scope

- Changing the Relations tab grouped layout
- Navigation model changes ([[STORY-009|STORY-009-flat-navigation-model]])
- Types panel border changes ([[STORY-011|STORY-011-simplified-border-highlighting]])

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-005|ITERATION-005-flat-navigation-and-read-only-relations]] Flat Navigation and Read-Only Relations

**Implements**

- 🟢 [[RFC-005|RFC-005-tui-flat-navigation-model]] TUI Flat Navigation Model

**Related to**

- 🟡 [[SPEC-022|SPEC-022-tui-search-overlay]] TUI Search Overlay
- 🟢 [[STORY-124|STORY-124-tui-relations-tab-consumes-unified-context-resolution]] TUI relations tab consumes unified context resolution

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_005["ITERATION-005 Flat Navigation and Read-Only Relations"]
  RFC_005["RFC-005 TUI Flat Navigation Model"]
  SPEC_022["SPEC-022 TUI Search Overlay"]
  STORY_010["STORY-010 Read-Only Relations Tab"]
  STORY_124["STORY-124 TUI relations tab consumes unified context resolution"]
  STORY_010 -->|implements| RFC_005
  ITERATION_005 -->|implements| STORY_010
  SPEC_022 -->|related-to| STORY_010
  STORY_124 -->|related-to| STORY_010
  style STORY_010 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-010-read-only-relations-tab.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/stories/STORY-010-read-only-relations-tab.md) · mirror, do not edit here</sub>
