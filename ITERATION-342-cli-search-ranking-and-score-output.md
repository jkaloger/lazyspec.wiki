# ITERATION-342 — CLI search ranking and score output

🟢 `complete` · [[iteration|Iterations]] · 2026-07-20 · jkaloger · edited 2026-07-22

> **Implements** [[STORY-131|STORY-131-cli-search-ranking-and-score-output]] CLI search ranking and score output 🔵

## Objective

CLI `search` surfaces per-result `score` in `--json` and orders results score-desc in both `--json` and human modes.

## Satisfies

[[STORY-131|STORY-131-cli-search-ranking-and-score-output]] — all ACs (`score` in `--json`, `--json` score-desc, human score-desc, `--type` filter keeps order, no cap, `match_field`/`snippet` unchanged).

## Context

- Story + ACs: [[STORY-131|STORY-131-cli-search-ranking-and-score-output]]
- Design (no cap, engine owns floor): [[RFC-043|RFC-043-fuzzy-search-across-cli-and-tui]] §Decisions
- Scored/ranked engine results: [[STORY-129|STORY-129-engine-fuzzy-matcher-and-ranked-search]] (blocking)
- Touch:
  - `src/cli/search.rs` — `json_output` (16): add `score`; `run` (29) + `run_json` (60): rely on engine score-desc, no re-sort, no cap; `filter_results` (8) preserved

## Tasks

1. `json_output` (search.rs:16): add `json["score"] = r.score`.
2. Emit results in engine order (score-desc from [[STORY-129|STORY-129-engine-fuzzy-matcher-and-ranked-search]]) in both `run` + `run_json`; no CLI re-sort, no cap; human mode prints same order.
3. Preserve `--type` filter (`filter_results`), `match_field`, `snippet`.
4. Tests: `--json` includes numeric `score`; array score-desc; human-mode order score-desc; `--type` filters + keeps order; every match present (no cap); `match_field`/`snippet` unchanged.

## Out of scope

- Engine scorer/score/rank → [[STORY-129|STORY-129-engine-fuzzy-matcher-and-ranked-search]].
- TUI filter + highlight → [[STORY-130|STORY-130-tui-fuzzy-filter-with-match-highlight]].

## Principles/conventions

- .lazyspec convention: every command supports `--json` (principle 2); CLI depends on engine only (principle 3); CLI formats, engine ranks — no cap in CLI.

## Verification

- `search --type <t> --json` → only that type, still score-desc.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-340|ITERATION-340-engine-fuzzy-matcher-and-ranked-search]] Engine fuzzy matcher and ranked search

**Implements**

- 🔵 [[STORY-131|STORY-131-cli-search-ranking-and-score-output]] CLI search ranking and score output

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_340["ITERATION-340 Engine fuzzy matcher and ranked search"]
  ITERATION_342["ITERATION-342 CLI search ranking and score output"]
  STORY_131["STORY-131 CLI search ranking and score output"]
  ITERATION_342 -->|implements| STORY_131
  ITERATION_340 -->|blocks| ITERATION_342
  style ITERATION_342 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-342-cli-search-ranking-and-score-output.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/iterations/ITERATION-342-cli-search-ranking-and-score-output.md) · mirror, do not edit here</sub>
