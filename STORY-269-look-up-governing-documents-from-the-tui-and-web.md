# STORY-269 — Look up governing documents from the TUI and web

🟢 `complete` · [[story|Stories]] · 2026-09-07 · Jack Kaloger · edited 2026-09-08

> **Implements** [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup 🟢

As a reader browsing documents in the TUI or web view, I want to see a document's pins and to type a file path into search to find its governing documents, so that the lookup `why` gives the CLI is available without leaving the browser.

## Acceptance criteria

- Given a document with `governs` and `reviewed`, when I open its detail in the TUI, then both fields render alongside the other frontmatter fields.
- Given the same document, when I open its detail in the web view, then both fields render.
- Given a file path typed into TUI fuzzy search (`/`), when documents have globs matching that path, then those documents appear in the results.
- Given the same path typed into the web search box, then the same documents appear.
- Given a query that matches both a title and a path, when results render, then both sets appear; path matches are additive to text matches.
- Given a document with no pins, when detail renders, then no empty `governs` or `reviewed` row is shown.

## Notes

No new screen, column or graph mark, per [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Non-goals. Matching goes through the engine's `governing` function from the walking skeleton; the TUI and web only call it.

---

## Relations

**Blocked by**

- 🟢 [[STORY-265|STORY-265-find-the-documents-that-govern-a-file]] Find the documents that govern a file

**Implemented by** — 2/2 complete

- 🟢 [[ITERATION-416|ITERATION-416-render-governs-and-reviewed-on-tui-and-web-document-detail]] Render governs and reviewed on TUI and web document detail
- 🟢 [[ITERATION-417|ITERATION-417-match-a-file-path-in-tui-and-web-search]] Match a file path in TUI and web search

**Implements**

- 🟢 [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_416["ITERATION-416 Render governs and reviewed on TUI and web document detail"]
  ITERATION_417["ITERATION-417 Match a file path in TUI and web search"]
  RFC_068["RFC-068 Module pins and code ownership lookup"]
  STORY_265["STORY-265 Find the documents that govern a file"]
  STORY_269["STORY-269 Look up governing documents from the TUI and web"]
  STORY_269 -->|implements| RFC_068
  ITERATION_416 -->|implements| STORY_269
  ITERATION_417 -->|implements| STORY_269
  STORY_265 -->|blocks| STORY_269
  style STORY_269 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-269-look-up-governing-documents-from-the-tui-and-web.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/stories/STORY-269-look-up-governing-documents-from-the-tui-and-web.md) · mirror, do not edit here</sub>
