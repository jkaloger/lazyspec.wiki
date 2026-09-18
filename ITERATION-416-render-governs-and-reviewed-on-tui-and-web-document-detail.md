# ITERATION-416 — Render governs and reviewed on TUI and web document detail

🟢 `complete` · [[iteration|Iterations]] · 2026-09-07 · Jack Kaloger · edited 2026-09-08

> **Implements** [[STORY-269|STORY-269-look-up-governing-documents-from-the-tui-and-web]] Look up governing documents from the TUI and web 🟢

## Objective

`governs` and `reviewed` render on document detail in the TUI and the web view.

## Satisfies

[[STORY-269|STORY-269-look-up-governing-documents-from-the-tui-and-web]] AC1, AC2, AC6.

## Context

- Story + ACs: [[STORY-269|STORY-269-look-up-governing-documents-from-the-tui-and-web]]
- No new screen, column or graph mark: [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Non-goals, §Design "Surfaces"
- Fields land in [[ITERATION-407|ITERATION-407-parse-governs-and-reviewed-frontmatter-and-the-governs-config-section]].
- Touch:
  - `src/tui/views/panels.rs:1075` `build_preview_header_lines` -- where type, status, author, date and tags render. Tags at `:1104` are the omit-when-empty pattern AC6 wants.
  - `templates/doc_page.html:20` the `<dl class="doc-frontmatter">`. `tags` (`:27`) is the `{% if !x.is_empty() %}` pattern; `assignee` (`:25`) is the `Option` pattern for `reviewed`.
  - `src/web/routes.rs:347` `doc_page` -- the askama template struct gains both fields.
  - `src/web/assets.rs` stylesheet only if the new `<dd>` needs a rule; reuse an existing class if one fits.
- `reviewed` renders as authored. No shortening, no forge link, no age. Anything derived from it is [[RFC-069|RFC-069-document-trust-and-staleness-signals]].

## Tasks

1. Test-first in the `panels.rs` test module: header lines carry the globs and the sha when set, and neither label when unset (AC1, AC6).
2. Implement in `build_preview_header_lines`.
3. Test-first in the web integration tests: `doc_page` HTML carries both `<dt>`s when set and neither when unset (AC2, AC6).
4. Add the fields to the `doc_page` template struct and the `<dl>`.

## Out of scope

- File-path search -- [[ITERATION-417|ITERATION-417-match-a-file-path-in-tui-and-web-search]].
- Validation panels. The `governs-*` findings ride the existing one; [[STORY-267|STORY-267-catch-a-pin-that-matches-no-file]] and [[STORY-268|STORY-268-find-code-no-document-governs]] own them.
- Graph marks, list columns.

## Principles/conventions

`cargo run --quiet -- convention`. [[DICTUM-007|DICTUM-007-tui-patterns]]: views read state, they do not mutate it.

## Verification

`cargo run --quiet -- web` and the TUI both show the two rows on a pinned document and neither row on an unpinned one.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-408|ITERATION-408-compile-governs-globs-at-store-load-and-answer-governing]] Compile governs globs at store load and answer governing

**Implements**

- 🟢 [[STORY-269|STORY-269-look-up-governing-documents-from-the-tui-and-web]] Look up governing documents from the TUI and web

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_408["ITERATION-408 Compile governs globs at store load and answer governing"]
  ITERATION_416["ITERATION-416 Render governs and reviewed on TUI and web document detail"]
  STORY_269["STORY-269 Look up governing documents from the TUI and web"]
  ITERATION_416 -->|implements| STORY_269
  ITERATION_408 -->|blocks| ITERATION_416
  style ITERATION_416 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-416-render-governs-and-reviewed-on-tui-and-web-document-detail.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/iterations/ITERATION-416-render-governs-and-reviewed-on-tui-and-web-document-detail.md) · mirror, do not edit here</sub>
