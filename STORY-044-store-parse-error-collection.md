# STORY-044 — Store parse error collection

🟢 `accepted` · [[story|Stories]] · 2026-03-08 · jkaloger · edited 2026-03-27

> **Implements** [[RFC-015|RFC-015-lenient-frontmatter-loading-with-warnings-and-fix-command]] Lenient frontmatter loading with warnings and fix command 🟢

## Context

`Store::load()` silently drops documents that fail frontmatter parsing. Users have no way to know that a document exists on disk but isn't being loaded. This story adds error tracking to the Store so parse failures become visible through existing CLI commands.

## Acceptance Criteria

### AC1: Parse errors are collected

- **Given** a document directory contains a markdown file with invalid frontmatter (e.g. missing `status` field)
  **When** `Store::load()` runs
  **Then** the file's path and error message are stored in a parse errors collection, and loading continues for remaining files

### AC2: Valid documents still load normally

- **Given** a mix of valid and invalid documents in the same directory
  **When** `Store::load()` runs
  **Then** all valid documents load successfully, and only invalid documents appear in the parse errors collection

### AC3: Validate reports parse errors

- **Given** the store contains parse errors from loading
  **When** the user runs `lazyspec validate --json`
  **Then** the output includes a `parse_errors` array with each entry containing `path` and `error` fields

### AC4: Status includes parse error count

- **Given** the store contains parse errors from loading
  **When** the user runs `lazyspec status --json`
  **Then** the output includes a `parse_errors` array listing the failed documents

## Scope

### In Scope

- Parse error collection in Store
- Surfacing errors in `validate` and `status` JSON output
- Handling all document load paths (flat files, index.md in folders, child documents)

### Out of Scope

- Fixing broken documents ([[STORY-045|STORY-045-frontmatter-fix-command]])
- TUI display of errors ([[STORY-046|STORY-046-tui-warnings-panel]])
- Changing which fields are required in frontmatter

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-037|ITERATION-037-store-parse-error-collection]] Store parse error collection

**Implements**

- 🟢 [[RFC-015|RFC-015-lenient-frontmatter-loading-with-warnings-and-fix-command]] Lenient frontmatter loading with warnings and fix command

**Related to**

- 🟡 [[SPEC-002|SPEC-002-document-store]] Document Store

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_037["ITERATION-037 Store parse error collection"]
  RFC_015["RFC-015 Lenient frontmatter loading with warnings and fix command"]
  SPEC_002["SPEC-002 Document Store"]
  STORY_044["STORY-044 Store parse error collection"]
  STORY_044 -->|implements| RFC_015
  ITERATION_037 -->|implements| STORY_044
  SPEC_002 -->|related-to| STORY_044
  style STORY_044 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-044-store-parse-error-collection.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/stories/STORY-044-store-parse-error-collection.md) · mirror, do not edit here</sub>
