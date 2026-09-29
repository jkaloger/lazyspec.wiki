# ITERATION-409 — Add the why path verb

🟢 `complete` · [[iteration|Iterations]] · 2026-09-07 · Jack Kaloger · edited 2026-09-07

> **Implements** [[STORY-265|STORY-265-find-the-documents-that-govern-a-file]] Find the documents that govern a file 🟢

## Objective

`why <path>` lists the documents governing a file, human and `--json`.

## Satisfies

[[STORY-265|STORY-265-find-the-documents-that-govern-a-file]] AC1, AC2, AC3.

## Context

- Story + ACs: [[STORY-265|STORY-265-find-the-documents-that-govern-a-file]]
- Exact JSON shape, and why this is a verb rather than a flag on `context` or `search`: [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Design "Lookup", §Interfaces sample output, §Decisions 8
- Engine function: [[ITERATION-408|ITERATION-408-compile-governs-globs-at-store-load-and-answer-governing]].
- Touch: `src/cli/why.rs` (new), the `Commands` enum in `src/cli.rs` (single dispatch point, [[DICTUM-006|DICTUM-006-cli-patterns]]), `src/main.rs` (wiring only), `src/cli/completions.rs` if the completion list is hand-maintained, `README.md` command reference.
- The argument is a file path, not a document id. Do not route it through `resolve_shorthand_or_path` (`src/cli/resolve.rs`); ID fuzzy-matching a path is wrong.
- Per result: id, type, title, status, `reviewed`, matching glob.

## Tasks

1. Test-first in `tests/integration/`: `why <path> --json` on a temp project with one pinned document returns one object carrying the six fields (AC1).
2. Test-first: two documents whose globs both match return two objects, each with its own glob (AC2).
3. Test-first: a path nothing matches returns `[]` with exit code zero (AC3).
4. Implement `cli/why.rs` with `run` / `run_json` per [[DICTUM-006|DICTUM-006-cli-patterns]]; formatting through `cli/style.rs`, JSON through the `cli/json.rs` patterns.
5. Register in `cli.rs`, wire in `main.rs`, extend completions.
6. README: `why` in the command reference.

## Out of scope

- `show` output -- [[ITERATION-410|ITERATION-410-print-governs-and-reviewed-in-show]].
- TUI and web lookup -- [[STORY-269|STORY-269-look-up-governing-documents-from-the-tui-and-web]].
- Any validation rule.

## Principles/conventions

`cargo run --quiet -- convention`. [[DICTUM-006|DICTUM-006-cli-patterns]] for command module shape and `--json`.

## Verification

`cargo run --quiet -- why src/engine/store.rs --json` on this repo returns `[]` and exits 0 today; pin a scratch document at `src/engine/**` and it returns that document.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-408|ITERATION-408-compile-governs-globs-at-store-load-and-answer-governing]] Compile governs globs at store load and answer governing

**Implements**

- 🟢 [[STORY-265|STORY-265-find-the-documents-that-govern-a-file]] Find the documents that govern a file

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_408["ITERATION-408 Compile governs globs at store load and answer governing"]
  ITERATION_409["ITERATION-409 Add the why path verb"]
  STORY_265["STORY-265 Find the documents that govern a file"]
  ITERATION_409 -->|implements| STORY_265
  ITERATION_408 -->|blocks| ITERATION_409
  style ITERATION_409 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-409-add-the-why-path-verb.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/iterations/ITERATION-409-add-the-why-path-verb.md) · mirror, do not edit here</sub>
