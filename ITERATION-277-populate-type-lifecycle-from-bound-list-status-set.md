# ITERATION-277 — Populate type lifecycle from bound List status set

🟢 `complete` · [[iteration|Iterations]] · 2026-07-05 · unknown · edited 2026-07-10

> **Implements** [[STORY-198|STORY-198-fetch-clickup-tasks-as-read-only-lazyspec-docs]] Fetch ClickUp tasks as read-only lazyspec docs 🟢
>
> **Blocks** [[ITERATION-270|ITERATION-270-clickup-write-through-create]] ClickUp write-through: create 🟢
>
> **Blocks** [[ITERATION-275|ITERATION-275-decode-clickup-custom-field-relations-on-read]] Decode ClickUp custom-field relations on read 🟢

Objective: at sync, populate the type effective lifecycle states from the bound List ClickUp status set, with no local edges or gating.

Refs: [[RFC-056|RFC-056-clickup-store]] Design section Status handling; ticket type empty-lifecycle posture (empty states and edges).

Satisfies: [[STORY-198|STORY-198-fetch-clickup-tasks-as-read-only-lazyspec-docs]] AC3.

Tasks:
1. Fetch the bound List status definitions via ClickupClient.
2. Populate the type effective lifecycle states from that status set at sync time.
3. No local edges or gating; mirror the ticket empty-lifecycle posture (ClickUp enforces its own transition rules).

Out of scope: no local transition edges or gating; no status mapping table; write path and relations excluded.

Principles: match the ticket empty-lifecycle posture; lifecycle derived at sync, never hardcoded.

AC:
- Given a bound List, then the type effective lifecycle states equal the List status set captured at sync time.
- Given that lifecycle, then no local edges or gating exist (same posture as ticket empty lifecycle).

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-276|ITERATION-276-clickuptasksstore-read-path-materialize-tasks-to-cache]] ClickupTasksStore read path: materialize tasks to cache

**Blocks**

- 🟢 [[ITERATION-270|ITERATION-270-clickup-write-through-create]] ClickUp write-through: create
- 🟢 [[ITERATION-275|ITERATION-275-decode-clickup-custom-field-relations-on-read]] Decode ClickUp custom-field relations on read

**Implements**

- 🟢 [[STORY-198|STORY-198-fetch-clickup-tasks-as-read-only-lazyspec-docs]] Fetch ClickUp tasks as read-only lazyspec docs

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_270["ITERATION-270 ClickUp write-through: create"]
  ITERATION_275["ITERATION-275 Decode ClickUp custom-field relations on read"]
  ITERATION_276["ITERATION-276 ClickupTasksStore read path: materialize tasks to cache"]
  ITERATION_277["ITERATION-277 Populate type lifecycle from bound List status set"]
  STORY_198["STORY-198 Fetch ClickUp tasks as read-only lazyspec docs"]
  ITERATION_277 -->|implements| STORY_198
  ITERATION_277 -->|blocks| ITERATION_270
  ITERATION_277 -->|blocks| ITERATION_275
  ITERATION_276 -->|blocks| ITERATION_277
  style ITERATION_277 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-277-populate-type-lifecycle-from-bound-list-status-set.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/iterations/ITERATION-277-populate-type-lifecycle-from-bound-list-status-set.md) · mirror, do not edit here</sub>
