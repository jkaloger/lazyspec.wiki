# ITERATION-273 — ClickUp write-through: optimistic-lock on TaskMap.updated_at

🟢 `complete` · [[iteration|Iterations]] · 2026-07-05 · unknown · edited 2026-07-10

> **Implements** [[STORY-199|STORY-199-write-through-create-update-and-advance-to-clickup]] Write through create, update and advance to ClickUp 🟢
>
> **Blocks** [[ITERATION-279|ITERATION-279-clickup-write-through-delete-archives-task]] ClickUp write-through: delete archives task 🟢

## Objective
Reject a write when local doc is stale vs ClickUp — optimistic-lock on TaskMap.updated_at across update/advance.

## Satisfies
[[STORY-199|STORY-199-write-through-create-update-and-advance-to-clickup]] AC4.

## Context
- Story+AC: [[STORY-199|STORY-199-write-through-create-update-and-advance-to-clickup]]. Design: [[RFC-056|RFC-056-clickup-store]] §Caching/id-mapping (TaskMap.updated_at for optimistic-lock).
- Builds on [[ITERATION-271|ITERATION-271-clickup-write-through-update-native-field-round-trip]] + [[ITERATION-272|ITERATION-272-clickup-write-through-advance-status-push]] (edit/status write paths exist).
- Touch: pre-write guard in ClickupTasksStore edit/status paths; TaskMap.updated_at compare.
- `TaskMap.updated_at` maps to ClickUp's `date_updated`, returned as an epoch-ms *string* (`"1774587145901"`) — deser must accept string-or-int; compare as integers, not string equality.

## Tasks
1. Before edit/status write, fetch current ClickUp task `date_updated`; compare (as integer epoch-ms) to stored TaskMap.updated_at.
2. If remote newer than local -> reject write with a stale/conflict error (not a silent overwrite).
3. On accepted write -> refresh TaskMap.updated_at from response `date_updated`.
4. Fake-client test: simulate external change (remote updated_at advanced) -> write rejected; no external change -> write proceeds + updated_at refreshed.

## Out of scope
- create AC1 (new task, no prior updated_at to race).
- Relations (RFC story 6).

## Principles/conventions
- CLAUDE.md. [[RFC-056|RFC-056-clickup-store]] §Caching/id-mapping. Error classify posture from [[ITERATION-270|ITERATION-270-clickup-write-through-create]] (conflict is a classified error, not stderr scrape).

## Verification
Stale doc racing external ClickUp change -> write rejected on updated_at mismatch; fresh doc -> write succeeds.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-272|ITERATION-272-clickup-write-through-advance-status-push]] ClickUp write-through: advance status push

**Blocks**

- 🟢 [[ITERATION-279|ITERATION-279-clickup-write-through-delete-archives-task]] ClickUp write-through: delete archives task

**Implements**

- 🟢 [[STORY-199|STORY-199-write-through-create-update-and-advance-to-clickup]] Write through create, update and advance to ClickUp

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_272["ITERATION-272 ClickUp write-through: advance status push"]
  ITERATION_273["ITERATION-273 ClickUp write-through: optimistic-lock on TaskMap.updated_at"]
  ITERATION_279["ITERATION-279 ClickUp write-through: delete archives task"]
  STORY_199["STORY-199 Write through create, update and advance to ClickUp"]
  ITERATION_273 -->|implements| STORY_199
  ITERATION_273 -->|blocks| ITERATION_279
  ITERATION_272 -->|blocks| ITERATION_273
  style ITERATION_273 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-273-clickup-write-through-optimistic-lock-on-taskmap-updated-at.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/iterations/ITERATION-273-clickup-write-through-optimistic-lock-on-taskmap-updated-at.md) · mirror, do not edit here</sub>
