# ITERATION-290 — clickup-tasks read filter and create stamping

🟢 `complete` · [[iteration|Iterations]] · 2026-07-10 · unknown · edited 2026-07-16

> **Implements** [[STORY-205|STORY-205-emit-json-schema-for-lazyspec-toml-via-config-schema-command]] Emit JSON Schema for .lazyspec.toml via config schema command 🟢

## Objective

Wire the `clickup_task_type` `custom_item_id` into the ClickUp store's read filter and create payload, so a bound List materializes only matching tasks and new tasks are stamped with the type.

## Satisfies

[[STORY-204|STORY-204-assert-clickup-custom-task-type-on-clickup-tasks-types]] AC3, AC4, AC8 (parity: fully wired end to end), and the store-layer part of AC7 (read-filter match+skip + create-stamping tests). Blocked by [[ITERATION-289|ITERATION-289-clickup-task-type-config-plumbing-and-validation]] (needs the `clickup_task_type` config field).

## Context

- Story + ACs: [[STORY-204|STORY-204-assert-clickup-custom-task-type-on-clickup-tasks-types]]
- Design (`custom_item_id` read shape, create payload, custom-field applicability): [[RFC-056|RFC-056-clickup-store]] §"Field mapping"
- Config field landed in [[ITERATION-289|ITERATION-289-clickup-task-type-config-plumbing-and-validation]] (`TypeDef.clickup_task_type: Option<i64>`)
- `custom_item_id` read site: `src/engine/clickup.rs:239`
- Test seam: `ClickupClient` fake impl (per [[RFC-056|RFC-056-clickup-store]] — mirror `GhCli` fake split)
- Conventions: docs/convention (principle 4 fakes at trait seams, principle 3 layering)
- Touch: `src/engine/clickup.rs` (read filter near `:239`, `task_create` payload), `ClickupTasksStore`

## Tasks

1. Test-first: with a fake `ClickupClient`, assert read filter keeps tasks whose `custom_item_id` matches the type's `clickup_task_type` and skips non-matching, and that create sends the asserted `custom_item_id`.
2. Read filter: when `clickup_task_type` is set, drop tasks whose `custom_item_id` differs during `task_list`/sync; when unset, materialize all (no behavior change).
3. Create stamping: when `clickup_task_type` is set, include `custom_item_id` in the `task_create` POST body.
4. Confirm TUI/web/CLI stay consistent (project rule) — no new surface, field is engine-resolved; note any view touch needed.

## Out of scope

- Retagging or migrating existing ClickUp tasks ([[STORY-204|STORY-204-assert-clickup-custom-task-type-on-clickup-tasks-types]] Non-Goal).
- Name→`custom_item_id` resolution (numeric only, per [[ITERATION-289|ITERATION-289-clickup-task-type-config-plumbing-and-validation]] decision).
- Any `github_issue_type` behavior change (Non-Goal).

## Principles/conventions

- docs/convention dicta; principle 4 (fake only at the `ClickupClient` seam, real impl by default).
- Layer separation (principle 3): filter/stamping live in engine; no CLI/TUI logic duplication.

## Verification

Read: a bound List with mixed `custom_item_id` values materializes only the matching subset. Create: a new task POST carries the asserted `custom_item_id`; with the field unset, read/create behavior is unchanged.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-289|ITERATION-289-clickup-task-type-config-plumbing-and-validation]] clickup_task_type config plumbing and validation

**Implements**

- 🟢 [[STORY-205|STORY-205-emit-json-schema-for-lazyspec-toml-via-config-schema-command]] Emit JSON Schema for .lazyspec.toml via config schema command

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_289["ITERATION-289 clickup_task_type config plumbing and validation"]
  ITERATION_290["ITERATION-290 clickup-tasks read filter and create stamping"]
  STORY_205["STORY-205 Emit JSON Schema for .lazyspec.toml via config schema command"]
  ITERATION_290 -->|implements| STORY_205
  ITERATION_289 -->|blocks| ITERATION_290
  style ITERATION_290 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-290-clickup-tasks-read-filter-and-create-stamping.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/iterations/ITERATION-290-clickup-tasks-read-filter-and-create-stamping.md) · mirror, do not edit here</sub>
