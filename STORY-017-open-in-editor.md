# STORY-017 — Open in Editor

🟢 `accepted` · [[story|Stories]] · 2026-03-05 · jkaloger · edited 2026-03-27
[[#tui|Tag-tui]]

> **Implements** [[RFC-006|RFC-006-tui-progressive-disclosure]] TUI Progressive Disclosure 🟢
>
> **Implements** [[RFC-011|RFC-011-tui-ux-refinements]] TUI UX Refinements 🟢

## Context

The TUI is read-only for document body content. Editing a document means finding its path, switching to another terminal, and opening it manually. Pressing `e` should open the selected document in the user's preferred editor, with the TUI suspending and resuming cleanly around the editor session.

## Acceptance Criteria

### AC1: Open document in $EDITOR

- **Given** a document is selected in the document list
  **When** the user presses `e`
  **Then** the TUI suspends, the document opens in `$EDITOR`, and the user can edit it

### AC2: Editor fallback chain

- **Given** `$EDITOR` is not set
  **When** the user presses `e`
  **Then** the TUI falls back to `$VISUAL`, then to `vi`

### AC3: TUI resumes after editor exits

- **Given** the editor is open with a document
  **When** the editor process exits
  **Then** the TUI resumes with the alternate screen restored and raw mode re-enabled

### AC4: Document reloads after editing

- **Given** the user edited a document's frontmatter or body in the editor
  **When** the TUI resumes
  **Then** the store reloads the edited document and the display reflects any changes

### AC5: Editor available in Types, Filters, and Graph modes

- **Given** the TUI is in Types, Filters, or Graph mode
  **When** a document is selected and the user presses `e`
  **Then** the editor opens for that document

## Scope

### In Scope

- Terminal suspend (leave alternate screen, disable raw mode)
- Spawning the editor process with the document's full path
- Terminal resume (re-enter alternate screen, enable raw mode)
- Document reload on resume
- `$EDITOR` / `$VISUAL` / `vi` fallback chain

### Out of Scope

- Inline editing within the TUI itself
- Opening multiple documents simultaneously
- Editor plugins or integrations

---

## Relations

**Implemented by** — 0/2 complete

- 🟢 [[ITERATION-025|ITERATION-025-open-in-editor]] Open in Editor
- 🟢 [[ITERATION-059|ITERATION-059-fix-editor-keystroke-lag-via-input-thread-pausing]] Fix editor keystroke lag via input thread pausing

**Implements**

- 🟢 [[RFC-006|RFC-006-tui-progressive-disclosure]] TUI Progressive Disclosure
- 🟢 [[RFC-011|RFC-011-tui-ux-refinements]] TUI UX Refinements

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_025["ITERATION-025 Open in Editor"]
  ITERATION_059["ITERATION-059 Fix editor keystroke lag via input thread pausing"]
  RFC_006["RFC-006 TUI Progressive Disclosure"]
  RFC_011["RFC-011 TUI UX Refinements"]
  STORY_017["STORY-017 Open in Editor"]
  STORY_017 -->|implements| RFC_006
  STORY_017 -->|implements| RFC_011
  ITERATION_025 -->|implements| STORY_017
  ITERATION_059 -->|implements| STORY_017
  style STORY_017 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-017-open-in-editor.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/stories/STORY-017-open-in-editor.md) · mirror, do not edit here</sub>
