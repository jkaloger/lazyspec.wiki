# STORY-001 — Document Model and Store

🟢 `accepted` · [[story|Stories]] · 2026-03-04 · jkaloger · edited 2026-03-27
[[#engine|Tag-engine]] [[#parsing|Tag-parsing]] [[#store|Tag-store]]

> **Implements** [[RFC-001|RFC-001-my-first-rfc]] Core Document Management Tool 🟢

## Context

lazyspec needs a core data layer that parses markdown files with YAML frontmatter, indexes them in memory, resolves typed relationships between documents, and validates link integrity. This is the foundation that both CLI and TUI consume.

## Acceptance Criteria

### AC1: Frontmatter parsing

**Given** a markdown file with a YAML frontmatter block (delimited by `---`)
**When** the file is loaded by the store
**Then** the title, type, status, author, date, tags, and related fields are parsed into a `DocMeta` struct

### AC2: Document type support

**Given** a document with `type: rfc`, `type: adr`, `type: spec`, or `type: plan`
**When** the type field is parsed
**Then** it maps to the corresponding `DocType` enum variant

### AC3: Store loading

**Given** a project root with configured doc directories containing markdown files
**When** `Store::load` is called
**Then** all documents across all configured directories are indexed by path, with only frontmatter parsed (body loaded lazily)

### AC4: Link graph resolution

**Given** documents with `related` entries containing typed relationships
**When** the store builds its link graph
**Then** both forward and reverse lookups are available (e.g. querying what implements a given RFC)

### AC5: Filtering and listing

**Given** a loaded store with documents of various types and statuses
**When** `Store::list` is called with a filter
**Then** only documents matching the filter criteria (type, status) are returned

### AC6: Validation

**Given** a store with documents containing `related` entries
**When** `Store::validate` is called
**Then** broken links (targets that don't resolve to existing documents) are reported as validation errors

## Scope

### In Scope

- `DocMeta` struct with all frontmatter fields
- `DocType` and `Status` enums with serde deserialization
- `Relation` struct with `RelationType` enum
- `Store` with load, list, get, get_body, related_to, and validate methods
- `LinkGraph` with forward and reverse lookups
- `Config` struct with directory, template, and naming settings
- Template rendering and filename generation

### Out of Scope

- CLI command implementations
- TUI rendering
- Full-text search
- File watching

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[03|2026-03-05-ai-workflow-implementation]] AI-Driven Workflow Implementation

**Implements**

- 🟢 [[RFC-001|RFC-001-my-first-rfc]] Core Document Management Tool

**Related to**

- 🟡 [[SPEC-002|SPEC-002-document-store]] Document Store

<details><summary>Graph</summary>

```mermaid
graph LR
  03["03 AI-Driven Workflow Implementation"]
  RFC_001["RFC-001 Core Document Management Tool"]
  SPEC_002["SPEC-002 Document Store"]
  STORY_001["STORY-001 Document Model and Store"]
  STORY_001 -->|implements| RFC_001
  03 -->|implements| STORY_001
  03 -->|implements| STORY_001
  SPEC_002 -->|related-to| STORY_001
  style STORY_001 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-001-document-model-and-store.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/stories/STORY-001-document-model-and-store.md) · mirror, do not edit here</sub>
