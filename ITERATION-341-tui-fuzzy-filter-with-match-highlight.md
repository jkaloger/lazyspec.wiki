# ITERATION-341 — TUI fuzzy filter with match highlight

🟢 `complete` · [[iteration|Iterations]] · 2026-07-20 · jkaloger · edited 2026-07-22

> **Implements** [[STORY-130|STORY-130-tui-fuzzy-filter-with-match-highlight]] TUI fuzzy filter with match highlight 🔵

## Objective

TUI live filter uses fuzzy scorer: subsequence match, score-desc rows, body coverage via lazy in-memory-cached body reads, matched-char highlight.

## Satisfies

[[STORY-130|STORY-130-tui-fuzzy-filter-with-match-highlight]] — all ACs (subsequence match kept, score-desc rows, live update, body-only match appears, matched chars highlighted, empty on no-match via score floor).

## Context

- Story + ACs: [[STORY-130|STORY-130-tui-fuzzy-filter-with-match-highlight]]
- Design: [[RFC-043|RFC-043-fuzzy-search-across-cli-and-tui]] §Sketch; body coverage + lazy in-memory body cache: [[ADR-013|ADR-013-body-content-available-for-fuzzy-match-via-lazy-streaming-index]] (see its "Deviation from the original streaming design" — the nucleo injector/DiskCache were not built; TUI routes through `Store::search`)
- Engine scorer + score floor: [[STORY-129|STORY-129-engine-fuzzy-matcher-and-ranked-search]] (blocking)
- Touch:
  - `src/tui/state/app.rs` — `SearchEntry` (243), `rebuild_search_index` (1823, metadata inject), `update_search` (2230): replace `.contains()` (2241) + alpha `sort()` (2244)
  - `src/tui/views/overlays.rs` — `draw_search_overlay` (945), rows (968): highlight
  - `src/tui/infra/event_loop.rs` — `rebuild_search_index` calls (485/555/567/592); file-watch invalidation

## Tasks

1. Replace `update_search` substring path with a call to the shared engine `Store::search`; drop the `SearchEntry`/`search_index`/`rebuild_search_index` substring machinery (metadata read live from `store.docs`).
2. Results arrive score-desc from the engine (drop the alpha `results.sort()`); live update as query changes.
3. Body coverage via lazy in-memory cache ([[ADR-013|ADR-013-body-content-available-for-fuzzy-match-via-lazy-streaming-index]]): `Store::search` reads each body on first query and memoizes it in an in-memory `body_cache`; `reload_file`/`remove_file` invalidate on file-watch. (No background streaming/injector; no `DiskCache` — see [[ADR-013|ADR-013-body-content-available-for-fuzzy-match-via-lazy-streaming-index]] deviation note.)
4. Highlight matched chars in `draw_search_overlay` rows using engine `match_indices` (same nucleo config as `search`).
5. Tests: subsequence title match retained; score-desc order; body-only match appears; no-match → empty (score floor); highlight indices present on matched row.

## Out of scope

- Engine matcher/scoring/floor → [[STORY-129|STORY-129-engine-fuzzy-matcher-and-ranked-search]].
- CLI ranking + `score` → [[STORY-131|STORY-131-cli-search-ranking-and-score-output]].
- Link-editor fuzzy filter.

## Principles/conventions

- .lazyspec convention: TUI depends on engine only, never CLI (principle 3); engine owns matching; fast startup preserved — `body_cache` empty at boot, bodies read lazily on first search ([[ADR-013|ADR-013-body-content-available-for-fuzzy-match-via-lazy-streaming-index]]).

## Verification

- Startup latency unchanged (metadata-only at boot; no body reads until first search).

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-340|ITERATION-340-engine-fuzzy-matcher-and-ranked-search]] Engine fuzzy matcher and ranked search

**Implements**

- 🔵 [[STORY-130|STORY-130-tui-fuzzy-filter-with-match-highlight]] TUI fuzzy filter with match highlight

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_340["ITERATION-340 Engine fuzzy matcher and ranked search"]
  ITERATION_341["ITERATION-341 TUI fuzzy filter with match highlight"]
  STORY_130["STORY-130 TUI fuzzy filter with match highlight"]
  ITERATION_341 -->|implements| STORY_130
  ITERATION_340 -->|blocks| ITERATION_341
  style ITERATION_341 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-341-tui-fuzzy-filter-with-match-highlight.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/iterations/ITERATION-341-tui-fuzzy-filter-with-match-highlight.md) · mirror, do not edit here</sub>
