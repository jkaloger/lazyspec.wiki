# ADR-003 — Typed Relationships Over Directory Nesting

🟢 `accepted` · [[adr|ADRs]] · 2026-03-04 · jkaloger · edited 2026-03-27
[[#architecture|Tag-architecture]] [[#relationships|Tag-relationships]]

> **Related to** [[RFC-001|RFC-001-my-first-rfc]] Core Document Management Tool 🟢

## Context

Documents need to reference each other. Options considered:

1. **Directory nesting** - put iterations inside story directories (e.g. `stories/auth/iterations/`)
2. **Naming conventions** - prefix iteration filenames with story ID
3. **Typed relationships in frontmatter** - explicit `related` field with relation types

## Decision

Typed relationships in frontmatter using four relation types: `implements`, `supersedes`, `blocks`, and `related-to`. Relationships are stored in the source document's `related` array and resolved bidirectionally by the store's `LinkGraph`.

```yaml
related:
  - implements: docs/stories/STORY-001-user-auth.md
  - supersedes: docs/rfcs/RFC-000-old.md
```

## Consequences

- Documents are flat within their type directory, no nesting complexity
- Relationships are explicit and queryable (find all documents that implement [[RFC-001|RFC-001-my-first-rfc]])
- Validation can check link integrity (target must exist)
- Moving files breaks links since relationships use relative paths
- No implicit relationships, everything must be declared

---

## Relations

**Related to**

- 🟢 [[ADR-007|ADR-007-inverse-relationship-keywords-are-write-time-aliases]] Inverse relationship keywords are write-time aliases
- 🟢 [[RFC-001|RFC-001-my-first-rfc]] Core Document Management Tool

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_003["ADR-003 Typed Relationships Over Directory Nesting"]
  ADR_007["ADR-007 Inverse relationship keywords are write-time aliases"]
  RFC_001["RFC-001 Core Document Management Tool"]
  ADR_003 -->|related-to| RFC_001
  ADR_007 -->|related-to| ADR_003
  style ADR_003 stroke-width:3px
```

</details>

<sub>Source: [docs/adrs/ADR-003-typed-relationships.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/adrs/ADR-003-typed-relationships.md) · mirror, do not edit here</sub>
