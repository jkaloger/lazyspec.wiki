# ITERATION-424 — Mark drifted records on why

🟢 `complete` · [[iteration|Iterations]] · 2026-09-08 · Jack Kaloger · edited 2026-09-08

> **Implements** [[STORY-272|STORY-272-see-how-stale-a-document-is]] See how stale a document is 🟢

## Objective

`why <path> --json` marks each governing record `drifted`, and no command outside `show` and `why` pays for a band.

## Satisfies

[[STORY-272|STORY-272-see-how-stale-a-document-is]] AC7, AC8. Closes the story.

## Context

- Story + ACs: [[STORY-272|STORY-272-see-how-stale-a-document-is]]
- `drifted` on the `why` record: [[RFC-069|RFC-069-document-trust-and-staleness-signals]] §Design "Outputs", last paragraph. On-demand-only: §Design "Computation", §Decisions 2.
- Touch:
  - `src/cli/why.rs:12` `entry` gains `drifted`; `run_json` (`:23`) and `run` (`:57`) need `config`, `root` and a `&dyn GitRefOps`, threaded from `src/main.rs:515`.
  - `src/cli/json.rs:35` `doc_to_json` -- the shape `list`, `context`, `status` and `search` share. It gains nothing.
- `drifted` is `compute(...).drift.files > 0`. A record with no `reviewed` has zero drift by the previous slice's fallback, which is AC7's second half -- no second rule for it here.
- One `compute` per record, not one per store. `governing` (`src/engine/store.rs:215`) already returns only the matching documents.
- AC8 is mostly held by construction: `Store::load` takes no git ops, so store load cannot issue a subprocess. What is worth a test is that `doc_to_json` carries no `staleness` key, so no command reading it acquired one.

## Tasks

1. Thread `config`, `root` and a `&dyn GitRefOps` into `why::run` and `run_json`.
2. Test-first: a record whose governed files moved since `reviewed` is `drifted: true`; unchanged is `false`; no `reviewed` is `false` and calls no git (AC7).
3. Test-first: `doc_to_json` has no `staleness` key (AC8).
4. Implement.
5. README §`why`: the `drifted` field.

## Out of scope

- Human `why` output. AC7 names `--json`; the card list stays as it is.
- The `stale` validation finding -- [[STORY-273|STORY-273-report-stale-documents-as-validation-findings]]. `validate` is exempt from AC8 for exactly that reason.
- TUI and web -- [[STORY-275|STORY-275-show-the-staleness-band-where-documents-are-inspected]]. Neither reads `why`.

## Principles/conventions

`cargo run --quiet -- convention`. Principle 6: `drifted` is a field on the record that already exists, not a second staleness surface.

## Verification

`cargo run --quiet -- why src/engine/store.rs --json | jq '.[] | {id, drifted}'`, then `cargo run --quiet -- list --json | jq -e 'map(has("staleness")) | any | not'`.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-423|ITERATION-423-show-the-staleness-band-on-show]] Show the staleness band on show

**Implements**

- 🟢 [[STORY-272|STORY-272-see-how-stale-a-document-is]] See how stale a document is

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_423["ITERATION-423 Show the staleness band on show"]
  ITERATION_424["ITERATION-424 Mark drifted records on why"]
  STORY_272["STORY-272 See how stale a document is"]
  ITERATION_424 -->|implements| STORY_272
  ITERATION_423 -->|blocks| ITERATION_424
  style ITERATION_424 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-424-mark-drifted-records-on-why.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/iterations/ITERATION-424-mark-drifted-records-on-why.md) · mirror, do not edit here</sub>
