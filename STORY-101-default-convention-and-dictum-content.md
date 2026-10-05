# STORY-101 — Default Convention and Dictum Content

🟢 `accepted` · [[story|Stories]] · 2026-03-27 · jkaloger · edited 2026-03-29

> **Implements** `docs/rfcs/RFC-034-convention-and-dictum-document-types.md`  ⚪

## Context

[[RFC-034|RFC-034-spec-certification-and-drift-detection]] introduces convention and dictum document types. For these types to be useful out of the box, `lazyspec init` needs to register them in the default config and scaffold starter content. This story covers the default type definitions and the skeleton files that `init` creates.

## Acceptance Criteria

- Given the default type configuration,
  When a user inspects the built-in types,
  Then a `convention` type entry exists with `name = "convention"`, `plural = "convention"`, `dir = "docs/convention"`, `prefix = "CONVENTION"`, `icon = "📜"`, and `singleton = true`

- Given the default type configuration,
  When a user inspects the built-in types,
  Then a `dictum` type entry exists with `name = "dictum"`, `plural = "dicta"`, `dir = "docs/convention"`, `prefix = "DICTUM"`, `icon = "⚖"`, and `parent_type = "convention"`

- Given a fresh project with convention type configured,
  When a user runs `lazyspec init`,
  Then `docs/convention/index.md` is created with valid convention frontmatter (type: convention, status: draft) and a preamble explaining the document's purpose

- Given a fresh project with convention type configured,
  When a user runs `lazyspec init`,
  Then `docs/convention/example.md` is created with valid dictum frontmatter (type: dictum, status: draft, tags: [example]) and placeholder content explaining the dictum format

- Given the skeleton convention `index.md`,
  When the file is created by `init`,
  Then the `date` field is populated with the current date and `author` defaults to "unknown"

- Given the skeleton dictum `example.md`,
  When the file is created by `init`,
  Then the `date` field is populated with the current date and `author` defaults to "unknown"

- Given an existing project where `docs/convention/index.md` already exists,
  When a user runs `lazyspec init`,
  Then the existing convention and dictum files are not overwritten

## Scope

### In Scope

- Convention and dictum entries in the `default_types` configuration
- Skeleton `docs/convention/index.md` content created by `lazyspec init`
- Skeleton `docs/convention/example.md` content created by `lazyspec init`
- Template variable substitution for `{date}` and `{author}` in skeleton files

### Out of Scope

- `singleton` and `parent_type` fields on `TypeDef`, and their enforcement in create/validation (Story 1)
- `lazyspec convention` CLI subcommand and its flags (Story 2)
- Skill preflight dictum loading and boot hook configuration (Story 4)

---

## Relations

**Implemented by** — 0/3 complete

- 🟢 [[ITERATION-120|ITERATION-120-default-convention-and-dictum-content]] Default Convention and Dictum Content
- 🟢 [[ITERATION-138|ITERATION-138-derive-author-from-github-issue-creator]] derive author from GitHub issue creator
- 🟢 [[ITERATION-143|ITERATION-143-issue-body-format-and-parsing]] Issue body format and parsing

**Implements**

- ⚪ `docs/rfcs/RFC-034-convention-and-dictum-document-types.md` 

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_120["ITERATION-120 Default Convention and Dictum Content"]
  ITERATION_138["ITERATION-138 derive author from GitHub issue creator"]
  ITERATION_143["ITERATION-143 Issue body format and parsing"]
  STORY_101["STORY-101 Default Convention and Dictum Content"]
  docs_rfcs_RFC_034_convention_and_dictum_document_types_md["docs/rfcs/RFC-034-convention-and-dictum-document-types.md "]
  STORY_101 -->|implements| docs_rfcs_RFC_034_convention_and_dictum_document_types_md
  ITERATION_120 -->|implements| STORY_101
  ITERATION_138 -->|implements| STORY_101
  ITERATION_143 -->|implements| STORY_101
  style STORY_101 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-101-default-convention-and-dictum-content.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-101-default-convention-and-dictum-content.md) · mirror, do not edit here</sub>
