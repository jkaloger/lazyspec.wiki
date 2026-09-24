# RFC-001 — Core Document Management Tool

🟢 `accepted` · [[rfc|RFCs]] · 2026-03-04 · jkaloger · edited 2026-03-12
[[#tui|Tag-tui]] [[#cli|Tag-cli]] [[#documentation|Tag-documentation]] [[#rust|Tag-rust]]

## Summary

A terminal-native tool for managing structured project documentation. Documents (RFCs, ADRs, Specs, Plans) are markdown files with YAML frontmatter, stored in configurable directories and linked through typed relationships.

The tool provides two interfaces: a CLI for scripting and agent integration, and a TUI dashboard for browsing and previewing documents.

## Problem

Project documentation lives in wikis, Google Docs, or scattered markdown files with no structure. There's no way to express relationships between documents (this ADR implements that RFC, this plan supersedes that one), no validation that links are correct, and no unified view across document types.

Existing tools either lock you into a specific platform or treat docs as flat files with no semantic structure.

## Design Intent

Documents are the unit of work. Each has a type, status lifecycle, author, tags, and typed relationships to other documents. The frontmatter schema is intentionally minimal but sufficient to support queries, filtering, and link validation.

The relationship model uses four types: `implements`, `supersedes`, `blocks`, and `related-to`. These are stored in the source document's frontmatter and resolved bidirectionally at query time.

### Architecture

Single Rust binary. No arguments launches the TUI. Subcommands run CLI operations.

```
lazyspec (binary)
  engine/    # Document model, store, queries, templates, linking
  cli/       # Clap commands that call into engine
  tui/       # Ratatui app that calls into engine
```

The engine is the shared core. CLI and TUI are thin consumers that compose engine primitives.

### Store Design

The Store loads all documents on startup by walking configured directories and parsing only frontmatter (stops at the second `---`). Body content is loaded lazily when a document is selected for preview. This keeps startup fast regardless of document count.

Mutations write to disk first, then update in-memory state. Disk is always the source of truth.

### TUI Layout

Three-panel dashboard:

- Left: document type selector with counts
- Top right: document list for selected type (title, status with color coding)
- Bottom right: rendered markdown preview of selected document

Navigation follows vim conventions (h/j/k/l), with `/` for fuzzy search and `?` for help.

### CLI Interface

```
lazyspec init                        # Create config and directories
lazyspec create <type> <title>       # Create from template
lazyspec list [type] [--status X]    # List docs, filterable
lazyspec show <path-or-id>           # Print doc to stdout
lazyspec update <path> --status X    # Update frontmatter fields
lazyspec delete <path>               # Remove doc
lazyspec link <from> <rel> <to>      # Add a relationship
lazyspec unlink <from> <rel> <to>    # Remove a relationship
lazyspec validate                    # Check frontmatter and links
```

All commands support `--json` for machine-readable output.

## Stories

1. Document model and store (parsing, indexing, link resolution, validation)
2. CLI commands (init, create, list, show, update, delete, link, unlink, validate)
3. TUI dashboard (layout, navigation, markdown preview, fuzzy search, file watching)

---

## Relations

**Implemented by** — 0/5 complete

- 🟢 [[RFC-006|RFC-006-tui-progressive-disclosure]] TUI Progressive Disclosure
- 🟢 [[STORY-001|STORY-001-document-model-and-store]] Document Model and Store
- 🟢 [[STORY-002|STORY-002-cli-commands]] CLI Commands
- 🟢 [[STORY-003|STORY-003-tui-dashboard]] TUI Dashboard
- 🟢 [[STORY-121|STORY-121-inverse-relationship-aliases-for-link-and-unlink]] Inverse relationship aliases for link and unlink

**Related to**

- 🟢 [[ADR-001|ADR-001-single-binary-architecture]] Single Binary Architecture
- ⚫ [[ADR-002|ADR-002-frontmatter-only-indexing]] ~~Frontmatter-Only Indexing~~
- 🟢 [[ADR-003|ADR-003-typed-relationships]] Typed Relationships Over Directory Nesting
- 🟢 [[RFC-003|RFC-003-tui-document-creation]] TUI Document Creation
- 🟢 [[RFC-004|RFC-004-tui-document-deletion]] TUI Document Deletion
- 🟡 [[RFC-034|RFC-034-spec-certification-and-drift-detection]] Spec Certification and Drift Detection

**Superseded by**

- 🟢 [[RFC-002|RFC-002-ai-driven-workflow]] AI-Driven Development Workflow

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_001["ADR-001 Single Binary Architecture"]
  ADR_002["ADR-002 Frontmatter-Only Indexing"]
  ADR_003["ADR-003 Typed Relationships Over Directory Nesting"]
  RFC_001["RFC-001 Core Document Management Tool"]
  RFC_002["RFC-002 AI-Driven Development Workflow"]
  RFC_003["RFC-003 TUI Document Creation"]
  RFC_004["RFC-004 TUI Document Deletion"]
  RFC_006["RFC-006 TUI Progressive Disclosure"]
  RFC_034["RFC-034 Spec Certification and Drift Detection"]
  STORY_001["STORY-001 Document Model and Store"]
  STORY_002["STORY-002 CLI Commands"]
  STORY_003["STORY-003 TUI Dashboard"]
  STORY_121["STORY-121 Inverse relationship aliases for link and unlink"]
  ADR_001 -->|related-to| RFC_001
  ADR_002 -->|related-to| RFC_001
  ADR_003 -->|related-to| RFC_001
  RFC_002 -->|supersedes| RFC_001
  RFC_003 -->|related-to| RFC_001
  RFC_004 -->|related-to| RFC_001
  RFC_006 -->|implements| RFC_001
  RFC_034 -->|related-to| RFC_001
  STORY_001 -->|implements| RFC_001
  STORY_002 -->|implements| RFC_001
  STORY_003 -->|implements| RFC_001
  STORY_121 -->|implements| RFC_001
  style RFC_001 stroke-width:3px
```

</details>

<sub>Source: [docs/rfcs/RFC-001-my-first-rfc.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/rfcs/RFC-001-my-first-rfc.md) · mirror, do not edit here</sub>
