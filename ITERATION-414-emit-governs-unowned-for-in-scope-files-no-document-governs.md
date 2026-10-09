# ITERATION-414 — Emit governs-unowned for in-scope files no document governs

🟢 `complete` · [[iteration|Iterations]] · 2026-09-07 · Jack Kaloger · edited 2026-09-07

> **Implements** [[STORY-268|STORY-268-find-code-no-document-governs]] Find code no document governs 🟢
>
> **Blocks** [[ITERATION-415|ITERATION-415-seed-this-repo-pins-and-turn-unowned-on]] Seed this repo pins and turn unowned on 🟢

## Objective

Files under `[governs] scope` that no document's glob matches become findings at the configured severity. Silent unless `unowned` is set.

## Satisfies

[[STORY-268|STORY-268-find-code-no-document-governs]] AC1, AC2, AC3, AC4, AC5.

## Context

- Story + ACs: [[STORY-268|STORY-268-find-code-no-document-governs]]
- Variant, severity source, and why the default is off: [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Design "Configuration" and "Validation" `GovernsUnowned`, §Decisions 4, §Risks "Day-one flood"
- `GovernsConfig` lands in [[ITERATION-407|ITERATION-407-parse-governs-and-reviewed-frontmatter-and-the-governs-config-section]], compiled globs in [[ITERATION-408|ITERATION-408-compile-governs-globs-at-store-load-and-answer-governing]], object findings in [[ITERATION-411|ITERATION-411-serialise-validation-findings-as-objects-with-a-rule-slug]].
- Touch: `src/engine/validation.rs` -- variant, `Display`, `rule()` slug `governs-unowned`, rule struct. The rule needs `Config` to read severity; find how a rule reaches config today and follow it, do not thread a new parameter through the registry.
- `unowned: None` short-circuits before any filesystem walk. `scope: []` with `unowned` set emits nothing rather than walking the whole root -- the author narrowed it to nothing on purpose.
- Error severity exiting non-zero is the existing errors-versus-warnings split, not new logic (AC2).

## Tasks

1. Test-first: `scope = ["src/**"]`, `unowned = "warning"` -- one warning per unowned file, none for files a glob covers (AC1).
2. Test-first: `unowned = "error"` puts the same findings on the errors side and `validate` exits non-zero (AC2).
3. Test-first: no `unowned` key gives no findings whatever `scope` says (AC3); a narrowed `scope` leaves files outside it silent (AC4).
4. Add the variant, `Display` and slug; implement and register the rule.
5. Test-first: the `--json` finding carries `rule`, `file`, `message`, so `jq 'select(.rule=="governs-unowned") | .file'` lists the files (AC5).

## Out of scope

- Setting this repo's own `[governs]` config and seeding pins -- AC6, [[ITERATION-415|ITERATION-415-seed-this-repo-pins-and-turn-unowned-on]]. Turning it on before pins exist is the flood [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Risks describes.
- A dedicated command for unowned files. [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Non-goals.
- `governs-no-match` -- [[STORY-267|STORY-267-catch-a-pin-that-matches-no-file]].

## Principles/conventions

`cargo run --quiet -- convention`. [[DICTUM-004|DICTUM-004-testing]]: the walk goes through a `TempDir` fixture, not this repo.

## Verification

On a temp project, pin one module and leave a sibling module unpinned under the same `scope`: exactly the sibling's files are reported, and dropping `unowned` from the config silences them.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-408|ITERATION-408-compile-governs-globs-at-store-load-and-answer-governing]] Compile governs globs at store load and answer governing
- 🟢 [[ITERATION-411|ITERATION-411-serialise-validation-findings-as-objects-with-a-rule-slug]] Serialise validation findings as objects with a rule slug

**Blocks**

- 🟢 [[ITERATION-415|ITERATION-415-seed-this-repo-pins-and-turn-unowned-on]] Seed this repo pins and turn unowned on

**Implements**

- 🟢 [[STORY-268|STORY-268-find-code-no-document-governs]] Find code no document governs

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_408["ITERATION-408 Compile governs globs at store load and answer governing"]
  ITERATION_411["ITERATION-411 Serialise validation findings as objects with a rule slug"]
  ITERATION_414["ITERATION-414 Emit governs-unowned for in-scope files no document governs"]
  ITERATION_415["ITERATION-415 Seed this repo pins and turn unowned on"]
  STORY_268["STORY-268 Find code no document governs"]
  ITERATION_414 -->|implements| STORY_268
  ITERATION_414 -->|blocks| ITERATION_415
  ITERATION_408 -->|blocks| ITERATION_414
  ITERATION_411 -->|blocks| ITERATION_414
  style ITERATION_414 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-414-emit-governs-unowned-for-in-scope-files-no-document-governs.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/iterations/ITERATION-414-emit-governs-unowned-for-in-scope-files-no-document-governs.md) · mirror, do not edit here</sub>
