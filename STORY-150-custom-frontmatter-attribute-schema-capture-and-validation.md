# STORY-150 — Custom frontmatter attribute schema, capture, and validation

🟢 `accepted` · [[story|Stories]] · 2026-06-23 · jkaloger · edited 2026-06-24

> **Implements** [[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]] Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping 🟢

<!-- intent: define a vertical slice of value with testable acceptance criteria -->

## Context

[[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]] foundation. `RawFrontmatter` (`document.rs:197`) silently drops unknown keys; there is no way to declare typed attributes (estimate, priority) or validate them. Every downstream slice (sort, columns) depends on this.

## Acceptance Criteria

- **Given** a type declares `[[types.attributes]]` with `name`, `kind`, optional `required`/`values`
  **When** config loads
  **Then** `TypeDef.attributes: Vec<AttrDef>` deserializes, with `AttrKind` one of int/float/string/enum/date/bool

- **Given** a document's frontmatter carries a declared attribute
  **When** the doc parses
  **Then** `DocMeta` exposes it typed in an attribute map; `date` reuses the existing custom deserializer

- **Given** an attribute value of the wrong kind, an enum value outside `values`, or a missing `required` attribute
  **When** `lazyspec validate` runs
  **Then** each is reported as an **error**

- **Given** a frontmatter key not declared on the type
  **When** `lazyspec validate` runs
  **Then** it is reported as a **warning**, and the doc still parses

## Scope

### In Scope

- `AttrDef`, `AttrKind`, `AttrValue` (incl. a raw/untyped variant for undeclared keys — see [[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]] review note)
- `TypeDef.attributes` deserialization with sensible defaults
- Frontmatter capture into `DocMeta`
- Validation rules wired into `lazyspec validate` at existing error/warning severities

### Out of Scope

- Any TUI or CLI `--json` surfacing ([[STORY-152|STORY-152-expose-document-attributes-in-show-and-status-json]])
- Sorting or display of attributes ([[STORY-154|STORY-154-graph-view-nested-table-with-config-columns-and-sort]])

---

## Relations

**Implemented by** — 0/1 complete

- 🟡 [[ITERATION-205|ITERATION-205-implement-custom-frontmatter-attribute-schema-and-validation]] Implement custom frontmatter attribute schema and validation

**Implements**

- 🟢 [[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]] Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_205["ITERATION-205 Implement custom frontmatter attribute schema and validation"]
  RFC_049["RFC-049 Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping"]
  STORY_150["STORY-150 Custom frontmatter attribute schema, capture, and validation"]
  STORY_150 -->|implements| RFC_049
  ITERATION_205 -->|implements| STORY_150
  style STORY_150 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-150-custom-frontmatter-attribute-schema-capture-and-validation.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/stories/STORY-150-custom-frontmatter-attribute-schema-capture-and-validation.md) · mirror, do not edit here</sub>
