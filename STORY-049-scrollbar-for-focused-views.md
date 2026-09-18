# STORY-049 — Scrollbar for focused views

🟢 `accepted` · [[story|Stories]] · 2026-03-08 · jkaloger · edited 2026-03-27

> **Implements** [[RFC-018|RFC-018-tui-interaction-enhancements]] TUI Interaction Enhancements 🟢

## Context

Scrollable views in the TUI (document list, fullscreen preview, relations list) currently provide no visual indication of scroll position or content overflow. Users have no way to gauge how much content exists beyond the visible area. This story adds a `Scrollbar` widget from ratatui to focused scrollable views, following the styling defined in [[RFC-018|RFC-018-tui-interaction-enhancements]] Section 4.

## Acceptance Criteria

- **Given** the document list (Types mode or Filters mode) has more items than fit in the visible area
  **When** the document list view is focused
  **Then** a scrollbar renders on the right edge of the content area, inside the border

- **Given** the document list view is not focused (dimmed)
  **When** the list overflows the visible area
  **Then** no scrollbar is rendered

- **Given** the fullscreen preview is open with content longer than the visible area
  **When** the user scrolls through the preview
  **Then** a scrollbar renders on the right edge, and the thumb position reflects the current scroll offset

- **Given** the relations list overflows its visible area
  **When** the relations list view is focused
  **Then** a scrollbar renders on the right edge of the relations content area

- **Given** any scrollable view is focused and content does not overflow
  **When** the view renders
  **Then** no scrollbar is shown

- **Given** a scrollbar is visible
  **When** rendered
  **Then** the track uses `DarkGray` styling and the thumb uses `Cyan` to match the focused border color

- **Given** a scrollbar is visible
  **When** the user scrolls
  **Then** `ScrollbarState` reflects the correct total content length and current offset

## Scope

### In Scope

- Add ratatui `Scrollbar` widget to document list in Types and Filters modes
- Add `Scrollbar` widget to fullscreen preview
- Add `Scrollbar` widget to relations list
- Only render scrollbar when the view is focused (not dimmed) and content overflows the visible area
- Use `ScrollbarState` seeded with total content length and current scroll offset
- Style the scrollbar with a thin track in `DarkGray` and thumb in `Cyan`

### Out of Scope

- Table widget changes (covered by separate story)
- Viewport or scroll behavior changes (covered by scroll padding story)
- Tag editing functionality
- Scrollbar for any views not listed (e.g., help overlay)

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-043|ITERATION-043-scrollbar-widget-for-focused-views]] Scrollbar widget for focused views

**Implements**

- 🟢 [[RFC-018|RFC-018-tui-interaction-enhancements]] TUI Interaction Enhancements

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_043["ITERATION-043 Scrollbar widget for focused views"]
  RFC_018["RFC-018 TUI Interaction Enhancements"]
  STORY_049["STORY-049 Scrollbar for focused views"]
  STORY_049 -->|implements| RFC_018
  ITERATION_043 -->|implements| STORY_049
  style STORY_049 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-049-scrollbar-for-focused-views.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/stories/STORY-049-scrollbar-for-focused-views.md) · mirror, do not edit here</sub>
