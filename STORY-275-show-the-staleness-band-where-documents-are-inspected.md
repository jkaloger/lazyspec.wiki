# STORY-275 — Show the staleness band where documents are inspected

🟢 `complete` · [[story|Stories]] · 2026-09-08 · Jack Kaloger · edited 2026-09-08

> **Implements** [[RFC-069|RFC-069-document-trust-and-staleness-signals]] Document trust and staleness signals 🟢

As a reader browsing documents in the TUI or web view, I want the selected document's detail surface to show its staleness band, so that I can judge whether to trust what I am reading without dropping to the CLI.

## Acceptance criteria

- Given a document selected in the TUI, when its staleness has been computed, then its detail surface shows a band badge reading `fresh`, `aging` or `stale`, with the driver and the drift or age fact alongside.
- Given the same document opened in the web view, when its detail is rendered, then it shows the same band and facts.
- Given I move the cursor down a list of documents, when each selection changes, then the render loop never blocks on a git subprocess and the TUI stays responsive.
- Given a selection whose staleness has not yet been computed, when the detail surface renders, then it shows a placeholder in the badge's place.
- Given I move the selection on before a computation lands, when that result arrives, then it is dropped and the previously selected document's band is never shown against the current one.
- Given a list of documents in either surface, when rows are rendered, then no row carries a staleness band and no computation is issued per row.

## Notes

Computed in a background worker on selection, the same pattern search uses after [[BUG-011|BUG-011-tui-search-blocks-ui-thread-per-keystroke]], for the same reason: a git subprocess on the event loop stalls every cursor move. Detail surfaces only; list rows and list filters are named non-goals of [[RFC-069|RFC-069-document-trust-and-staleness-signals]].

---

## Relations

**Blocked by**

- 🟢 [[STORY-272|STORY-272-see-how-stale-a-document-is]] See how stale a document is

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-429|ITERATION-429-show-the-staleness-band-on-the-tui-detail-surface]] Show the staleness band on the TUI detail surface

**Implements**

- 🟢 [[RFC-069|RFC-069-document-trust-and-staleness-signals]] Document trust and staleness signals

**Related to**

- ⚪ [[BUG-025|BUG-025-filters-view-expands-the-wrong-document]] Filters view expands the wrong document

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_025["BUG-025 Filters view expands the wrong document"]
  ITERATION_429["ITERATION-429 Show the staleness band on the TUI detail surface"]
  RFC_069["RFC-069 Document trust and staleness signals"]
  STORY_272["STORY-272 See how stale a document is"]
  STORY_275["STORY-275 Show the staleness band where documents are inspected"]
  STORY_275 -->|implements| RFC_069
  BUG_025 -->|related-to| STORY_275
  ITERATION_429 -->|implements| STORY_275
  STORY_272 -->|blocks| STORY_275
  style STORY_275 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-275-show-the-staleness-band-where-documents-are-inspected.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/stories/STORY-275-show-the-staleness-band-where-documents-are-inspected.md) · mirror, do not edit here</sub>
