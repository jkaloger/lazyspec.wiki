# STORY-035 — TUI Rendering Consolidation

🟡 `draft` · [[story|Stories]] · 2026-03-06 · jkaloger · edited 2026-03-27
[[#refactor|Tag-refactor]] [[#tui|Tag-tui]]

> **Implements** [[RFC-012|RFC-012-architecture-review-yagni-dry-cleanup]] Architecture Review: YAGNI/DRY Cleanup 🟢

## Context

The TUI's document list rendering logic is duplicated between `draw_doc_list`
(normal mode) and `draw_filters_mode`. Both build `ListItem` spans with the
same status colouring, title truncation, and tag display with overflow
counting. The tag-colour-span loop also appears three times in `ui.rs`.

## Acceptance Criteria

- **Given** the TUI renders a document list in normal mode
  **When** the list item construction logic is examined
  **Then** it uses a shared helper function, not inline span building

- **Given** the TUI renders a document list in filters mode
  **When** the list item construction logic is examined
  **Then** it uses the same shared helper as normal mode

- **Given** tags are rendered anywhere in the TUI
  **When** the tag-to-styled-span conversion is examined
  **Then** it uses a single shared function

- **Given** any TUI view that displays documents
  **When** this refactor is complete
  **Then** the visual output is identical to before

## Scope

### In Scope

- Extracting document list-item builder into a shared helper
- Extracting tag-span rendering into a shared function
- Both used by `draw_doc_list` and `draw_filters_mode`

### Out of Scope

- Changing visual styling or layout
- Adding new TUI features or modes
- Refactoring non-list rendering code

---

## Relations

**Implements**

- 🟢 [[RFC-012|RFC-012-architecture-review-yagni-dry-cleanup]] Architecture Review: YAGNI/DRY Cleanup

**Related to**

- 🟣 [[RFC-073|RFC-073-tui-rethink-one-list-many-scopes-a-command-palette]] TUI rethink: one list, many scopes, a command palette

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_012["RFC-012 Architecture Review: YAGNI/DRY Cleanup"]
  RFC_073["RFC-073 TUI rethink: one list, many scopes, a command palette"]
  STORY_035["STORY-035 TUI Rendering Consolidation"]
  STORY_035 -->|implements| RFC_012
  RFC_073 -->|related-to| STORY_035
  style STORY_035 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-035-tui-rendering-consolidation.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/stories/STORY-035-tui-rendering-consolidation.md) · mirror, do not edit here</sub>
