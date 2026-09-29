# ITERATION-340 — Engine fuzzy matcher and ranked search

🟢 `complete` · [[iteration|Iterations]] · 2026-07-20 · jkaloger · edited 2026-07-22

> **Implements** [[STORY-129|STORY-129-engine-fuzzy-matcher-and-ranked-search]] Engine fuzzy matcher and ranked search 🔵
>
> **Blocks** [[ITERATION-341|ITERATION-341-tui-fuzzy-filter-with-match-highlight]] TUI fuzzy filter with match highlight 🟢
>
> **Blocks** [[ITERATION-342|ITERATION-342-cli-search-ranking-and-score-output]] CLI search ranking and score output 🟢

## Objective

Engine `search()` returns fuzzy-subsequence-matched, score-ranked results across title/tags/path/body; add `score` to `SearchResult`.

## Satisfies

[[STORY-129|STORY-129-engine-fuzzy-matcher-and-ranked-search]] — all ACs (subsequence match, score-desc order, deterministic tie-break, score-floor exclusion, body-field match, one result per doc = best field, `score` exposed).

## Context

- Story + ACs: [[STORY-129|STORY-129-engine-fuzzy-matcher-and-ranked-search]]
- Design + decisions (nucleo, score floor, tie-break by path, no cap): [[RFC-043|RFC-043-fuzzy-search-across-cli-and-tui]] §Sketch/§Decisions
- Body-in-matcher + full `nucleo` crate rationale: [[ADR-013|ADR-013-body-content-available-for-fuzzy-match-via-lazy-streaming-index]]
- Touch:
  - `Cargo.toml` — add `nucleo` (full crate, not `nucleo-matcher`; per [[ADR-013|ADR-013-body-content-available-for-fuzzy-match-via-lazy-streaming-index]])
  - `src/engine/store.rs` — `SearchResult` (571): add `score`; `Store::search` (349): rewrite substring `.contains()` path → nucleo scoring; sort (396) date→score
  - `src/engine/store.rs` tests mod (577)

## Tasks

1. Add `nucleo` dep to `Cargo.toml`.
2. `SearchResult` (store.rs:571): add numeric `score` field.
3. Rewrite `Store::search`: per doc, score query vs title/tags/path/body via nucleo; keep best-scoring field → `match_field` + `snippet` (preserve existing body ±40-char window at 384-386); drop below score floor; one result/doc; sort score-desc, tie-break by path.
4. Test-first (store.rs tests mod): non-contiguous subsequence title match (e.g. `enfz`→`engine fuzzy`); ranking order; equal-score tie-break stable across repeated runs (by path); score-floor drops non-matcher; body-only match → `match_field == "body"`.

## Out of scope

- CLI `--json` `score` + result order → [[STORY-131|STORY-131-cli-search-ranking-and-score-output]].
- TUI filter, highlight, lazy body streaming → [[STORY-130|STORY-130-tui-fuzzy-filter-with-match-highlight]].
- Match-index highlight API — TUI drives its own nucleo instance ([[STORY-130|STORY-130-tui-fuzzy-filter-with-match-highlight]]); not exposed here.

## Principles/conventions

- .lazyspec convention: engine layer only, no CLI/TUI dep (principle 3); nucleo per Rust ecosystem norm (principle 5); trait seams only where two uses exist (principle 6).

## Verification

- Repeated `search` runs over equal-score docs → identical order (tie-break by path).

---

## Relations

**Blocks**

- 🟢 [[ITERATION-341|ITERATION-341-tui-fuzzy-filter-with-match-highlight]] TUI fuzzy filter with match highlight
- 🟢 [[ITERATION-342|ITERATION-342-cli-search-ranking-and-score-output]] CLI search ranking and score output

**Implements**

- 🔵 [[STORY-129|STORY-129-engine-fuzzy-matcher-and-ranked-search]] Engine fuzzy matcher and ranked search

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_340["ITERATION-340 Engine fuzzy matcher and ranked search"]
  ITERATION_341["ITERATION-341 TUI fuzzy filter with match highlight"]
  ITERATION_342["ITERATION-342 CLI search ranking and score output"]
  STORY_129["STORY-129 Engine fuzzy matcher and ranked search"]
  ITERATION_340 -->|implements| STORY_129
  ITERATION_340 -->|blocks| ITERATION_341
  ITERATION_340 -->|blocks| ITERATION_342
  style ITERATION_340 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-340-engine-fuzzy-matcher-and-ranked-search.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/iterations/ITERATION-340-engine-fuzzy-matcher-and-ranked-search.md) · mirror, do not edit here</sub>
