# STORY-221 — Documents are created in a valid lifecycle state

🟢 `complete` · [[story|Stories]] · 2026-07-17 · agent · edited 2026-07-18

> **Related to** [[BUG-002|BUG-002-create-seeds-status-draft-for-types-whose-lifecycle-lacks-it]] create seeds status draft for types whose lifecycle lacks it ⚪

## Value

As a lazyspec user with custom lifecycles, `create` seeds the type's first lifecycle state — docs are never born outside their lifecycle ([[BUG-002|BUG-002-create-seeds-status-draft-for-types-whose-lifecycle-lacks-it]]).

## Acceptance Criteria

- AC1: `create` seeds `lifecycle.states[0]` for the type (still `draft` for default lifecycles — no behaviour change there).
- AC2: `fix` flags a status not in the type's lifecycle and offers `states[0]` as a field fix.
- AC3: regression test on the shipped `bug` type: created doc starts at `reported` and `update --status triaged` works.
- AC4: applies across stores (create path is store-agnostic).

## Out of scope

Migrating existing out-of-lifecycle docs automatically.

---

## Relations

**Implemented by** — 2/2 complete

- 🟢 [[ITERATION-312|ITERATION-312-create-seeds-first-lifecycle-state-and-fix-repairs-invalid-status]] Create seeds first lifecycle state and fix repairs invalid status
- 🟢 [[ITERATION-317|ITERATION-317-github-backed-docs-seed-first-lifecycle-state-at-birth]] GitHub-backed docs seed first lifecycle state at birth

**Related to**

- ⚪ [[BUG-002|BUG-002-create-seeds-status-draft-for-types-whose-lifecycle-lacks-it]] create seeds status draft for types whose lifecycle lacks it

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_002["BUG-002 create seeds status draft for types whose lifecycle lacks it"]
  ITERATION_312["ITERATION-312 Create seeds first lifecycle state and fix repairs invalid status"]
  ITERATION_317["ITERATION-317 GitHub-backed docs seed first lifecycle state at birth"]
  STORY_221["STORY-221 Documents are created in a valid lifecycle state"]
  STORY_221 -->|related-to| BUG_002
  ITERATION_312 -->|implements| STORY_221
  ITERATION_317 -->|implements| STORY_221
  style STORY_221 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-221-documents-are-created-in-a-valid-lifecycle-state.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-221-documents-are-created-in-a-valid-lifecycle-state.md) · mirror, do not edit here</sub>
