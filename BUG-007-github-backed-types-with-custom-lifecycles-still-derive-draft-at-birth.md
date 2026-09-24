# BUG-007 — GitHub-backed types with custom lifecycles still derive draft at birth

⚪ `triaged` · [[bug|BUGs]] · 2026-07-18 · unknown · edited 2026-07-18

> **Related to** [[BUG-002|BUG-002-create-seeds-status-draft-for-types-whose-lifecycle-lacks-it]] create seeds status draft for types whose lifecycle lacks it ⚪

## Summary

[[BUG-002|BUG-002-create-seeds-status-draft-for-types-whose-lifecycle-lacks-it]]/[[ITERATION-312|ITERATION-312-create-seeds-first-lifecycle-state-and-fix-repairs-invalid-status]] fixed `create` to seed the type's first lifecycle state for filesystem and git-ref stores. GitHub-backed types with custom lifecycles still derive `draft` at birth — the status model for github-backed docs predates per-type lifecycles.

## Reproduction

1. github-issues-backed type with lifecycle starting at e.g. `reported`.
2. Create a doc of that type.
3. Doc surfaces as `draft` — a state outside its lifecycle.

## Expected

GitHub-backed docs are born at their type's first lifecycle state, same as filesystem/git-ref after [[ITERATION-312|ITERATION-312-create-seeds-first-lifecycle-state-and-fix-repairs-invalid-status]].

## Actual

Status derivation for github-backed docs hardcodes `draft` (e.g. src/engine/github_url.rs:183) instead of consulting the type's lifecycle.

## Fix direction

Route github-backed status derivation through the same first-lifecycle-state seeding as other stores. Overlaps [[BUG-008|BUG-008-github-milestones-and-issues-should-inherit-remote-counterpart-s-status-lifecycle]] (inheriting remote lifecycle) — resolve the status model once for both.

---

## Relations

**Related to**

- ⚪ [[BUG-002|BUG-002-create-seeds-status-draft-for-types-whose-lifecycle-lacks-it]] create seeds status draft for types whose lifecycle lacks it
- ⚪ [[BUG-008|BUG-008-github-milestones-and-issues-should-inherit-remote-counterpart-s-status-lifecycle]] GitHub milestones and issues should inherit remote counterpart's status lifecycle
- 🟢 [[ITERATION-317|ITERATION-317-github-backed-docs-seed-first-lifecycle-state-at-birth]] GitHub-backed docs seed first lifecycle state at birth

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_002["BUG-002 create seeds status draft for types whose lifecycle lacks it"]
  BUG_007["BUG-007 GitHub-backed types with custom lifecycles still derive draft at birth"]
  BUG_008["BUG-008 GitHub milestones and issues should inherit remote counterpart's status lifecycle"]
  ITERATION_317["ITERATION-317 GitHub-backed docs seed first lifecycle state at birth"]
  BUG_007 -->|related-to| BUG_002
  BUG_008 -->|related-to| BUG_007
  ITERATION_317 -->|related-to| BUG_007
  style BUG_007 stroke-width:3px
```

</details>

<sub>Source: [docs/bugs/BUG-007-github-backed-types-with-custom-lifecycles-still-derive-draft-at-birth.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/bugs/BUG-007-github-backed-types-with-custom-lifecycles-still-derive-draft-at-birth.md) · mirror, do not edit here</sub>
