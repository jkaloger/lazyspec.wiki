# ITERATION-423 — Show the staleness band on show

🟢 `complete` · [[iteration|Iterations]] · 2026-09-08 · Jack Kaloger · edited 2026-09-08

> **Implements** [[STORY-272|STORY-272-see-how-stale-a-document-is]] See how stale a document is 🟢
>
> **Blocks** [[ITERATION-424|ITERATION-424-mark-drifted-records-on-why]] Mark drifted records on why 🟢

## Objective

`show <id>` carries the staleness object in `--json` and one staleness line in human output.

## Satisfies

[[STORY-272|STORY-272-see-how-stale-a-document-is]] AC1, AC2, AC3, AC4, AC5, AC6 -- end to end, on the surface the ACs name.

## Context

- Story + ACs: [[STORY-272|STORY-272-see-how-stale-a-document-is]]
- JSON object and the human line's exact wording: [[RFC-069|RFC-069-document-trust-and-staleness-signals]] §Design "Outputs"
- `compute` and its config land in the two previous slices. This slice calls, it does not decide.
- Touch:
  - `src/cli/show.rs:202` `run_json` -- `json["staleness"]` beside `body` and `comments`.
  - `src/cli/show.rs:107` `run` -- the line after `pin_rows` (`:146`), which is where `Governs:` and `Reviewed:` already print.
  - Both need a `&dyn GitRefOps`; `run` also needs `config` and `root`, which `run_json` already takes. `src/main.rs:263` and `:275` are the call sites; `GitCli` is imported at `:13` and passed boxed at `:607`.
  - `src/cli/json.rs:35` `doc_to_json` is shared with `list`, `context` and `status`. Staleness does not go there -- AC8 is a later slice but this is where it would be broken.
- The band is unconditional. A document with neither `reviewed` nor `governs` still prints a line, off its `date`.
- The human line prints whatever the anchor is: a sha for a reviewed document, a date for one without.

## Tasks

1. Thread `config`, `root` and a `&dyn GitRefOps` into `show::run`, and the git ops into `run_json`, from `main.rs`.
2. Test-first: `run_json`'s object matches [[RFC-069|RFC-069-document-trust-and-staleness-signals]] §Outputs for a drifted document and for an age-driven one.
3. Test-first: the human line for both, including the date anchor.
4. Implement.
5. README §`show` flags: the staleness line and the JSON key.

## Out of scope

- `why` -- next slice, with AC7 and AC8.
- The `stale` validation finding -- [[STORY-273|STORY-273-report-stale-documents-as-validation-findings]]. TUI and web badges -- [[STORY-275|STORY-275-show-the-staleness-band-where-documents-are-inspected]].
- `list`, `context`, `status`, `search`. They keep the `doc_to_json` shape they have.
- `show --open`. It resolves a target and prints no document.

## Principles/conventions

`cargo run --quiet -- convention`. [[DICTUM-006|DICTUM-006-cli-patterns]]: the human line and the JSON key carry the same facts; neither surface knows something the other does not.

## Verification

`cargo run --quiet -- show CONVENTION-001 --json | jq .staleness` against `cargo run --quiet -- show CONVENTION-001 | grep staleness` -- same band, same driver, same counts.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-422|ITERATION-422-compute-a-document-s-staleness-band]] Compute a document's staleness band

**Blocks**

- 🟢 [[ITERATION-424|ITERATION-424-mark-drifted-records-on-why]] Mark drifted records on why

**Implements**

- 🟢 [[STORY-272|STORY-272-see-how-stale-a-document-is]] See how stale a document is

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_422["ITERATION-422 Compute a document's staleness band"]
  ITERATION_423["ITERATION-423 Show the staleness band on show"]
  ITERATION_424["ITERATION-424 Mark drifted records on why"]
  STORY_272["STORY-272 See how stale a document is"]
  ITERATION_423 -->|implements| STORY_272
  ITERATION_423 -->|blocks| ITERATION_424
  ITERATION_422 -->|blocks| ITERATION_423
  style ITERATION_423 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-423-show-the-staleness-band-on-show.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/iterations/ITERATION-423-show-the-staleness-band-on-show.md) · mirror, do not edit here</sub>
