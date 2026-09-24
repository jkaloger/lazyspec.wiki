# ITERATION-411 — Serialise validation findings as objects with a rule slug

🟢 `complete` · [[iteration|Iterations]] · 2026-09-07 · Jack Kaloger · edited 2026-09-07

> **Implements** [[STORY-266|STORY-266-read-validation-findings-as-objects-in-validate-json]] Read validation findings as objects in validate --json 🟢
>
> **Blocks** [[ITERATION-412|ITERATION-412-point-skill-prose-at-rule-slugs-instead-of-finding-strings]] Point skill prose at rule slugs instead of finding strings 🟢
>
> **Blocks** [[ITERATION-413|ITERATION-413-emit-governs-no-match-for-a-glob-that-matches-nothing]] Emit governs-no-match for a glob that matches nothing 🟢
>
> **Blocks** [[ITERATION-414|ITERATION-414-emit-governs-unowned-for-in-scope-files-no-document-governs]] Emit governs-unowned for in-scope files no document governs 🟢

## Objective

`validate --json` emits `warnings` and `errors` as objects carrying `rule`, `message` and the variant's own fields. Message text and human output are byte-identical to today.

## Satisfies

[[STORY-266|STORY-266-read-validation-findings-as-objects-in-validate-json]] AC1, AC2, AC3, AC4.

## Context

- Story + ACs: [[STORY-266|STORY-266-read-validation-findings-as-objects-in-validate-json]]
- Object shape, one slug per variant, why a string cannot carry repair data: [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Design "Finding shape", §Interfaces `ValidationIssue::rule`, §Decisions 7, §Risks "`validate --json` breaks"
- Touch:
  - `src/engine/validation.rs:10` `ValidationIssue` -- `rule()` plus a serialisation carrying `rule`, `message` and the variant fields. Exhaustive match, no wildcard ([[DICTUM-001|DICTUM-001-idiomatic-rust]]), so a later variant cannot ship without a slug.
  - `src/cli/validate.rs:68` -- `warnings` and `errors` are `format!("{}", w)` today. That string *is* `message`; AC2 is a byte-for-byte guarantee against it.
  - `src/cli/validate.rs:36` `gh_auth_warnings` produces plain strings with no variant behind them. Decide their slug and keep them in the array -- they are not `ValidationIssue`s and must not be dropped.
  - `src/cli/validate.rs:86` `run_human` -- must not change (AC3).
  - `src/tui/state/app.rs:923` builds `validation_warnings: Vec<String>` from `e.to_string()`. That is `message`, so the TUI half of AC4 is "still compiles, still renders", not a rewrite. Panel: `src/tui/views/overlays.rs:879`.
- The web has no validation view -- `src/web/server.rs:77` routes list, fragment, search, graph, doc, static only. The web half of AC4 is vacuous. Confirm and say so in the report; do not build one.
- `UnsatisfiedEdge` (`validation.rs:15`) is the variant [[STORY-264|STORY-264-structure-unsatisfied-edge-findings-in-validate-json]] wants field-serialised. Serialising its fields here is what closes that overlap.

## Tasks

1. Test-first in `validation.rs`: every variant has a distinct, non-empty `rule()`.
2. Add `rule()` over an exhaustive match.
3. Test-first in `validate.rs`: for a fixture with one warning and one error, each JSON object's `message` equals the `Display` string and `rule` is the variant's slug.
4. Implement the object serialisation, variant fields included.
5. Pin `run_human` output for the same fixture against a golden string (AC3).
6. Update every consumer that string-matches a finding: `tests/integration/`, the TUI panel path.

## Out of scope

- Skill and README prose -- [[ITERATION-412|ITERATION-412-point-skill-prose-at-rule-slugs-instead-of-finding-strings]].
- Any `governs-*` rule -- [[STORY-267|STORY-267-catch-a-pin-that-matches-no-file]], [[STORY-268|STORY-268-find-code-no-document-governs]].
- Building a web validation view. [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Non-goals has no new surfaces.
- Rewording any human message.

## Principles/conventions

`cargo run --quiet -- convention`. [[DICTUM-001|DICTUM-001-idiomatic-rust]] on exhaustive matching; [[DICTUM-006|DICTUM-006-cli-patterns]] on consistent JSON. Engine change: check TUI and web for consumers before and after.

## Verification

Capture `cargo run --quiet -- validate --json | jq -c '.warnings, .errors'` on this repo before the change. After, `jq -c '[.warnings[].message], [.errors[].message]'` is identical to it.

---

## Relations

**Blocks**

- 🟢 [[ITERATION-412|ITERATION-412-point-skill-prose-at-rule-slugs-instead-of-finding-strings]] Point skill prose at rule slugs instead of finding strings
- 🟢 [[ITERATION-413|ITERATION-413-emit-governs-no-match-for-a-glob-that-matches-nothing]] Emit governs-no-match for a glob that matches nothing
- 🟢 [[ITERATION-414|ITERATION-414-emit-governs-unowned-for-in-scope-files-no-document-governs]] Emit governs-unowned for in-scope files no document governs

**Implements**

- 🟢 [[STORY-266|STORY-266-read-validation-findings-as-objects-in-validate-json]] Read validation findings as objects in validate --json

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_411["ITERATION-411 Serialise validation findings as objects with a rule slug"]
  ITERATION_412["ITERATION-412 Point skill prose at rule slugs instead of finding strings"]
  ITERATION_413["ITERATION-413 Emit governs-no-match for a glob that matches nothing"]
  ITERATION_414["ITERATION-414 Emit governs-unowned for in-scope files no document governs"]
  STORY_266["STORY-266 Read validation findings as objects in validate --json"]
  ITERATION_411 -->|implements| STORY_266
  ITERATION_411 -->|blocks| ITERATION_412
  ITERATION_411 -->|blocks| ITERATION_413
  ITERATION_411 -->|blocks| ITERATION_414
  style ITERATION_411 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-411-serialise-validation-findings-as-objects-with-a-rule-slug.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/iterations/ITERATION-411-serialise-validation-findings-as-objects-with-a-rule-slug.md) · mirror, do not edit here</sub>
