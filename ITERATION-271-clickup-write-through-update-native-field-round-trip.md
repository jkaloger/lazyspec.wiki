# ITERATION-271 — ClickUp write-through: update + native field round-trip

🟢 `complete` · [[iteration|Iterations]] · 2026-07-05 · unknown · edited 2026-07-10

> **Implements** [[STORY-199|STORY-199-write-through-create-update-and-advance-to-clickup]] Write through create, update and advance to ClickUp 🟢
>
> **Blocks** [[ITERATION-272|ITERATION-272-clickup-write-through-advance-status-push]] ClickUp write-through: advance status push 🟢

## Objective
`update` (body or attrs) on ClickUp-bound doc -> edit ClickUp task via API; priority/estimate/due round-trip to ClickUp native fields.

## Satisfies
[[STORY-199|STORY-199-write-through-create-update-and-advance-to-clickup]] AC2. NFR error classify for edit path.

## Context
- Story+AC: [[STORY-199|STORY-199-write-through-create-update-and-advance-to-clickup]]. Design: [[RFC-056|RFC-056-clickup-store]] §Design (Field mapping: priority enum, time_estimate ms, due_date epoch ms).
- Builds on [[ITERATION-270|ITERATION-270-clickup-write-through-create]] (write-dir field-map helper, error classify). Read-dir native->attrs helper exists ([[STORY-198|STORY-198-fetch-clickup-tasks-as-read-only-lazyspec-docs]]).
- Touch: ClickupTasksStore::update; reuse write-dir helper; refresh TaskMap after edit.

## Tasks
1. Impl ClickupTasksStore::update -> call ClickupClient::task_edit with changed body + mapped attrs.
2. Route priority/estimate/due through write-dir helper to native fields; non-native attrs -> custom field fallback stub only if trivial, else defer.
3. On ok: rewrite cache file + refresh TaskMap.updated_at from response.
4. Fake-client round-trip test: set priority/estimate/due -> task_edit native payload -> read back materializes same values.

## Out of scope
- advance/status push AC3, optimistic-lock AC4.
- Full custom-field attr mapping + relations (RFC story 6).

## Principles/conventions
- CLAUDE.md. [[RFC-056|RFC-056-clickup-store]] §Field mapping (no HTML-comment hack for these 3 — native fields). testing skill.

## Verification
Edit priority+estimate+due -> single task_edit with native payload; subsequent read yields identical attr values (round-trip).

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-270|ITERATION-270-clickup-write-through-create]] ClickUp write-through: create

**Blocks**

- 🟢 [[ITERATION-272|ITERATION-272-clickup-write-through-advance-status-push]] ClickUp write-through: advance status push

**Implements**

- 🟢 [[STORY-199|STORY-199-write-through-create-update-and-advance-to-clickup]] Write through create, update and advance to ClickUp

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_270["ITERATION-270 ClickUp write-through: create"]
  ITERATION_271["ITERATION-271 ClickUp write-through: update + native field round-trip"]
  ITERATION_272["ITERATION-272 ClickUp write-through: advance status push"]
  STORY_199["STORY-199 Write through create, update and advance to ClickUp"]
  ITERATION_271 -->|implements| STORY_199
  ITERATION_271 -->|blocks| ITERATION_272
  ITERATION_270 -->|blocks| ITERATION_271
  style ITERATION_271 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-271-clickup-write-through-update-native-field-round-trip.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/iterations/ITERATION-271-clickup-write-through-update-native-field-round-trip.md) · mirror, do not edit here</sub>
