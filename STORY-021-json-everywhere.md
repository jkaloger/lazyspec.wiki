# STORY-021 — JSON Everywhere

🟢 `accepted` · [[story|Stories]] · 2026-03-05 · jkaloger · edited 2026-03-27
[[#cli|Tag-cli]] [[#agents|Tag-agents]] [[#json|Tag-json]]

> **Implements** [[RFC-007|RFC-007-agent-native-cli]] Agent-Native CLI 🟢

## Context

Agents parse CLI output programmatically. Some commands support `--json` (list, search, validate) but others don't (show). The document schema also varies between commands. Consistent JSON output on all commands with a shared document schema removes parsing ambiguity.

## Acceptance Criteria

### AC1: Show supports JSON

**Given** a document path or shorthand ID
**When** `lazyspec show <id> --json` is run
**Then** a JSON object is output containing the document's frontmatter fields and a `body` field with the markdown content

### AC2: Consistent document schema

**Given** any command that outputs document information with `--json`
**When** the output is parsed
**Then** document objects share the same schema: path, title, type, status, author, date, tags, related

### AC3: Create supports JSON

**Given** a valid document type and title
**When** `lazyspec create <type> <title> --json` is run
**Then** a JSON object is output containing the created document's path and frontmatter

### AC4: Context supports JSON

**Given** a document with implements relationships
**When** `lazyspec context <id> --json` is run
**Then** the chain array uses the same document schema as other commands

## Scope

### In Scope

- `--json` on `show` and `create`
- Consistent document schema across list, search, show, context, status
- Body included only in `show --json` (all others are frontmatter-only)

### Out of Scope

- JSON output on `update`, `delete`, `link`, `unlink` (mutation commands with simple confirmation output)
- Changing existing JSON output formats on list, search, validate

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-006|ITERATION-006-json-everywhere]] JSON Everywhere

**Implements**

- 🟢 [[RFC-007|RFC-007-agent-native-cli]] Agent-Native CLI

**Related to**

- 🟡 [[SPEC-008|SPEC-008-cli-framework-and-output]] CLI Framework and Output

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_006["ITERATION-006 JSON Everywhere"]
  RFC_007["RFC-007 Agent-Native CLI"]
  SPEC_008["SPEC-008 CLI Framework and Output"]
  STORY_021["STORY-021 JSON Everywhere"]
  STORY_021 -->|implements| RFC_007
  ITERATION_006 -->|implements| STORY_021
  SPEC_008 -->|related-to| STORY_021
  style STORY_021 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-021-json-everywhere.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/stories/STORY-021-json-everywhere.md) · mirror, do not edit here</sub>
