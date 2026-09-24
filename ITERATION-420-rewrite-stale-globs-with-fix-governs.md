# ITERATION-420 — Rewrite stale globs with fix --governs

🟢 `complete` · [[iteration|Iterations]] · 2026-09-07 · Jack Kaloger · edited 2026-09-08

> **Implements** [[STORY-271|STORY-271-repair-a-pin-after-a-module-rename]] Repair a pin after a module rename 🟢

## Objective

`fix --governs` rewrites every stale glob to its suggestion, in place, leaving `reviewed` alone.

## Satisfies

[[STORY-271|STORY-271-repair-a-pin-after-a-module-rename]] AC5, AC6, AC7. Closes the story.

## Context

- Story + ACs: [[STORY-271|STORY-271-repair-a-pin-after-a-module-rename]]
- Why `fix` applies rather than only suggesting, and why `reviewed` deliberately stays put: [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Design "Finding shape" final paragraph, §Decisions 5
- The suggestion lands in [[ITERATION-419|ITERATION-419-carry-rename-candidates-and-a-suggested-glob-on-the-zero-match-finding]].
- Touch: `src/cli/fix.rs:45` `run`, `:169` `run_json`, `:195` `run_human`; `src/cli/fix/output.rs` for reporting; `src/engine/ops/fix/` for the rewrite. `fix --config` (`src/cli/fix.rs:81`, `:102`, `:107`) is the precedent for a `fix` sub-mode with dry-run and JSON -- follow its shape rather than inventing a second one.
- Findings with no `suggested_glob` are skipped, not errors.
- The rewrite replaces one entry in the `governs` list and leaves the rest untouched, through the same frontmatter writer `pin` uses ([[ITERATION-418|ITERATION-418-stamp-reviewed-with-head-when-pinning]]).

## Tasks

1. Test-first: a document with a stale glob and a suggestion has that entry rewritten, with its other `governs` entries and its `reviewed` unchanged (AC5).
2. Test-first: `--json` lists document, old glob and new glob per rewrite (AC6).
3. Test-first: `validate` after the fix has no `governs-no-match` for that glob (AC7).
4. Implement, matching the `--config` sub-mode shape including dry-run if `fix` has one.
5. README: `fix --governs`.

## Out of scope

- Re-stamping `reviewed`. Deliberate -- [[RFC-069|RFC-069-document-trust-and-staleness-signals]] must still see the drift after the repair.
- Interactive selection of which globs to rewrite.
- Findings with no suggestion, and `governs-unowned`.

## Principles/conventions

`cargo run --quiet -- convention`. [[DICTUM-006|DICTUM-006-cli-patterns]] on `--json` and command module shape.

## Verification

The scratch rename from [[ITERATION-419|ITERATION-419-carry-rename-candidates-and-a-suggested-glob-on-the-zero-match-finding]]: run `fix --governs`, then `validate` is clean of `governs-no-match`, and `git diff` shows one changed glob line and no change to `reviewed`.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-419|ITERATION-419-carry-rename-candidates-and-a-suggested-glob-on-the-zero-match-finding]] Carry rename candidates and a suggested glob on the zero-match finding

**Implements**

- 🟢 [[STORY-271|STORY-271-repair-a-pin-after-a-module-rename]] Repair a pin after a module rename

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_419["ITERATION-419 Carry rename candidates and a suggested glob on the zero-match finding"]
  ITERATION_420["ITERATION-420 Rewrite stale globs with fix --governs"]
  STORY_271["STORY-271 Repair a pin after a module rename"]
  ITERATION_420 -->|implements| STORY_271
  ITERATION_419 -->|blocks| ITERATION_420
  style ITERATION_420 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-420-rewrite-stale-globs-with-fix-governs.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/iterations/ITERATION-420-rewrite-stale-globs-with-fix-governs.md) · mirror, do not edit here</sub>
