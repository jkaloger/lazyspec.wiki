# STORY-034 — Frontmatter Utility Extraction

🟢 `accepted` · [[story|Stories]] · 2026-03-06 · jkaloger · edited 2026-03-27
[[#refactor|Tag-refactor]]

> **Implements** [[RFC-012|RFC-012-architecture-review-yagni-dry-cleanup]] Architecture Review: YAGNI/DRY Cleanup 🟢

## Context

Five locations across the codebase independently read a markdown file, parse
its YAML frontmatter, modify the YAML, and reconstruct the file using
`format!("---\n{}---\n{}", new_yaml, body)`. This duplication means a
formatting fix or edge-case handling must be applied in five places.

## Acceptance Criteria

- **Given** the engine module
  **When** a caller needs to modify a document's frontmatter
  **Then** a shared utility function handles the read-parse-modify-write cycle

- **Given** `cli/ignore.rs`, `cli/link.rs`, and `tui/app.rs`
  **When** they modify frontmatter
  **Then** they delegate to the shared utility instead of inlining the pattern

- **Given** any existing CLI or TUI operation that modifies frontmatter
  **When** the refactor is complete
  **Then** behaviour is identical to before (no user-visible change)

## Scope

### In Scope

- Shared frontmatter rewrite utility in the engine module
- Replacing all 5 call-sites that use the `format!("---\n{}---\n{}")` pattern

### Out of Scope

- Changing frontmatter format or adding new frontmatter fields
- Modifying the document parsing logic in `engine/document.rs`
- Adding new CLI commands or TUI features

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-027|ITERATION-027-frontmatter-rewrite-utility]] Frontmatter Rewrite Utility

**Implements**

- 🟢 [[RFC-012|RFC-012-architecture-review-yagni-dry-cleanup]] Architecture Review: YAGNI/DRY Cleanup

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_027["ITERATION-027 Frontmatter Rewrite Utility"]
  RFC_012["RFC-012 Architecture Review: YAGNI/DRY Cleanup"]
  STORY_034["STORY-034 Frontmatter Utility Extraction"]
  STORY_034 -->|implements| RFC_012
  ITERATION_027 -->|implements| STORY_034
  style STORY_034 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-034-frontmatter-utility-extraction.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/stories/STORY-034-frontmatter-utility-extraction.md) · mirror, do not edit here</sub>
