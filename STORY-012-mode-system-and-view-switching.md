# STORY-012 — Mode System and View Switching

🟢 `accepted` · [[story|Stories]] · 2026-03-05 · jkaloger · edited 2026-03-27
[[#tui|Tag-tui]]

> **Implements** [[RFC-006|RFC-006-tui-progressive-disclosure]] TUI Progressive Disclosure 🟢

## Context

The TUI currently has a single, fixed layout: type panel on the left, document list and preview on the right. New capabilities (filters, metrics, graph) each need different right-side layouts, but the rendering pipeline assumes the same three-panel structure. A mode system allows the left panel to determine what the entire screen shows, with each mode owning the full layout.

## Acceptance Criteria

### AC1: View mode enum and state

- **Given** the TUI is running
  **When** the application initialises
  **Then** the view mode defaults to Types and is displayed in the title bar

### AC2: Backtick cycles modes

- **Given** the TUI is in Types mode
  **When** the user presses backtick
  **Then** the mode advances to the next mode in the cycle (Types -> Filters -> Metrics -> Graph -> Types)

### AC3: Mode indicator

- **Given** the TUI is in any mode
  **When** the screen renders
  **Then** the title bar shows the current mode name and a hint that backtick cycles modes

### AC4: Rendering dispatch

- **Given** the TUI is in a non-Types mode
  **When** the screen renders
  **Then** the right side shows the layout appropriate to that mode (skeleton panels with titles and borders are sufficient for this story)

### AC5: Types mode unchanged

- **Given** the TUI is in Types mode
  **When** the user navigates, previews, or interacts with documents
  **Then** all existing behaviour works identically to before the mode system was added

## Scope

### In Scope

- `ViewMode` enum (Types, Filters, Metrics, Graph)
- Backtick key handler for mode cycling
- Mode indicator in the title bar
- Rendering dispatch that calls mode-specific draw functions
- Skeleton renderers for Filters, Metrics, and Graph modes (borders and titles only)

### Out of Scope

- Actual content for Filters, Metrics, or Graph modes (covered by their own stories)
- Changes to existing Types mode behaviour

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-022|ITERATION-022-viewmode-enum-and-mode-switching]] ViewMode Enum and Mode Switching

**Implements**

- 🟢 [[RFC-006|RFC-006-tui-progressive-disclosure]] TUI Progressive Disclosure

**Related to**

- 🟡 [[SPEC-015|SPEC-015-tui-state-and-navigation]] TUI State and Navigation

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_022["ITERATION-022 ViewMode Enum and Mode Switching"]
  RFC_006["RFC-006 TUI Progressive Disclosure"]
  SPEC_015["SPEC-015 TUI State and Navigation"]
  STORY_012["STORY-012 Mode System and View Switching"]
  STORY_012 -->|implements| RFC_006
  ITERATION_022 -->|implements| STORY_012
  SPEC_015 -->|related-to| STORY_012
  style STORY_012 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-012-mode-system-and-view-switching.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/stories/STORY-012-mode-system-and-view-switching.md) · mirror, do not edit here</sub>
