# STORY-099 — Cross-backend relationship resolution

🟡 `draft` · [[story|Stories]] · 2026-03-27 · jkaloger · edited 2026-03-29

> **Implements** [[RFC-037|RFC-037-github-issues-document-store]] GitHub Issues Document Store 🟢

## Context

Documents can link to each other across storage backends. A github-issues iteration can implement a filesystem story. The engine resolves relationships by looking up document IDs in a unified index that spans filesystem, git-ref, and github-issues backends. `lazyspec context` renders the full relationship chain and `lazyspec validate` checks relationship integrity across backends.

## Acceptance Criteria

### AC: Unified document index loads all backends

Given documents exist in filesystem, git-ref, and github-issues backends
When the unified index is built
Then all documents from all configured backends are indexed and available for lookup

### AC: Cross-backend relationship resolution

Given a document in one backend references a document in another backend
When the relationship target is resolved
Then the target document is found and returned, regardless of backend type

### AC: Context command follows cross-backend chains

Given a document with relationships across backends
When `lazyspec context <id>` is executed
Then the full relationship chain is displayed with backend type indicated for each document

### AC: Validate detects broken cross-backend relationships

Given a document references a target that does not exist
When `lazyspec validate` is executed
Then a validation error is reported showing the broken reference and source document

### AC: Show command works with expanded relationships for all backend types

Given a github-issues document with relationships
When `lazyspec show <id>` is executed with relationship expansion enabled
Then relationships are resolved and displayed, including linked documents from other backends

## Scope

### In Scope

- Unified document index that aggregates filesystem, git-ref, and github-issues backends
- Cross-backend relationship resolution and target lookup
- Backend type information in context output
- Validation of relationship targets across backends
- Relationship expansion in show command for documents from any backend

### Out of Scope

- Relationship editing UI or CLI for cross-backend relationships
- New relationship types beyond existing `implements`, `references`, etc.
- Caching strategies or performance optimization of index lookups

---

## Relations

**Implemented by** — 0/3 complete

- 🟡 [[ITERATION-122|ITERATION-122-cross-backend-relationship-resolution]] Cross-backend relationship resolution
- 🟢 [[ITERATION-127|ITERATION-127-unified-document-index-for-all-backends]] Unified document index for all backends
- 🟡 [[ITERATION-128|ITERATION-128-cross-backend-validation-and-context]] Cross-backend validation and context

**Implements**

- 🟢 [[RFC-037|RFC-037-github-issues-document-store]] GitHub Issues Document Store

**Related to**

- 🟢 [[AUDIT-011|AUDIT-011-cross-backend-document-resolution]] Cross-backend document resolution

<details><summary>Graph</summary>

```mermaid
graph LR
  AUDIT_011["AUDIT-011 Cross-backend document resolution"]
  ITERATION_122["ITERATION-122 Cross-backend relationship resolution"]
  ITERATION_127["ITERATION-127 Unified document index for all backends"]
  ITERATION_128["ITERATION-128 Cross-backend validation and context"]
  RFC_037["RFC-037 GitHub Issues Document Store"]
  STORY_099["STORY-099 Cross-backend relationship resolution"]
  STORY_099 -->|implements| RFC_037
  AUDIT_011 -->|related-to| STORY_099
  ITERATION_122 -->|implements| STORY_099
  ITERATION_127 -->|implements| STORY_099
  ITERATION_128 -->|implements| STORY_099
  style STORY_099 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-099-cross-backend-relationship-resolution.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-099-cross-backend-relationship-resolution.md) · mirror, do not edit here</sub>
