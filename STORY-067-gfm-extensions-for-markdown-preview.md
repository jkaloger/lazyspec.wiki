# STORY-067 — GFM extensions for markdown preview

🟢 `accepted` · [[story|Stories]] · 2026-03-18 · jkaloger · edited 2026-03-27
[[#tui|Tag-tui]] [[#markdown|Tag-markdown]] [[#gfm|Tag-gfm]]

> **Implements** [[RFC-017|RFC-017-better-markdown-preview]] Better markdown preview 🟢

## Context

The TUI preview panel renders markdown using `tui_markdown::from_str()` with default options. This means GFM extensions like tables, admonitions, and footnotes are parsed as plain text rather than rendered with their intended formatting. The underlying `pulldown-cmark` parser supports these features via option flags, but they aren't enabled.

## Acceptance Criteria

- **Given** a document contains a GFM table (pipe-delimited rows with a header separator)
  **When** the document is displayed in the TUI preview panel
  **Then** the table renders with aligned columns and visible cell borders

- **Given** a document contains a GFM admonition block (`> [!NOTE]`, `> [!WARNING]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!CAUTION]`)
  **When** the document is displayed in the TUI preview panel
  **Then** the admonition renders with its type label visible and content visually distinguished from surrounding text

- **Given** a document contains footnote references and definitions (`[^1]` / `[^1]: ...`)
  **When** the document is displayed in the TUI preview panel
  **Then** footnote references are visually indicated and definitions are rendered at the bottom of the document

- **Given** a document contains strikethrough text (`~~deleted~~`)
  **When** the document is displayed in the TUI preview panel
  **Then** the text renders with strikethrough styling

- **Given** a document contains task list items (`- [ ]` / `- [x]`)
  **When** the document is displayed in the TUI preview panel
  **Then** checkboxes render as empty or checked indicators

## Scope

### In Scope

- Enabling `pulldown-cmark` GFM option flags in the markdown preview renderer
- Table rendering with column alignment
- Admonition block rendering with type labels
- Footnote rendering
- Strikethrough and task list rendering (verifying these work with the new options)

### Out of Scope

- Diagram rendering (d2/mermaid) -- covered by [[STORY-063|STORY-063-diagram-rendering-pipeline]]
- Open-in-editor keybinding -- separate story under [[RFC-017|RFC-017-better-markdown-preview]]
- Custom table styling or interactive table features
- Editing markdown from within the preview

---

## Relations

**Implemented by** — 0/3 complete

- 🟢 [[ITERATION-088|ITERATION-088-gfm-extensions-tables-admonitions-footnotes]] GFM extensions: tables, admonitions, footnotes
- 🟢 [[ITERATION-090|ITERATION-090-fix-gfm-pipeline-dropping-line-level-styles]] Fix GFM pipeline dropping line-level styles
- 🟡 [[SPEC-017|SPEC-017-tui-content-rendering]] TUI Content Rendering

**Implements**

- 🟢 [[RFC-017|RFC-017-better-markdown-preview]] Better markdown preview

**Related to**

- 🟡 [[RFC-033|RFC-033-unified-markdown-rendering-pipeline]] Unified markdown rendering pipeline

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_088["ITERATION-088 GFM extensions: tables, admonitions, footnotes"]
  ITERATION_090["ITERATION-090 Fix GFM pipeline dropping line-level styles"]
  RFC_017["RFC-017 Better markdown preview"]
  RFC_033["RFC-033 Unified markdown rendering pipeline"]
  SPEC_017["SPEC-017 TUI Content Rendering"]
  STORY_067["STORY-067 GFM extensions for markdown preview"]
  STORY_067 -->|implements| RFC_017
  ITERATION_088 -->|implements| STORY_067
  ITERATION_090 -->|implements| STORY_067
  RFC_033 -->|related-to| STORY_067
  SPEC_017 -->|implements| STORY_067
  style STORY_067 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-067-gfm-extensions-for-markdown-preview.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/stories/STORY-067-gfm-extensions-for-markdown-preview.md) · mirror, do not edit here</sub>
