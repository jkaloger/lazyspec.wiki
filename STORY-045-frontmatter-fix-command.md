# STORY-045 — Frontmatter fix command

🟢 `accepted` · [[story|Stories]] · 2026-03-08 · jkaloger · edited 2026-03-27

> **Implements** [[RFC-015|RFC-015-lenient-frontmatter-loading-with-warnings-and-fix-command]] Lenient frontmatter loading with warnings and fix command 🟢

## Context

Once parse errors are visible ([[STORY-044|STORY-044-store-parse-error-collection]]), users need a way to fix broken documents without manually editing YAML. This story adds a `lazyspec fix` command that fills in missing required frontmatter fields with sensible defaults.

## Acceptance Criteria

### AC1: Fix fills missing fields with defaults

- **Given** a document is missing required frontmatter fields (e.g. no `status`, no `tags`)
  **When** the user runs `lazyspec fix <path>`
  **Then** the missing fields are added with default values (status: draft, tags: [], date: today, author from git config) and existing fields are preserved

### AC2: Fix preserves document body

- **Given** a document has markdown content below the frontmatter
  **When** the user runs `lazyspec fix <path>`
  **Then** the body content is unchanged after the fix

### AC3: Dry run shows changes without writing

- **Given** a document with missing frontmatter fields
  **When** the user runs `lazyspec fix --dry-run <path>`
  **Then** the output shows what fields would be added, but the file on disk is unchanged

### AC4: Fix all documents with no path argument

- **Given** multiple documents have parse errors
  **When** the user runs `lazyspec fix` with no path arguments
  **Then** all documents with parse errors are fixed

### AC5: JSON output

- **Given** a document that needs fixing
  **When** the user runs `lazyspec fix --json <path>`
  **Then** the output is structured JSON with the path, fields added, and whether the file was written

### AC6: Type inference from directory

- **Given** a document in the `rfcs/` directory that is missing the `type` field
  **When** the user runs `lazyspec fix <path>`
  **Then** the `type` field is set based on the configured directory mapping (e.g. `rfcs/` -> `rfc`)

## Scope

### In Scope

- `lazyspec fix` subcommand with `--dry-run` and `--json` flags
- Default value inference for all required fields
- Fixing specific files by path or all broken files at once
- Handling files with no frontmatter delimiters (wrap content with generated block)

### Out of Scope

- Interactive field prompting
- Fixing semantic issues (broken links, invalid status transitions)
- TUI integration ([[STORY-046|STORY-046-tui-warnings-panel]])

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-038|ITERATION-038-frontmatter-fix-command]] Frontmatter fix command

**Implements**

- 🟢 [[RFC-015|RFC-015-lenient-frontmatter-loading-with-warnings-and-fix-command]] Lenient frontmatter loading with warnings and fix command

**Related to**

- 🟡 [[SPEC-013|SPEC-013-frontmatter-fix-and-repair]] Frontmatter Fix and Repair

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_038["ITERATION-038 Frontmatter fix command"]
  RFC_015["RFC-015 Lenient frontmatter loading with warnings and fix command"]
  SPEC_013["SPEC-013 Frontmatter Fix and Repair"]
  STORY_045["STORY-045 Frontmatter fix command"]
  STORY_045 -->|implements| RFC_015
  ITERATION_038 -->|implements| STORY_045
  SPEC_013 -->|related-to| STORY_045
  style STORY_045 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-045-frontmatter-fix-command.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/stories/STORY-045-frontmatter-fix-command.md) · mirror, do not edit here</sub>
