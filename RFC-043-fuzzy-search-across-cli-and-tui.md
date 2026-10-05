# RFC-043 — Fuzzy search across CLI and TUI

🟢 `accepted` · [[rfc|RFCs]] · 2026-06-18 · jkaloger · edited 2026-06-18

> **Related to** [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]] Unopinionated document types and relationships 🟢

## Problem

Search is substring-only. Engine `search()` (`src/engine/store.rs:308`) lowercases query + target and calls `.contains()`, returning one result per doc in nondeterministic HashMap-iteration order. TUI filter uses the same approach over a pre-lowercased `searchable` field (`src/tui/state/app.rs:27`, filter at `app.rs:794`). No subsequence matching, no typo tolerance, no ranking. Finding a doc requires recalling an exact contiguous substring.

## Intent

Replace substring match with fuzzy subsequence matching + relevance ranking, shared by CLI `search` and TUI filter. Matcher lives in the engine layer so CLI and TUI consume one implementation (dependency flow inward — neither surface owns search logic).

## Sketch

- Add the full `nucleo` crate (not only `nucleo-matcher`): an fzf-style streaming matcher with an injector, background worker pool, and per-frame ranked snapshots. Pure Rust, used by helix/zed.
- Engine `search()` returns scored, rank-sorted results with a deterministic tie-break (by path) and a score floor that drops non-matches.
- `> [unresolved: src/cli/search.rs`] — `--json` output gains a `score` field; results ordered by score desc; no result cap.
- TUI filter consumes the same scorer; live results sorted by score, with matched characters highlighted in rows.
- Match surface: title + tags + path + **body**. The TUI sources body lazily through the `nucleo` injector to keep startup fast (see [[ADR-013|ADR-013-body-content-available-for-fuzzy-match-via-lazy-streaming-index]], which supersedes [[ADR-002|ADR-002-frontmatter-only-indexing]]).

## Stories

- [[STORY-129|STORY-129-engine-fuzzy-matcher-and-ranked-search]] — Engine fuzzy matcher + ranked `search()` results (foundation).
- [[STORY-130|STORY-130-tui-fuzzy-filter-with-match-highlight]] — TUI filter consumes fuzzy scorer (replace `.contains()` path), body coverage, matched-char highlight.
- [[STORY-131|STORY-131-cli-search-ranking-and-score-output]] — CLI search ranking + `score` in `--json`.

## Decisions

Resolved during planning (RFC open questions closed):

- **Body-text fuzzy match: yes.** Match over body in addition to title/tags/path. For the TUI this means body must reach the matcher; [[ADR-013|ADR-013-body-content-available-for-fuzzy-match-via-lazy-streaming-index]] supersedes [[ADR-002|ADR-002-frontmatter-only-indexing]] (frontmatter-only indexing) and specifies lazy body load streamed through the `nucleo` injector, preserving fast startup.
- **Result cap / score floor:** engine applies a score floor that excludes non-matches; no hard result cap on CLI `--json` (agents may want all); TUI is bounded by the viewport.
- **Matched-char highlight in TUI: yes** ([[STORY-130|STORY-130-tui-fuzzy-filter-with-match-highlight]]), using the matcher's match indices.

---

## Relations

**Implemented by** — 0/3 complete

- 🔵 [[STORY-129|STORY-129-engine-fuzzy-matcher-and-ranked-search]] Engine fuzzy matcher and ranked search
- 🔵 [[STORY-130|STORY-130-tui-fuzzy-filter-with-match-highlight]] TUI fuzzy filter with match highlight
- 🔵 [[STORY-131|STORY-131-cli-search-ranking-and-score-output]] CLI search ranking and score output

**Related to**

- 🟢 [[ADR-013|ADR-013-body-content-available-for-fuzzy-match-via-lazy-streaming-index]] Body content available for fuzzy match via lazy streaming index
- 🟢 [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]] Unopinionated document types and relationships
- ⚫ [[RFC-044|RFC-044-fast-linked-document-creation]] ~~Fast linked-document creation~~

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_013["ADR-013 Body content available for fuzzy match via lazy streaming index"]
  RFC_042["RFC-042 Unopinionated document types and relationships"]
  RFC_043["RFC-043 Fuzzy search across CLI and TUI"]
  RFC_044["RFC-044 Fast linked-document creation"]
  STORY_129["STORY-129 Engine fuzzy matcher and ranked search"]
  STORY_130["STORY-130 TUI fuzzy filter with match highlight"]
  STORY_131["STORY-131 CLI search ranking and score output"]
  RFC_043 -->|related-to| RFC_042
  ADR_013 -->|related-to| RFC_043
  RFC_044 -->|related-to| RFC_043
  STORY_129 -->|implements| RFC_043
  STORY_130 -->|implements| RFC_043
  STORY_131 -->|implements| RFC_043
  style RFC_043 stroke-width:3px
```

</details>

<sub>Source: [docs/rfcs/RFC-043-fuzzy-search-across-cli-and-tui.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/rfcs/RFC-043-fuzzy-search-across-cli-and-tui.md) · mirror, do not edit here</sub>
