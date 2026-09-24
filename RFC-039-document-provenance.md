# RFC-039 — Document Provenance

🟢 `accepted` · [[rfc|RFCs]] · 2026-04-29 · jkaloger · edited 2026-04-30

## Intent

Lazyspec documents capture decisions and requirements. Many originate from real-world sources: stakeholder interviews, design workshops, statutes or regulations. Today there is no machine-readable way to record "this requirement came from X". Tracing a clause back to its source is manual.

Add a free-form frontmatter field on every document that cites sources of truth. Modeled on `author`: a list of strings, surfaced in TUI as a column. KISS.

## Non-goals

- Per-requirement (per-AC) attribution. Doc-level only. Future iteration.
- Typed source kinds (person/workshop/legislation as enum). Free-form strings; the citation text says what it is.
- Sources as first-class lazyspec document types.
- Validating reachability or format of citations.
- General TUI frontmatter editing (author/tags/related). Provenance editing is in scope (see Story 4); other field editing remains deferred.

## Design

Add optional frontmatter field `provenance` on all document types. List of free-form strings:

```yaml
provenance:
  - "Alice Smith <alice@example.com>"
  - "2026-Q1 Compliance Workshop"
  - "GDPR Article 17 — https://gdpr-info.eu/art-17-gdpr/"
```

Each entry is one line of human-readable text. No structure beyond that. Empty strings rejected.

### Engine

`DocMeta` gains `pub provenance: Vec<String>`, defaulting to empty. No new module, no enum, no struct. Serde round-trips through existing frontmatter loader/writer (> [unresolved: engine/store.rs).]

### CLI

New subcommand group:

- `lazyspec provenance add <doc> <citation> [--json]`
- `lazyspec provenance remove <doc> <citation> [--json]`
- `lazyspec provenance list <doc> [--json]`
- `lazyspec provenance list --json` across all docs

All operations mutate frontmatter only. Reuse existing frontmatter writer.

### TUI

Add a `Provenance` column to document list views, alongside `Author`. Renders comma-joined entries, truncated to fit. Empty cell when none.

Document detail panel lists entries when present. From the detail panel, users may add a new provenance entry via a dedicated overlay (see Story 4); the overlay accepts a single free-form line and persists via the same engine path the CLI uses. Removing entries from the TUI is deferred — use the CLI for now.

### Search

Existing `lazyspec search` matches body and title. Extending to provenance strings is trivial (one more field in the match path); include in story 2 if cheap.

### Validation

- Empty strings rejected at frontmatter load.
- No other rules.

## Stories

1. **Engine support for provenance frontmatter** — `DocMeta` carries `provenance: Vec<String>`, serde round-trip, load-time validation, no CLI surface.
2. **CLI provenance subcommand** — `add` / `remove` / `list` (per-doc and global), all `--json`.
3. **TUI provenance column and detail** — list views show `Provenance` column; detail panel lists entries.
4. **TUI provenance add affordance** — detail-panel keybinding opens single-line overlay, appends entry to document frontmatter via engine. Add-only; remove deferred.

Story 1 blocks 2, 3, 4. Stories 2 and 3 parallel. Story 4 depends on Story 3 (detail panel must already render provenance).

## ADR candidates

- Frontmatter list vs Source-as-document-type (decided: list).
- Free-form strings vs typed kind enum (decided: free-form, see [[ADR-006|ADR-006-provenance-as-frontmatter-list-not-document-type]] update).

---

## Relations

**Implemented by** — 0/4 complete

- 🟢 [[STORY-110|STORY-110-engine-support-for-provenance-frontmatter]] Engine support for provenance frontmatter
- 🟢 [[STORY-111|STORY-111-cli-provenance-subcommand]] CLI provenance subcommand
- 🟢 [[STORY-112|STORY-112-tui-provenance-column-and-detail]] TUI provenance column and detail
- 🟢 [[STORY-113|STORY-113-tui-provenance-add-affordance]] TUI provenance add affordance

**Related to**

- 🟢 [[ADR-006|ADR-006-provenance-as-frontmatter-list-not-document-type]] Provenance as frontmatter list of free-form strings

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_006["ADR-006 Provenance as frontmatter list of free-form strings"]
  RFC_039["RFC-039 Document Provenance"]
  STORY_110["STORY-110 Engine support for provenance frontmatter"]
  STORY_111["STORY-111 CLI provenance subcommand"]
  STORY_112["STORY-112 TUI provenance column and detail"]
  STORY_113["STORY-113 TUI provenance add affordance"]
  ADR_006 -->|related-to| RFC_039
  STORY_110 -->|implements| RFC_039
  STORY_111 -->|implements| RFC_039
  STORY_112 -->|implements| RFC_039
  STORY_113 -->|implements| RFC_039
  style RFC_039 stroke-width:3px
```

</details>

<sub>Source: [docs/rfcs/RFC-039-document-provenance.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/rfcs/RFC-039-document-provenance.md) · mirror, do not edit here</sub>
