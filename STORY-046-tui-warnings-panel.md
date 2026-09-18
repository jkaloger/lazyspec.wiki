# STORY-046 — TUI warnings panel

🟢 `accepted` · [[story|Stories]] · 2026-03-08 · jkaloger · edited 2026-03-27

> **Implements** [[RFC-015|RFC-015-lenient-frontmatter-loading-with-warnings-and-fix-command]] Lenient frontmatter loading with warnings and fix command 🟢

## Context

Parse errors collected by the Store ([[STORY-044|STORY-044-store-parse-error-collection]]) need to be visible in the TUI so users can discover broken documents without switching to the CLI. This story adds a toggleable warnings panel.

## Acceptance Criteria

### AC1: Warnings panel toggles with `w`

- **Given** the TUI is running and the store has parse errors
  **When** the user presses `w`
  **Then** a warnings panel appears showing parse failure entries

### AC2: Panel shows path and error

- **Given** the warnings panel is open
  **When** the user views an entry
  **Then** each entry displays the file path and the parse error message

### AC3: Panel is scrollable

- **Given** the warnings panel is open and there are more errors than fit on screen
  **When** the user scrolls (j/k or arrow keys)
  **Then** the list scrolls to reveal additional entries

### AC4: Panel dismisses with `w` or Escape

- **Given** the warnings panel is open
  **When** the user presses `w` or `Escape`
  **Then** the panel closes and the main view is restored

### AC5: No panel when no errors

- **Given** the store has no parse errors
  **When** the user presses `w`
  **Then** nothing happens (no empty panel is shown)

## Scope

### In Scope

- Toggleable overlay/panel triggered by `w`
- Scrollable list of parse errors
- Dismiss with `w` or Escape

### Out of Scope

- Fixing documents from within the TUI
- Inline indicators on the document list
- Status bar error count (could be a follow-up)

---

## Relations

**Implemented by** — 0/2 complete

- 🟢 [[ITERATION-039|ITERATION-039-tui-warnings-panel]] TUI warnings panel
- 🟢 [[ITERATION-040|ITERATION-040-warnings-panel-fix-action-and-q-dismiss]] Warnings panel fix action and q dismiss

**Implements**

- 🟢 [[RFC-015|RFC-015-lenient-frontmatter-loading-with-warnings-and-fix-command]] Lenient frontmatter loading with warnings and fix command

**Related to**

- 🟡 [[SPEC-016|SPEC-016-tui-document-operations]] TUI Document Operations

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_039["ITERATION-039 TUI warnings panel"]
  ITERATION_040["ITERATION-040 Warnings panel fix action and q dismiss"]
  RFC_015["RFC-015 Lenient frontmatter loading with warnings and fix command"]
  SPEC_016["SPEC-016 TUI Document Operations"]
  STORY_046["STORY-046 TUI warnings panel"]
  STORY_046 -->|implements| RFC_015
  ITERATION_039 -->|implements| STORY_046
  ITERATION_040 -->|implements| STORY_046
  SPEC_016 -->|related-to| STORY_046
  style STORY_046 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-046-tui-warnings-panel.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/stories/STORY-046-tui-warnings-panel.md) · mirror, do not edit here</sub>
