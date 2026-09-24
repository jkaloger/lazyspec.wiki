# STORY-064 — Sqids numbering and config

🟢 `accepted` · [[story|Stories]] · 2026-03-16 · agent · edited 2026-03-27

> **Implements** [[RFC-027|RFC-027-sqids-document-numbering]] Sqids Document Numbering 🟢

## Context

Document numbering currently uses sequential integers (`RFC-001`, `RFC-002`). This breaks in distributed workflows where two branches can independently claim the same number. Sqids provides short, unique, non-sequential IDs as an alternative strategy, configured per-type.

This story covers the core numbering infrastructure: the `sqids` dependency, config parsing, ID generation dispatch, and integration with the `create` command. ID resolution and migration are handled in separate stories.

## Acceptance Criteria

- **Given** a `.lazyspec.toml` with `numbering = "sqids"` on a type and a valid `[numbering.sqids]` section
  **When** `lazyspec create` is run for that type
  **Then** the generated document filename uses a sqids-encoded ID (e.g. `RFC-k3f-my-title.md`)

- **Given** a `.lazyspec.toml` with no `numbering` field on a type
  **When** `lazyspec create` is run for that type
  **Then** the document uses incremental numbering as before

- **Given** a `.lazyspec.toml` with `numbering = "incremental"` on a type
  **When** `lazyspec create` is run for that type
  **Then** the document uses incremental numbering as before

- **Given** a `[numbering.sqids]` section with a `salt` value
  **When** sqids IDs are generated
  **Then** the salt influences the output alphabet so IDs differ from the unsalted default

- **Given** a `[numbering.sqids]` section with `min_length = 5`
  **When** a sqids ID is generated
  **Then** the ID is at least 5 characters long

- **Given** a `[numbering.sqids]` section with `min_length` outside the range 1-10
  **When** the config is loaded
  **Then** validation fails with a clear error message

- **Given** `numbering = "sqids"` on a type but no `[numbering.sqids]` section with a `salt`
  **When** the config is loaded
  **Then** validation fails indicating that `salt` is required for sqids numbering

- **Given** a directory with existing sqids-numbered documents
  **When** `lazyspec create` generates the next ID
  **Then** the input integer is `count + 1` of existing documents, and if the resulting filename collides, the input increments until no collision occurs

- **Given** sqids numbering is configured
  **When** a document is created
  **Then** the ID portion of the filename is lowercase

## Scope

### In Scope

- Add `sqids` crate dependency
- `NumberingStrategy` enum (`Incremental`, `Sqids`)
- `SqidsConfig` struct (`min_length`, `alphabet`, `salt`)
- Parse `numbering` field on `[[types]]` entries
- Parse `[numbering.sqids]` global config section
- `next_id` function that dispatches to incremental or sqids generation
- Update `create` command to use `next_id`
- Validate: `salt` required when sqids is used, `min_length` in range 1-10

### Out of Scope

- ID resolution changes (`extract_id_from_name`, `resolve_shorthand`) -- Story B
- `fix --renumber` migration between strategies -- Story C
- Changes to `lazyspec validate` document-level validation
- Custom per-type sqids config (all sqids types share one global config)

---

## Relations

**Implemented by** — 0/4 complete

- 🟢 [[ITERATION-076|ITERATION-076-sort-documents-by-date]] Sort documents by date
- 🟢 [[ITERATION-077|ITERATION-077-fix-sqids-distributed-collision-timestamp-entropy]] Fix sqids distributed collision - timestamp entropy
- 🟢 [[ITERATION-078|ITERATION-078-widen-tui-id-column-for-sqids-ids]] Widen TUI ID column for sqids IDs
- 🟢 [[ITERATION-089|ITERATION-089-sqids-numbering-and-config]] Sqids numbering and config

**Implements**

- 🟢 [[RFC-027|RFC-027-sqids-document-numbering]] Sqids Document Numbering

**Related to**

- 🟡 [[SPEC-009|SPEC-009-document-creation]] Document Creation

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_076["ITERATION-076 Sort documents by date"]
  ITERATION_077["ITERATION-077 Fix sqids distributed collision - timestamp entropy"]
  ITERATION_078["ITERATION-078 Widen TUI ID column for sqids IDs"]
  ITERATION_089["ITERATION-089 Sqids numbering and config"]
  RFC_027["RFC-027 Sqids Document Numbering"]
  SPEC_009["SPEC-009 Document Creation"]
  STORY_064["STORY-064 Sqids numbering and config"]
  STORY_064 -->|implements| RFC_027
  ITERATION_076 -->|implements| STORY_064
  ITERATION_077 -->|implements| STORY_064
  ITERATION_078 -->|implements| STORY_064
  ITERATION_089 -->|implements| STORY_064
  SPEC_009 -->|related-to| STORY_064
  style STORY_064 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-064-sqids-numbering-and-config.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/stories/STORY-064-sqids-numbering-and-config.md) · mirror, do not edit here</sub>
