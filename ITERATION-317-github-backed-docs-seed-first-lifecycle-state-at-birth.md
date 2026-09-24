# ITERATION-317 — GitHub-backed docs seed first lifecycle state at birth

🟢 `complete` · [[iteration|Iterations]] · 2026-07-18 · unknown · edited 2026-07-18

> **Implements** [[STORY-221|STORY-221-documents-are-created-in-a-valid-lifecycle-state]] Documents are created in a valid lifecycle state 🟢
>
> **Related to** [[BUG-007|BUG-007-github-backed-types-with-custom-lifecycles-still-derive-draft-at-birth]] GitHub-backed types with custom lifecycles still derive draft at birth ⚪
>
> **Blocks** [[ITERATION-318|ITERATION-318-sync-inherits-remote-issue-milestone-open-closed-into-lifecycle]] Sync inherits remote issue/milestone open-closed into lifecycle 🟢

## Objective

GitHub-backed status derivation seeds type first lifecycle state (`lifecycle.states[0]`), same as filesystem/git-ref after [[ITERATION-312|ITERATION-312-create-seeds-first-lifecycle-state-and-fix-repairs-invalid-status]] — not hardcoded `draft`. Fixes [[BUG-007|BUG-007-github-backed-types-with-custom-lifecycles-still-derive-draft-at-birth]].

## Satisfies

[[BUG-007|BUG-007-github-backed-types-with-custom-lifecycles-still-derive-draft-at-birth]] (defect under [[STORY-221|STORY-221-documents-are-created-in-a-valid-lifecycle-state]] AC1/AC4 — create seeds valid lifecycle state across stores).

## Context

- Layer: engine only (src/engine).
- Bug: github-backed status derivation hardcodes `Status::new("draft")` (src/engine/github_url.rs:183), predates per-type lifecycles → github doc born outside its lifecycle (e.g. type starting `reported` surfaces `draft`).
- Prior art to mirror: [[ITERATION-312|ITERATION-312-create-seeds-first-lifecycle-state-and-fix-repairs-invalid-status]] ([[STORY-221|STORY-221-documents-are-created-in-a-valid-lifecycle-state]] AC1) seeded `TypeDef.lifecycle.states[0]` for fs/git-ref create. Route github path through same seeding. Default lifecycle still `draft` (states[0]) → no regression there.
- Overlaps [[BUG-008|BUG-008-github-milestones-and-issues-should-inherit-remote-counterpart-s-status-lifecycle]] (remote-state inheritance) — this iteration only fixes birth-state seeding; [[BUG-008|BUG-008-github-milestones-and-issues-should-inherit-remote-counterpart-s-status-lifecycle]] read/write-through builds on top (blocks it).

## Tasks

1. Test-first: engine test — github-backed type w/ lifecycle starting `reported` → derived status == `reported`, NOT `draft`. Default-lifecycle github type → still `draft` (states[0]).
2. Replace hardcoded `Status::new("draft")` at github_url.rs:183 with `TypeDef.lifecycle.states[0]` seeding (reuse [[ITERATION-312|ITERATION-312-create-seeds-first-lifecycle-state-and-fix-repairs-invalid-status]] helper/path; do not duplicate lifecycle lookup).
3. Confirm no other github-backed `draft` literal remains in status derivation.

## Out of scope

- Remote open/closed → lifecycle mapping and write-through close ([[BUG-008|BUG-008-github-milestones-and-issues-should-inherit-remote-counterpart-s-status-lifecycle]] / [[STORY-223|STORY-223-github-backed-docs-inherit-remote-status]] — separate iterations, blocked by this).
- fs/git-ref create (already done, [[ITERATION-312|ITERATION-312-create-seeds-first-lifecycle-state-and-fix-repairs-invalid-status]]).

## Principles/conventions

- CLAUDE.md: engine, no I/O assumptions. Single status-model source — reuse [[ITERATION-312|ITERATION-312-create-seeds-first-lifecycle-state-and-fix-repairs-invalid-status]] seeding, resolve once for both bugs.

## Verification

`create <github-type> x --json` → `"status": "<states[0]>"` (e.g. `reported`). Default-lifecycle type still `draft`. `cargo test`.

---

## Relations

**Blocks**

- 🟢 [[ITERATION-318|ITERATION-318-sync-inherits-remote-issue-milestone-open-closed-into-lifecycle]] Sync inherits remote issue/milestone open-closed into lifecycle

**Implements**

- 🟢 [[STORY-221|STORY-221-documents-are-created-in-a-valid-lifecycle-state]] Documents are created in a valid lifecycle state

**Related to**

- ⚪ [[BUG-007|BUG-007-github-backed-types-with-custom-lifecycles-still-derive-draft-at-birth]] GitHub-backed types with custom lifecycles still derive draft at birth

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_007["BUG-007 GitHub-backed types with custom lifecycles still derive draft at birth"]
  ITERATION_317["ITERATION-317 GitHub-backed docs seed first lifecycle state at birth"]
  ITERATION_318["ITERATION-318 Sync inherits remote issue/milestone open-closed into lifecycle"]
  STORY_221["STORY-221 Documents are created in a valid lifecycle state"]
  ITERATION_317 -->|implements| STORY_221
  ITERATION_317 -->|related-to| BUG_007
  ITERATION_317 -->|blocks| ITERATION_318
  style ITERATION_317 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-317-github-backed-docs-seed-first-lifecycle-state-at-birth.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/iterations/ITERATION-317-github-backed-docs-seed-first-lifecycle-state-at-birth.md) · mirror, do not edit here</sub>
