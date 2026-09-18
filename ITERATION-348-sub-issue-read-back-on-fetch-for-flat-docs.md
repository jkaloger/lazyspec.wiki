# ITERATION-348 — Sub-issue read-back on fetch for flat docs

🟢 `complete` · [[iteration|Iterations]] · 2026-07-24 · unknown · edited 2026-07-27

> **Implements** [[STORY-245|STORY-245-relationship-driven-github-native-sub-issues]] Relationship-driven GitHub-native sub-issues 🟢

## Objective

`fetch` reads native sub-issue edges back as configured relation for flat (non-subdir) parents; subdir nesting unchanged.

## Satisfies

[[STORY-245|STORY-245-relationship-driven-github-native-sub-issues]] AC4 (flat docs → relation injection), AC5 (subdir parents still nest).

## Context

- Story + design: [[STORY-245|STORY-245-relationship-driven-github-native-sub-issues]] §Read path (split consumption by parent type)
- Existing sub-issue fetch: `fetch_sub_issue_nodes_batch` + resolve src/engine/issue_cache.rs:646, nesting consumer issue_cache.rs:417 ([[ITERATION-224|ITERATION-224-materialize-github-sub-issues-as-nested-docs-on-fetch]] behavior)
- Precedent to mirror: dependency read-back ([[ITERATION-346|ITERATION-346-github-native-blocks-read-back-on-fetch]], `relationship_by_github_native("dependency")` src/engine/issue_cache.rs:429)
- Config lookup: `relationship_by_github_native("sub-issue")`, `subdirectory` flag on type defs
- Prior write path: previous iteration (blocks this one)

## Tasks

1. Test-first: fake GraphQL returning sub-issue edges between two flat issue-docs → fetch injects configured relation (child forward, parent inverse), no subdir nesting (AC4).
2. Split consumption in issue_cache: parent type `subdirectory: true` → nest (today); else if a rel declares `github_native = "sub-issue"` → inject relation; else → today's behavior.
3. Regression test: subdir-type parent still materializes nested docs exactly as [[ITERATION-224|ITERATION-224-materialize-github-sub-issues-as-nested-docs-on-fetch]] tests expect (AC5).
4. Removal case: edge gone on remote → relation dropped on re-fetch, no duplicates (mirror dependency read-back drop tests).

## Out of scope

- Write path — previous iteration.
- Nesting-to-relation migration for existing caches — fetch is authoritative, no migration.

## Verification

`show --json` / `status --json` reflect round-tripped relation with correct direction, no output-shape change.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-347|ITERATION-347-sub-issue-native-write-path-via-link-unlink]] Sub-issue native write path via link/unlink

**Implements**

- 🟢 [[STORY-245|STORY-245-relationship-driven-github-native-sub-issues]] Relationship-driven GitHub-native sub-issues

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_347["ITERATION-347 Sub-issue native write path via link/unlink"]
  ITERATION_348["ITERATION-348 Sub-issue read-back on fetch for flat docs"]
  STORY_245["STORY-245 Relationship-driven GitHub-native sub-issues"]
  ITERATION_348 -->|implements| STORY_245
  ITERATION_347 -->|blocks| ITERATION_348
  style ITERATION_348 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-348-sub-issue-read-back-on-fetch-for-flat-docs.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/iterations/ITERATION-348-sub-issue-read-back-on-fetch-for-flat-docs.md) · mirror, do not edit here</sub>
