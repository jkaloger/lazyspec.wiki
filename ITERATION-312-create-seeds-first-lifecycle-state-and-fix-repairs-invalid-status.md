# ITERATION-312 — Create seeds first lifecycle state and fix repairs invalid status

🟢 `complete` · [[iteration|Iterations]] · 2026-07-17 · agent · edited 2026-07-17

> **Implements** [[STORY-221|STORY-221-documents-are-created-in-a-valid-lifecycle-state]] Documents are created in a valid lifecycle state 🟢

## Objective

`create` seeds first lifecycle state; `fix` repairs out-of-lifecycle status.

## Satisfies

[[STORY-221|STORY-221-documents-are-created-in-a-valid-lifecycle-state]] AC1–AC4. (fixes [[BUG-002|BUG-002-create-seeds-status-draft-for-types-whose-lifecycle-lacks-it]])

## Context

- Observed live: [[BUG-001|BUG-001-opening-editor-from-the-tui-stalls-30s-on-linux]]/[[BUG-002|BUG-002-create-seeds-status-draft-for-types-whose-lifecycle-lacks-it]] born `status: draft`; bug lifecycle starts `reported`; `update --status` dead-ends ("no edge from draft, allowed targets: (none)"); `fix --dry-run` offers nothing
- Seed site: create path (find `draft` literal in create/template code); lifecycle: `TypeDef.lifecycle.states`
- Fix engine: `src/cli/fix/` + engine ops (field fixes)

## Tasks

1. Create: seed `lifecycle.states[0]` (default lifecycle still `draft` — no behaviour change).
2. `fix`: status not in type's lifecycle → field fix offering `states[0]`; `--dry-run` shows it.
3. Tests: bug-type create starts `reported`, `update --status triaged` ok; fix repairs planted bad status; default-lifecycle types unchanged. `cargo test`.

## Out of scope

Auto-migrating existing docs (fix is opt-in per doc).

## Verification

`cargo test`. Manual: `create bug x --json` → `"status": "reported"`.

---

## Relations

**Implements**

- 🟢 [[STORY-221|STORY-221-documents-are-created-in-a-valid-lifecycle-state]] Documents are created in a valid lifecycle state

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_312["ITERATION-312 Create seeds first lifecycle state and fix repairs invalid status"]
  STORY_221["STORY-221 Documents are created in a valid lifecycle state"]
  ITERATION_312 -->|implements| STORY_221
  style ITERATION_312 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-312-create-seeds-first-lifecycle-state-and-fix-repairs-invalid-status.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/iterations/ITERATION-312-create-seeds-first-lifecycle-state-and-fix-repairs-invalid-status.md) · mirror, do not edit here</sub>
