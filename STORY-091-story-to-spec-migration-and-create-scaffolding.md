# STORY-091 — Spec Create Scaffolding and Story Linking

🟢 `accepted` · [[story|Stories]] · 2026-03-24 · jkaloger · edited 2026-05-09

> **Implements** [[RFC-034|RFC-034-spec-certification-and-drift-detection]] Spec Certification and Drift Detection 🟡

## Context

[[RFC-034|RFC-034-spec-certification-and-drift-detection]] introduces the `spec` document type as a persistent, certifiable contract. The `lazyspec create` command needs to scaffold spec documents. Stories remain standalone documents and link to specs via `implements` relationships -- existing stories that describe a spec's acceptance criteria should be linked to the spec. This story covers the creation scaffolding and the story-linking workflow.

## Acceptance Criteria

### AC: create-spec-scaffolds-document

Given `lazyspec create spec` is invoked with a title
When the spec is created
Then it produces a spec document at `docs/specs/SPEC-NNN-slug.md` with `type: spec` frontmatter

### AC: create-spec-accepts-type

Given `lazyspec create` is invoked
When `spec` is passed as the document type
Then `spec` is accepted as a valid type alongside rfc, story, iteration, adr, and audit

### AC: link-story-to-spec

Given an existing Story document with acceptance criteria
When the user links it to a spec via `lazyspec link <story> implements <spec>`
Then the story's `implements` relationship targets the spec, and the spec's certification and drift detection can collect AC from the linked story

### AC: validate-warns-no-linked-stories

Given a spec document with no stories linked via `implements`
When `lazyspec validate` runs
Then a warning is emitted indicating the spec has no linked stories providing acceptance criteria

## Scope

### In Scope

- `lazyspec create spec` producing a flat file spec document
- `spec` as a valid document type for `lazyspec create`
- Story-to-spec linking via existing `implements` relationship
- `lazyspec validate` warning for specs with no linked stories

### Out of Scope

- ARCH-to-SPEC migration ([[STORY-088|STORY-088-spec-document-type-and-migration]])
- Blob pinning and `@{blob:hash}` syntax ([[STORY-085|STORY-085-blob-pinning-with-semantic-hashing]])
- Drift detection signals ([[STORY-087|STORY-087-drift-detection-and-signals]])
- Certification workflow ([[STORY-086|STORY-086-certification-workflow]])
- `affects` relationship type and coverage advisories ([[STORY-089|STORY-089-relationship-model-and-coverage-advisories]])
- Agent skill updates ([[STORY-090|STORY-090-skill-and-workflow-updates]])
- Spec type recognition in the engine ([[STORY-088|STORY-088-spec-document-type-and-migration]])

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-110|ITERATION-110-create-spec-directory-scaffolding]] Create spec directory scaffolding

**Implements**

- 🟡 [[RFC-034|RFC-034-spec-certification-and-drift-detection]] Spec Certification and Drift Detection

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_110["ITERATION-110 Create spec directory scaffolding"]
  RFC_034["RFC-034 Spec Certification and Drift Detection"]
  STORY_091["STORY-091 Spec Create Scaffolding and Story Linking"]
  STORY_091 -->|implements| RFC_034
  ITERATION_110 -->|implements| STORY_091
  style STORY_091 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-091-story-to-spec-migration-and-create-scaffolding.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/stories/STORY-091-story-to-spec-migration-and-create-scaffolding.md) · mirror, do not edit here</sub>
