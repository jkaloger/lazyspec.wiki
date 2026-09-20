# ITERATION-275 — Decode ClickUp custom-field relations on read

🟢 `complete` · [[iteration|Iterations]] · 2026-07-05 · unknown · edited 2026-07-10

> **Implements** [[STORY-200|STORY-200-link-clickup-tasks-to-lazyspec-docs-via-relations]] Link ClickUp tasks to lazyspec docs via relations 🟢
>
> **Blocks** [[ITERATION-278|ITERATION-278-persist-clickup-relations-via-link-custom-field-write]] Persist ClickUp relations via link custom-field write 🟢

## Objective
ClickUp task relation data held in a configured custom field decodes into DocMeta relations so `context --json` resolves them like fs docs; add `clickup_custom_field_map` resolver (name/id) covering relation types + non-native attrs.

## Context
- Story+AC: [[STORY-200|STORY-200-link-clickup-tasks-to-lazyspec-docs-via-relations]] (AC2, AC3)
- Design: [[RFC-056|RFC-056-clickup-store]] §Relations, §Field mapping, §Config (clickup_custom_field_map)
- Base read path: [[STORY-198|STORY-198-fetch-clickup-tasks-as-read-only-lazyspec-docs]] (ClickupTasksStore read, TaskMap, cache materialize, native priority/estimate/due) already lands — do not touch
- Touch: config.rs (TypeDef.clickup_custom_field_map + config_write round-trip), ClickupTasksStore materialize path (decode custom-field payload -> DocMeta.related + non-native attrs)

## Satisfies
[[STORY-200|STORY-200-link-clickup-tasks-to-lazyspec-docs-via-relations]] AC2, AC3. AC1 (write via link) deferred -> next iter.

## Tasks
1. add TypeDef.clickup_custom_field_map (relation/attr name -> ClickUp custom field id) + config_write round-trip, per RFC §Config.
2. resolver: name-or-id -> custom field id (fwd for write, reverse for decode); serve both relations + non-native attrs.
3. test-first: fetched task carrying serialized relation payload (issue_body.rs YAML relations-block format, e.g. `- implements: RFC-056`) in the configured text field -> DocMeta.related resolves; non-native attr resolves by name and by id.
4. wire decode into materialize so cache doc carries relations + non-native attrs.

## Out of scope
- write/persist path (`link`) -> next iter (AC1)
- ClickUp native dependency/linked-task API (RFC non-goal)
- native fields priority/estimate/due ([[STORY-198|STORY-198-fetch-clickup-tasks-as-read-only-lazyspec-docs]])
- generalizing github_native path (RFC non-goal)

## Principles
- CLAUDE.md: dogfood cargo run, --json, keep tui/web/cli in sync
- [[RFC-056|RFC-056-clickup-store]] decisions: relations via custom field, not native
- testing skill: test-first

## Verification
context --json on ClickUp doc whose configured relation field holds implements:[[RFC-056|RFC-056-clickup-store]] -> related[] matches fs-doc shape.

## Acceptance
Given ClickUp doc whose configured relation custom field holds implements=[[RFC-056|RFC-056-clickup-store]], When context --json, Then related contains {type:implements,target:[[RFC-056|RFC-056-clickup-store]]}, identical shape to a filesystem doc.
Given clickup_custom_field_map maps a relation name and an attr name to field ids, When resolver runs, Then both resolve by name and by id.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-277|ITERATION-277-populate-type-lifecycle-from-bound-list-status-set]] Populate type lifecycle from bound List status set

**Blocks**

- 🟢 [[ITERATION-278|ITERATION-278-persist-clickup-relations-via-link-custom-field-write]] Persist ClickUp relations via link custom-field write

**Implements**

- 🟢 [[STORY-200|STORY-200-link-clickup-tasks-to-lazyspec-docs-via-relations]] Link ClickUp tasks to lazyspec docs via relations

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_275["ITERATION-275 Decode ClickUp custom-field relations on read"]
  ITERATION_277["ITERATION-277 Populate type lifecycle from bound List status set"]
  ITERATION_278["ITERATION-278 Persist ClickUp relations via link custom-field write"]
  STORY_200["STORY-200 Link ClickUp tasks to lazyspec docs via relations"]
  ITERATION_275 -->|implements| STORY_200
  ITERATION_275 -->|blocks| ITERATION_278
  ITERATION_277 -->|blocks| ITERATION_275
  style ITERATION_275 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-275-decode-clickup-custom-field-relations-on-read.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/iterations/ITERATION-275-decode-clickup-custom-field-relations-on-read.md) · mirror, do not edit here</sub>
