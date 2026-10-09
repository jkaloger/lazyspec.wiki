# ITERATION-415 — Seed this repo pins and turn unowned on

🟢 `complete` · [[iteration|Iterations]] · 2026-09-07 · Jack Kaloger · edited 2026-09-07

> **Implements** [[STORY-268|STORY-268-find-code-no-document-governs]] Find code no document governs 🟢

## Objective

This repo's `.lazyspec.toml` carries a `[governs]` scope and severity it passes clean, with the pins authored to make that true.

## Satisfies

[[STORY-268|STORY-268-find-code-no-document-governs]] AC6. Closes the story.

## Context

- Story + ACs: [[STORY-268|STORY-268-find-code-no-document-governs]]
- The rule lands in [[ITERATION-414|ITERATION-414-emit-governs-unowned-for-in-scope-files-no-document-governs]].
- Pin at module-directory depth, never per file: [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Design "Frontmatter". Adoption order -- seed pins, narrow `scope`, then turn `unowned` on: §Risks "Day-one flood". Why authoring pressure is the point: §Motivation 4.
- Touch: `.lazyspec.toml` `[governs]`; `governs` frontmatter on documents under `docs/convention/`, `docs/rfcs/`, `docs/specs/`.
- The dictums are the obvious first pins -- [[DICTUM-006|DICTUM-006-cli-patterns]] over `src/cli/**`, [[DICTUM-007|DICTUM-007-tui-patterns]] over `src/tui/**`, [[DICTUM-003|DICTUM-003-module-structure]] over module layout. Read what each one actually governs before pinning it; a `cli` tag is a hint, not the mapping.
- `scope` is the knob that keeps this honest. A narrow scope over genuinely pinned modules beats `src/**` propped up by invented pins.
- Authoring, not code. No Rust changes in this slice.

## Tasks

1. On a scratch copy, set `scope = ["src/**"]` and `unowned = "warning"` and run `validate --json`. That file list is the inventory. Do not commit that config.
2. Pin the modules that already have a document genuinely governing them.
3. Set `scope` to those modules and `unowned` to a severity this repo passes clean.
4. `validate` green.

## Out of scope

- Pinning every module, or writing new documents to cover unowned code. That is an ongoing authoring push, not a slice.
- Widening `scope` to all of `src/**`.
- Any change to the rule.

## Principles/conventions

`cargo run --quiet -- convention`. Convention principle 1: a pin exists because a document really governs that code, not to clear a finding.

## Verification

`cargo run --quiet -- validate --json | jq '[.warnings[], .errors[]] | map(select(.rule | startswith("governs-")))'` is `[]`. `cargo run --quiet -- why src/cli/show.rs --json` names at least one document.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-414|ITERATION-414-emit-governs-unowned-for-in-scope-files-no-document-governs]] Emit governs-unowned for in-scope files no document governs

**Implements**

- 🟢 [[STORY-268|STORY-268-find-code-no-document-governs]] Find code no document governs

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_414["ITERATION-414 Emit governs-unowned for in-scope files no document governs"]
  ITERATION_415["ITERATION-415 Seed this repo pins and turn unowned on"]
  STORY_268["STORY-268 Find code no document governs"]
  ITERATION_415 -->|implements| STORY_268
  ITERATION_414 -->|blocks| ITERATION_415
  style ITERATION_415 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-415-seed-this-repo-pins-and-turn-unowned-on.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/iterations/ITERATION-415-seed-this-repo-pins-and-turn-unowned-on.md) · mirror, do not edit here</sub>
