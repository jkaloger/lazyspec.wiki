# STORY-152 — Expose document attributes in show and status --json

🟢 `accepted` · [[story|Stories]] · 2026-06-23 · jkaloger · edited 2026-06-24

> **Implements** [[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]] Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping 🟢

<!-- intent: define a vertical slice of value with testable acceptance criteria -->

## Context

[[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]], principle 2: agents consume the same interface as humans. Once attributes are captured ([[STORY-150|STORY-150-custom-frontmatter-attribute-schema-capture-and-validation]]), they must appear in machine-readable output so agents and the TUI read them the same way.

## Acceptance Criteria

- **Given** a document with declared attributes
  **When** `lazyspec show <id> --json` runs
  **Then** the output includes an `attributes` object with typed values

- **Given** documents with attributes
  **When** `lazyspec status --json` runs
  **Then** each document entry includes its `attributes`

- **Given** a document with no attributes
  **When** either command runs with `--json`
  **Then** `attributes` is present and empty (stable shape for consumers)

## Scope

### In Scope

- Serialize `DocMeta` attributes into `show` and `status` `--json`
- README update for the new field

### Out of Scope

- Attribute schema/validation ([[STORY-150|STORY-150-custom-frontmatter-attribute-schema-capture-and-validation]])
- TUI rendering ([[STORY-153|STORY-153-graph-view-pivot-sidebar-for-anchor-type-selection]], [[STORY-154|STORY-154-graph-view-nested-table-with-config-columns-and-sort]])

---

## Relations

**Implemented by** — 0/1 complete

- 🟡 [[ITERATION-207|ITERATION-207-expose-document-attributes-in-show-and-status-json]] Expose document attributes in show and status JSON

**Implements**

- 🟢 [[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]] Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_207["ITERATION-207 Expose document attributes in show and status JSON"]
  RFC_049["RFC-049 Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping"]
  STORY_152["STORY-152 Expose document attributes in show and status --json"]
  STORY_152 -->|implements| RFC_049
  ITERATION_207 -->|implements| STORY_152
  style STORY_152 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-152-expose-document-attributes-in-show-and-status-json.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/stories/STORY-152-expose-document-attributes-in-show-and-status-json.md) · mirror, do not edit here</sub>
