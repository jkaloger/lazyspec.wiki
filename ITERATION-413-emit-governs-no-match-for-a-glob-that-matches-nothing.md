# ITERATION-413 — Emit governs-no-match for a glob that matches nothing

🟢 `complete` · [[iteration|Iterations]] · 2026-09-07 · Jack Kaloger · edited 2026-09-07

> **Implements** [[STORY-267|STORY-267-catch-a-pin-that-matches-no-file]] Catch a pin that matches no file 🟢
>
> **Blocks** [[ITERATION-419|ITERATION-419-carry-rename-candidates-and-a-suggested-glob-on-the-zero-match-finding]] Carry rename candidates and a suggested glob on the zero-match finding 🟢

## Objective

`validate` warns once per `governs` glob that matches zero files under root.

## Satisfies

[[STORY-267|STORY-267-catch-a-pin-that-matches-no-file]] AC1, AC2, AC3, AC4, AC5. Closes the story.

## Context

- Story + ACs: [[STORY-267|STORY-267-catch-a-pin-that-matches-no-file]]
- Variant fields and fixed warning severity: [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Design "Validation", `GovernsNoMatch`
- Compiled globs land in [[ITERATION-408|ITERATION-408-compile-governs-globs-at-store-load-and-answer-governing]]; object findings in [[ITERATION-411|ITERATION-411-serialise-validation-findings-as-objects-with-a-rule-slug]]. Both are prerequisites.
- Touch: `src/engine/validation.rs` -- new variant, `Display` arm, `rule()` arm (`governs-no-match`), and a rule struct registered where the others are. [[ITERATION-406|ITERATION-406-remove-acceptance-gating-validation-findings]] removed `StatusConsistencyRule` from that registry; read what it looks like now rather than the pre-removal shape.
- `renamed` and `suggested_glob` are on the variant from day one but stay empty and `None` here. [[STORY-271|STORY-271-repair-a-pin-after-a-module-rename]] fills them. Do not stub a git call.
- Per glob, not per document: three globs with one miss is one finding (AC4).
- Matching a glob against the filesystem needs a walk under `governs.root`. Reuse the walker the store already loads with; do not add one.

## Tasks

1. Test-first: one glob matching zero files gives one finding naming the document path and the glob (AC1).
2. Test-first: a glob with at least one match gives none (AC3); three globs with one miss give exactly one (AC4).
3. Add the variant, its `Display` string and its `rule()` slug.
4. Implement the rule, register it.
5. Test-first in `cli/validate.rs`: the `--json` finding carries `rule`, `path`, `glob`, `message` (AC2).

## Out of scope

- Populating `renamed` / `suggested_glob`, and `fix --governs` -- [[STORY-271|STORY-271-repair-a-pin-after-a-module-rename]].
- `governs-unowned` -- [[STORY-268|STORY-268-find-code-no-document-governs]].
- A TUI or web change. The finding rides the existing warnings panel (`src/tui/views/overlays.rs:879`) with no code change, and the web has no validation view. Confirm AC5, do not build for it.

## Principles/conventions

`cargo run --quiet -- convention`. Follow the last validation rule added, per [[DICTUM-003|DICTUM-003-module-structure]] §Conventions.

## Verification

Pin a scratch document in this repo at `governs: ["src/nope/**"]`. `cargo run --quiet -- validate --json | jq '.warnings[] | select(.rule=="governs-no-match")'` names it with that glob. Remove the pin, the finding goes.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-408|ITERATION-408-compile-governs-globs-at-store-load-and-answer-governing]] Compile governs globs at store load and answer governing
- 🟢 [[ITERATION-411|ITERATION-411-serialise-validation-findings-as-objects-with-a-rule-slug]] Serialise validation findings as objects with a rule slug

**Blocks**

- 🟢 [[ITERATION-419|ITERATION-419-carry-rename-candidates-and-a-suggested-glob-on-the-zero-match-finding]] Carry rename candidates and a suggested glob on the zero-match finding

**Implements**

- 🟢 [[STORY-267|STORY-267-catch-a-pin-that-matches-no-file]] Catch a pin that matches no file

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_408["ITERATION-408 Compile governs globs at store load and answer governing"]
  ITERATION_411["ITERATION-411 Serialise validation findings as objects with a rule slug"]
  ITERATION_413["ITERATION-413 Emit governs-no-match for a glob that matches nothing"]
  ITERATION_419["ITERATION-419 Carry rename candidates and a suggested glob on the zero-match finding"]
  STORY_267["STORY-267 Catch a pin that matches no file"]
  ITERATION_413 -->|implements| STORY_267
  ITERATION_413 -->|blocks| ITERATION_419
  ITERATION_408 -->|blocks| ITERATION_413
  ITERATION_411 -->|blocks| ITERATION_413
  style ITERATION_413 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-413-emit-governs-no-match-for-a-glob-that-matches-nothing.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/iterations/ITERATION-413-emit-governs-no-match-for-a-glob-that-matches-nothing.md) · mirror, do not edit here</sub>
