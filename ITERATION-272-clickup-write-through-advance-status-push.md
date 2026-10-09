# ITERATION-272 — ClickUp write-through: advance status push

🟢 `complete` · [[iteration|Iterations]] · 2026-07-05 · unknown · edited 2026-07-10

> **Implements** [[STORY-199|STORY-199-write-through-create-update-and-advance-to-clickup]] Write through create, update and advance to ClickUp 🟢
>
> **Blocks** [[ITERATION-273|ITERATION-273-clickup-write-through-optimistic-lock-on-taskmap-updated-at]] ClickUp write-through: optimistic-lock on TaskMap.updated_at 🟢

## Objective
`advance` -> push raw ClickUp status string to the task; no local transition gating (ClickUp enforces its own rules).

## Satisfies
[[STORY-199|STORY-199-write-through-create-update-and-advance-to-clickup]] AC3.

## Context
- Story+AC: [[STORY-199|STORY-199-write-through-create-update-and-advance-to-clickup]]. Design: [[RFC-056|RFC-056-clickup-store]] §Status handling (raw status string verbatim, lifecycle derived from bound List, no local edges/gating).
- Builds on [[ITERATION-271|ITERATION-271-clickup-write-through-update-native-field-round-trip]] (task_edit path + TaskMap refresh). Type lifecycle states already populated from List status set ([[STORY-198|STORY-198-fetch-clickup-tasks-as-read-only-lazyspec-docs]] read path).
- Touch: ClickupTasksStore::update status field OR advance wiring; ensure no lazyspec-side edge check duplicates ClickUp.

## Tasks
1. On advance, send target status as raw ClickUp status string via task_edit(status).
2. Do NOT run local lifecycle edge/gate validation for ClickUp-backed types — defer entirely to ClickUp (same posture as ticket empty edges).
3. On ok: rewrite cache status + refresh TaskMap.updated_at.
4. Fake-client test: advance to a valid List status -> task_edit(status=raw) called; no local gating rejection.

## Out of scope
- create AC1, update body/attrs AC2, optimistic-lock AC4.

## Principles/conventions
- CLAUDE.md. [[RFC-056|RFC-056-clickup-store]] §Status handling. Error classify posture from [[ITERATION-270|ITERATION-270-clickup-write-through-create]].

## Verification
Advance ClickUp doc -> raw status string pushed verbatim; lazyspec applies no transition gate of its own.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-271|ITERATION-271-clickup-write-through-update-native-field-round-trip]] ClickUp write-through: update + native field round-trip

**Blocks**

- 🟢 [[ITERATION-273|ITERATION-273-clickup-write-through-optimistic-lock-on-taskmap-updated-at]] ClickUp write-through: optimistic-lock on TaskMap.updated_at

**Implements**

- 🟢 [[STORY-199|STORY-199-write-through-create-update-and-advance-to-clickup]] Write through create, update and advance to ClickUp

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_271["ITERATION-271 ClickUp write-through: update + native field round-trip"]
  ITERATION_272["ITERATION-272 ClickUp write-through: advance status push"]
  ITERATION_273["ITERATION-273 ClickUp write-through: optimistic-lock on TaskMap.updated_at"]
  STORY_199["STORY-199 Write through create, update and advance to ClickUp"]
  ITERATION_272 -->|implements| STORY_199
  ITERATION_272 -->|blocks| ITERATION_273
  ITERATION_271 -->|blocks| ITERATION_272
  style ITERATION_272 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-272-clickup-write-through-advance-status-push.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/iterations/ITERATION-272-clickup-write-through-advance-status-push.md) · mirror, do not edit here</sub>
