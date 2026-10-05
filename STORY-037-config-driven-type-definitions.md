# STORY-037 — Config-driven type definitions

🟢 `accepted` · [[story|Stories]] · 2026-03-06 · jkaloger · edited 2026-03-27

> **Implements** [[RFC-013|RFC-013-custom-document-types]] Custom document types 🟢

## Context

Document types are hardcoded as a Rust enum (`DocType`) with four variants. The `Config::Directories` struct has one named field per type. This makes it impossible to add or replace types without code changes. [[RFC-013|RFC-013-custom-document-types]] introduces a `[[types]]` config array so users can define their own type set.

## Acceptance Criteria

- **Given** a `.lazyspec.toml` with no `[[types]]` section
  **When** the config is loaded
  **Then** the default types (rfc, adr, story, iteration) are available with their current directories, plurals, and prefixes

- **Given** a `.lazyspec.toml` with a `[[types]]` section defining custom types
  **When** the config is loaded
  **Then** only the custom types are available (defaults are replaced, not merged)

- **Given** a `[[types]]` entry with `name`, `plural`, `dir`, and `prefix` fields
  **When** the config is parsed
  **Then** a `TypeDef` is created with all four fields populated

- **Given** a `[[types]]` entry missing a required field
  **When** the config is parsed
  **Then** a clear error is returned indicating which field is missing

- **Given** the `DocType` enum is replaced with a `DocType(String)` newtype
  **When** a document's frontmatter contains `type: rfc` (or any configured type name)
  **Then** it deserializes into the corresponding `DocType` value

- **Given** a document with a `type:` value that doesn't match any configured type
  **When** the document is parsed
  **Then** an error is returned listing the valid type names

## Scope

### In Scope

- `[[types]]` config parsing with `name`, `plural`, `dir`, `prefix`
- `DocType` enum to `DocType(String)` newtype conversion
- `Config::Directories` struct replaced with `Vec<TypeDef>`
- Default type definitions matching current behavior
- Deserialization of `type:` frontmatter field against configured types

### Out of Scope

- Validation rules (covered by [[STORY-038|STORY-038-config-driven-validation-rules]])
- CLI command updates (covered by [[STORY-039|STORY-039-propagate-types-through-cli]])
- Custom statuses or relation types
- Migration tooling for existing `.lazyspec.toml` files

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-028|ITERATION-028-config-driven-type-definitions]] Config-driven type definitions

**Implements**

- 🟢 [[RFC-013|RFC-013-custom-document-types]] Custom document types

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_028["ITERATION-028 Config-driven type definitions"]
  RFC_013["RFC-013 Custom document types"]
  STORY_037["STORY-037 Config-driven type definitions"]
  STORY_037 -->|implements| RFC_013
  ITERATION_028 -->|implements| STORY_037
  style STORY_037 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-037-config-driven-type-definitions.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-037-config-driven-type-definitions.md) · mirror, do not edit here</sub>
