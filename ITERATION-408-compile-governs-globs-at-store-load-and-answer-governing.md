# ITERATION-408 — Compile governs globs at store load and answer governing

🟢 `complete` · [[iteration|Iterations]] · 2026-09-07 · Jack Kaloger · edited 2026-09-07

> **Implements** [[STORY-265|STORY-265-find-the-documents-that-govern-a-file]] Find the documents that govern a file 🟢
>
> **Blocks** [[ITERATION-409|ITERATION-409-add-the-why-path-verb]] Add the why path verb 🟢
>
> **Blocks** [[ITERATION-413|ITERATION-413-emit-governs-no-match-for-a-glob-that-matches-nothing]] Emit governs-no-match for a glob that matches nothing 🟢
>
> **Blocks** [[ITERATION-414|ITERATION-414-emit-governs-unowned-for-in-scope-files-no-document-governs]] Emit governs-unowned for in-scope files no document governs 🟢
>
> **Blocks** [[ITERATION-416|ITERATION-416-render-governs-and-reviewed-on-tui-and-web-document-detail]] Render governs and reviewed on TUI and web document detail 🟢
>
> **Blocks** [[ITERATION-417|ITERATION-417-match-a-file-path-in-tui-and-web-search]] Match a file path in TUI and web search 🟢

## Objective

The store holds compiled globs per document, and `governing(store, path)` returns every document whose glob matches, with the glob that matched.

## Satisfies

[[STORY-265|STORY-265-find-the-documents-that-govern-a-file]] AC4, AC7. Engine half of AC1-AC3.

## Context

- Story + ACs: [[STORY-265|STORY-265-find-the-documents-that-govern-a-file]]
- Signature, compile point, root semantics: [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Design "Frontmatter", §Interfaces `governing`
- Fields and `[governs]` config land in [[ITERATION-407|ITERATION-407-parse-governs-and-reviewed-frontmatter-and-the-governs-config-section]].
- Touch: `src/engine/store/loader.rs` (compile at load), `src/engine/store.rs` (hold the compiled set, expose `governing`). Engine only -- CONVENTION principle 3.
- Globs resolve relative to `config.governs.root`, not the docs repo. The docs-repo split is the case AC4 names.
- A `governs` entry that will not compile reports which document and which entry (AC7). Find how the loader surfaces a per-document load failure today and use that channel; do not add a second one.
- No index, no cache. A linear walk over documents until there is a measurement -- convention principle 6.

## Tasks

1. Compile each document's `governs` entries with `globset` at store load, keyed to the document.
2. Test-first: an entry that fails to compile produces a load error naming the document path and the entry (AC7).
3. Test-first: `governing` returns one `(&DocMeta, &str)` per matching glob; two documents matching one path both appear with their own globs (AC2); no match returns empty (AC3).
4. Test-first: with `root` pointed outside the docs tree, a path under that root matches and the same relative path under the docs repo does not (AC4).
5. Implement `governing`.

## Out of scope

- `why` or any CLI surface -- [[ITERATION-409|ITERATION-409-add-the-why-path-verb]].
- Validation rules over the compiled set -- [[STORY-267|STORY-267-catch-a-pin-that-matches-no-file]], [[STORY-268|STORY-268-find-code-no-document-governs]].
- Matching a glob against the filesystem (a directory walk). `governing` matches a path handed to it; the walk is the unowned rule's problem.

## Principles/conventions

`cargo run --quiet -- convention`. Principle 3 on the engine boundary, principle 6 on the absent index.

## Verification

Store load on this repo is unchanged with no pins present. A scratch document pinned `src/engine/**` makes `governing` return it for `src/engine/store.rs` and not for `src/cli/show.rs`.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-407|ITERATION-407-parse-governs-and-reviewed-frontmatter-and-the-governs-config-section]] Parse governs and reviewed frontmatter and the governs config section

**Blocks**

- 🟢 [[ITERATION-409|ITERATION-409-add-the-why-path-verb]] Add the why path verb
- 🟢 [[ITERATION-413|ITERATION-413-emit-governs-no-match-for-a-glob-that-matches-nothing]] Emit governs-no-match for a glob that matches nothing
- 🟢 [[ITERATION-414|ITERATION-414-emit-governs-unowned-for-in-scope-files-no-document-governs]] Emit governs-unowned for in-scope files no document governs
- 🟢 [[ITERATION-416|ITERATION-416-render-governs-and-reviewed-on-tui-and-web-document-detail]] Render governs and reviewed on TUI and web document detail
- 🟢 [[ITERATION-417|ITERATION-417-match-a-file-path-in-tui-and-web-search]] Match a file path in TUI and web search

**Implements**

- 🟢 [[STORY-265|STORY-265-find-the-documents-that-govern-a-file]] Find the documents that govern a file

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_407["ITERATION-407 Parse governs and reviewed frontmatter and the governs config section"]
  ITERATION_408["ITERATION-408 Compile governs globs at store load and answer governing"]
  ITERATION_409["ITERATION-409 Add the why path verb"]
  ITERATION_413["ITERATION-413 Emit governs-no-match for a glob that matches nothing"]
  ITERATION_414["ITERATION-414 Emit governs-unowned for in-scope files no document governs"]
  ITERATION_416["ITERATION-416 Render governs and reviewed on TUI and web document detail"]
  ITERATION_417["ITERATION-417 Match a file path in TUI and web search"]
  STORY_265["STORY-265 Find the documents that govern a file"]
  ITERATION_408 -->|implements| STORY_265
  ITERATION_408 -->|blocks| ITERATION_409
  ITERATION_408 -->|blocks| ITERATION_413
  ITERATION_408 -->|blocks| ITERATION_414
  ITERATION_408 -->|blocks| ITERATION_416
  ITERATION_408 -->|blocks| ITERATION_417
  ITERATION_407 -->|blocks| ITERATION_408
  style ITERATION_408 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-408-compile-governs-globs-at-store-load-and-answer-governing.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/iterations/ITERATION-408-compile-governs-globs-at-store-load-and-answer-governing.md) · mirror, do not edit here</sub>
