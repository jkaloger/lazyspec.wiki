# STORY-024 — Upward Consistency Validation

⚫ `superseded` · [[story|Stories]] · 2026-03-05 · jkaloger · edited 2026-09-04
[[#validation|Tag-validation]] [[#health|Tag-health]]

> **Implements** [[RFC-008|RFC-008-project-health-awareness]] Project Health Awareness 🟢

## Context

`validate_full()` checks child-to-parent consistency: rejected parent (error), superseded parent (warning), and orphaned acceptance where an accepted iteration has a draft parent story (warning). It doesn't check the reverse direction. When all stories under an RFC are accepted but the RFC itself is still draft, nothing flags it. This is the most common form of status drift and the one that triggered [[RFC-008|RFC-008-project-health-awareness]].

The existing `OrphanedAcceptance` check is also narrowly scoped to iteration->story. The same pattern applies to story->RFC.

## Acceptance Criteria

### AC1: All children accepted warning

**Given** an RFC in `draft` or `review` status where every story that `implements` it is `accepted`
**When** `lazyspec validate --warnings` is run
**Then** a warning is reported listing the parent and its accepted children

### AC2: Story-level all children accepted

**Given** a story in `draft` or `review` status where every iteration that `implements` it is `accepted`
**When** `lazyspec validate --warnings` is run
**Then** a warning is reported listing the story and its accepted iterations

### AC3: Generalised orphaned acceptance

**Given** an accepted story whose parent RFC (via `implements`) is still `draft`
**When** `lazyspec validate --warnings` is run
**Then** a warning is reported (extending the existing check which only covers iteration->story)

### AC4: No false positives on partial completion

**Given** an RFC where some stories are `accepted` and others are `draft`
**When** `lazyspec validate --warnings` is run
**Then** no "all children accepted" warning is emitted for that RFC

### AC5: Reverse index construction

**Given** a project with documents linked via `implements`
**When** validation runs
**Then** the reverse index (parent -> children) is built from the existing relationship data without requiring new frontmatter fields

### AC6: JSON output includes new warnings

**Given** upward consistency warnings exist
**When** `lazyspec validate --json` is run
**Then** the new warnings appear in the `warnings` array with a distinct issue type

## Scope

### In Scope

- Reverse-index traversal of `implements` links
- "All children accepted" warning for RFC and story parents
- Generalising `OrphanedAcceptance` to story->RFC
- JSON representation of new warning types

### Out of Scope

- Auto-promoting parent status
- Warnings for `related-to` links (only `implements`)
- Configurable warning thresholds

---

## Relations

**Implemented by** — 1/2 complete

- 🟢 [[ITERATION-011|ITERATION-011-upward-consistency-validation]] Upward Consistency Validation
- 🟢 [[ITERATION-406|ITERATION-406-remove-acceptance-gating-validation-findings]] Remove acceptance-gating validation findings

**Implements**

- 🟢 [[RFC-008|RFC-008-project-health-awareness]] Project Health Awareness

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_011["ITERATION-011 Upward Consistency Validation"]
  ITERATION_406["ITERATION-406 Remove acceptance-gating validation findings"]
  RFC_008["RFC-008 Project Health Awareness"]
  STORY_024["STORY-024 Upward Consistency Validation"]
  STORY_024 -->|implements| RFC_008
  ITERATION_011 -->|implements| STORY_024
  ITERATION_406 -->|implements| STORY_024
  style STORY_024 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-024-upward-consistency-validation.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/stories/STORY-024-upward-consistency-validation.md) · mirror, do not edit here</sub>
