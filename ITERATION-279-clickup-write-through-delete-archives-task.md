# ITERATION-279 — ClickUp write-through: delete archives task

🟢 `complete` · [[iteration|Iterations]] · 2026-07-08 · unknown · edited 2026-07-10

> **Implements** [[STORY-199|STORY-199-write-through-create-update-and-advance-to-clickup]] Write through create, update and advance to ClickUp 🟢

## Objective
`delete` on ClickUp-bound doc -> archive ClickUp task (`archived: true`), never hard-delete; doc leaves cache on next sync.

## Satisfies
[[STORY-199|STORY-199-write-through-create-update-and-advance-to-clickup]] AC5.

## Context
- Story+AC: [[STORY-199|STORY-199-write-through-create-update-and-advance-to-clickup]]. Design: [[RFC-056|RFC-056-clickup-store]] §Design (ClickupTasksStore delete semantics, Transport endpoint table: task_archive -> PUT /task/{id} {"archived":true}; DELETE /task/{id} stays unused).
- Assume done: ClickupClient trait incl. task_archive ([[ITERATION-268|ITERATION-268-clickup-api-client-reqwest-transport-token-validation]]), read path + TaskMap + cache sync ([[ITERATION-276|ITERATION-276-clickuptasksstore-read-path-materialize-tasks-to-cache]]), write-through create/update ([[ITERATION-270|ITERATION-270-clickup-write-through-create]]/271).
- Touch: ClickupTasksStore::delete; ClickupClient::task_archive real+fake impls if stubbed.

## Tasks
1. Impl ClickupTasksStore::delete -> ClickupClient::task_archive (PUT /task/{id} archived:true). No DELETE endpoint call anywhere.
2. Do NOT eagerly delete cache file/TaskMap entry — archived tasks drop from task_list fetch, so next sync removes doc from cache ([[RFC-056|RFC-056-clickup-store]] §ClickupTasksStore). Verify sync path handles disappearance.
3. Classify errors by reqwest::Error variant + HTTP status, same helper as create/update.
4. Fake-client test: delete -> exactly one task_archive call with archived:true; no hard-delete method exists/called; subsequent sync without task removes cache file + TaskMap entry.

## Out of scope
- AC1-AC4 (covered by [[ITERATION-270|ITERATION-270-clickup-write-through-create]]..273). Relations custom field ([[STORY-200|STORY-200-link-clickup-tasks-to-lazyspec-docs-via-relations]]).
- Any `DELETE /task/{id}` support.

## Principles/conventions
- CLAUDE.md (cargo run dev, --json). [[RFC-056|RFC-056-clickup-store]] §Transport error-classify posture. testing skill (fake client, TDD).

## Verification
Delete ClickUp-bound doc -> one PUT /task/{id} with archived:true, zero DELETE calls; next sync drops doc from cache.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-273|ITERATION-273-clickup-write-through-optimistic-lock-on-taskmap-updated-at]] ClickUp write-through: optimistic-lock on TaskMap.updated_at

**Implements**

- 🟢 [[STORY-199|STORY-199-write-through-create-update-and-advance-to-clickup]] Write through create, update and advance to ClickUp

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_273["ITERATION-273 ClickUp write-through: optimistic-lock on TaskMap.updated_at"]
  ITERATION_279["ITERATION-279 ClickUp write-through: delete archives task"]
  STORY_199["STORY-199 Write through create, update and advance to ClickUp"]
  ITERATION_279 -->|implements| STORY_199
  ITERATION_273 -->|blocks| ITERATION_279
  style ITERATION_279 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-279-clickup-write-through-delete-archives-task.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/iterations/ITERATION-279-clickup-write-through-delete-archives-task.md) · mirror, do not edit here</sub>
