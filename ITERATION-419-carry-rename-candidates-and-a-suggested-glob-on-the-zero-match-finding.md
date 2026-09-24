# ITERATION-419 — Carry rename candidates and a suggested glob on the zero-match finding

🟢 `complete` · [[iteration|Iterations]] · 2026-09-07 · Jack Kaloger · edited 2026-09-08

> **Implements** [[STORY-271|STORY-271-repair-a-pin-after-a-module-rename]] Repair a pin after a module rename 🟢
>
> **Blocks** [[ITERATION-420|ITERATION-420-rewrite-stale-globs-with-fix-governs]] Rewrite stale globs with fix --governs 🟢

## Objective

A `governs-no-match` finding on a document with `reviewed` names where the files went and what glob would catch them.

## Satisfies

[[STORY-271|STORY-271-repair-a-pin-after-a-module-rename]] AC1, AC2, AC3, AC4.

## Context

- Story + ACs: [[STORY-271|STORY-271-repair-a-pin-after-a-module-rename]]
- Source of the pairs, the suggestion rule, and its accepted over-widening on a module split: [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Design "Validation", §Decisions 5, §Risks "Suggested glob is a heuristic"
- The finding lands in [[ITERATION-413|ITERATION-413-emit-governs-no-match-for-a-glob-that-matches-nothing]] with these fields empty; `reviewed` is stamped by [[ITERATION-418|ITERATION-418-stamp-reviewed-with-head-when-pinning]]. Both are prerequisites.
- Touch:
  - `src/engine/git_ref.rs:11` -- add `renames(root, from, to)` over `git diff -M --name-status <from>..<to>`. Same seam, same fake pattern as `head`.
  - `src/engine/validation.rs` -- the `GovernsNoMatch` rule populates `renamed` and `suggested_glob` instead of leaving them empty.
- Filter matters: only pairs whose `from` the stale glob matched. A repo-wide rename list is not the answer (AC1).
- Suggestion is the longest common *directory* prefix of the `to` paths plus `/**`. Two directories collapse to their common ancestor, and every pair is still reported so the author can narrow by hand (AC4).
- No `reviewed` means no git call at all: `renamed` empty, `suggested_glob` null, and not an error (AC3).

## Tasks

1. Add `renames` to `GitRefOps` with a real implementation and a fake returning a fixed pair list.
2. Test-first: a stale glob plus `reviewed` plus a rename under that glob gives `renamed` holding that pair and no others (AC1).
3. Test-first: `suggested_glob` is the `to` directory plus `/**` for one directory, and the common ancestor plus `/**` for two, with both pairs still present (AC2, AC4).
4. Test-first: no `reviewed` gives empty and null, and `renames` is never called (AC3).
5. Implement.

## Out of scope

- `fix --governs` -- [[ITERATION-420|ITERATION-420-rewrite-stale-globs-with-fix-governs]].
- Touching `reviewed`. It stays put so [[RFC-069|RFC-069-document-trust-and-staleness-signals]] still sees the drift.
- Narrowing the suggestion past common-prefix. The heuristic is the accepted design, not a defect.

## Principles/conventions

`cargo run --quiet -- convention`. [[DICTUM-004|DICTUM-004-testing]]: no real git in tests; the fake supplies the pairs.

## Verification

On a scratch branch: pin a document that governs a directory, rename that directory, commit, then `cargo run --quiet -- validate --json | jq '.warnings[] | select(.rule=="governs-no-match")'` shows the pairs and the suggested glob.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-413|ITERATION-413-emit-governs-no-match-for-a-glob-that-matches-nothing]] Emit governs-no-match for a glob that matches nothing

**Blocks**

- 🟢 [[ITERATION-420|ITERATION-420-rewrite-stale-globs-with-fix-governs]] Rewrite stale globs with fix --governs

**Implements**

- 🟢 [[STORY-271|STORY-271-repair-a-pin-after-a-module-rename]] Repair a pin after a module rename

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_413["ITERATION-413 Emit governs-no-match for a glob that matches nothing"]
  ITERATION_419["ITERATION-419 Carry rename candidates and a suggested glob on the zero-match finding"]
  ITERATION_420["ITERATION-420 Rewrite stale globs with fix --governs"]
  STORY_271["STORY-271 Repair a pin after a module rename"]
  ITERATION_419 -->|implements| STORY_271
  ITERATION_419 -->|blocks| ITERATION_420
  ITERATION_413 -->|blocks| ITERATION_419
  style ITERATION_419 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-419-carry-rename-candidates-and-a-suggested-glob-on-the-zero-match-finding.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/iterations/ITERATION-419-carry-rename-candidates-and-a-suggested-glob-on-the-zero-match-finding.md) · mirror, do not edit here</sub>
