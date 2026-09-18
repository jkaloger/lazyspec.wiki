# STORY-004 — Story and Iteration Document Types

🟢 `accepted` · [[story|Stories]] · 2026-03-05 · jkaloger · edited 2026-03-27
[[#document-types|Tag-document-types]] [[#search|Tag-search]] [[#validation|Tag-validation]]

> **Implements** [[RFC-002|RFC-002-ai-driven-workflow]] AI-Driven Development Workflow 🟢

## Context

The original Spec/Plan document types need to be renamed to Story/Iteration to better reflect the agent-driven development workflow. This also includes adding a search command, strict validation rules, and updated templates.

## Acceptance Criteria

### AC1: DocType rename

**Given** the codebase uses `DocType::Spec` and `DocType::Plan`
**When** the rename is applied
**Then** `DocType::Story` and `DocType::Iteration` are used throughout, with `type: story` and `type: iteration` in frontmatter

### AC2: Config directory rename

**Given** the config references `specs` and `plans` directories
**When** the rename is applied
**Then** directories are `stories` and `iterations` in both config and on disk

### AC3: Story template

**Given** a user runs `lazyspec create story "<title>"`
**When** the document is created
**Then** the template includes Context, Acceptance Criteria (with given/when/then), and Scope (In/Out) sections

### AC4: Iteration template

**Given** a user runs `lazyspec create iteration "<title>"`
**When** the document is created
**Then** the template includes Changes, Test Plan, and Notes sections

### AC5: Search command

**Given** a project with documents
**When** `lazyspec search <query>` is run
**Then** documents matching the query (case-insensitive substring across title, tags, body) are returned with match field and context snippet

### AC6: Search type filter

**Given** a search query with `--type <type>` flag
**When** the search is run
**Then** results are filtered to only the specified document type

### AC7: Strict validation - unlinked iterations

**Given** an iteration document without an `implements` relation to a story
**When** `lazyspec validate` is run
**Then** an `UnlinkedIteration` validation error is reported

### AC8: Strict validation - unlinked ADRs

**Given** an ADR document with no relations
**When** `lazyspec validate` is run
**Then** an `UnlinkedAdr` validation error is reported

## Scope

### In Scope

- `DocType` enum rename (Spec -> Story, Plan -> Iteration)
- Config and directory rename
- Story and Iteration default templates
- `Store::search` method
- `lazyspec search` CLI subcommand with `--type` and `--json` flags
- `UnlinkedIteration` and `UnlinkedAdr` validation error variants
- Updated tests throughout

### Out of Scope

- Agent skill files (covered by [[STORY-005|STORY-005-agent-workflow-skills]])
- New relationship types
- Body content indexing for fuzzy search in TUI

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[03|2026-03-05-ai-workflow-implementation]] AI-Driven Workflow Implementation

**Implements**

- 🟢 [[RFC-002|RFC-002-ai-driven-workflow]] AI-Driven Development Workflow

<details><summary>Graph</summary>

```mermaid
graph LR
  03["03 AI-Driven Workflow Implementation"]
  RFC_002["RFC-002 AI-Driven Development Workflow"]
  STORY_004["STORY-004 Story and Iteration Document Types"]
  STORY_004 -->|implements| RFC_002
  03 -->|implements| STORY_004
  03 -->|implements| STORY_004
  style STORY_004 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-004-story-iteration-types.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/stories/STORY-004-story-iteration-types.md) · mirror, do not edit here</sub>
