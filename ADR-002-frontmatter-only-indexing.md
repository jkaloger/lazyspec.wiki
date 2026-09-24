# ADR-002 — Frontmatter-Only Indexing

⚫ `superseded` · [[adr|ADRs]] · 2026-03-04 · jkaloger · edited 2026-06-18
[[#performance|Tag-performance]] [[#store|Tag-store]]

> **Related to** [[RFC-001|RFC-001-my-first-rfc]] Core Document Management Tool 🟢

## Context

The store needs to load all documents on startup for the type counts, document lists, and link graph. Loading full file contents would be slow for large documentation sets.

## Decision

On startup, the store reads only the YAML frontmatter from each file (stopping at the second `---` delimiter). Document body content is loaded lazily via `Store::get_body` when a specific document is selected for preview.

This means the fuzzy search in the TUI operates on frontmatter fields only (title, tags, author), not body content. The CLI `search` command does load body content for full-text search, but this is acceptable since it's a one-shot operation.

## Consequences

- Fast startup regardless of document count or body size
- TUI fuzzy search is limited to frontmatter fields
- Body content is never cached in the store, re-read from disk on each access
- File watching only needs to re-parse frontmatter on change events

---

## Relations

**Related to**

- 🟢 [[RFC-001|RFC-001-my-first-rfc]] Core Document Management Tool

**Superseded by**

- 🟢 [[ADR-013|ADR-013-body-content-available-for-fuzzy-match-via-lazy-streaming-index]] Body content available for fuzzy match via lazy streaming index

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_002["ADR-002 Frontmatter-Only Indexing"]
  ADR_013["ADR-013 Body content available for fuzzy match via lazy streaming index"]
  RFC_001["RFC-001 Core Document Management Tool"]
  ADR_002 -->|related-to| RFC_001
  ADR_013 -->|supersedes| ADR_002
  style ADR_002 stroke-width:3px
```

</details>

<sub>Source: [docs/adrs/ADR-002-frontmatter-only-indexing.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/adrs/ADR-002-frontmatter-only-indexing.md) · mirror, do not edit here</sub>
