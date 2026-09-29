# STORY-265 — Find the documents that govern a file

🟢 `complete` · [[story|Stories]] · 2026-09-07 · Jack Kaloger · edited 2026-09-08

> **Implements** [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup 🟢
>
> **Blocks** [[STORY-267|STORY-267-catch-a-pin-that-matches-no-file]] Catch a pin that matches no file 🟢
>
> **Blocks** [[STORY-268|STORY-268-find-code-no-document-governs]] Find code no document governs 🟢
>
> **Blocks** [[STORY-269|STORY-269-look-up-governing-documents-from-the-tui-and-web]] Look up governing documents from the TUI and web 🟢
>
> **Blocks** [[STORY-270|STORY-270-stamp-a-document-as-reviewed-against-current-code]] Stamp a document as reviewed against current code 🟢

As an agent about to change a source file, I want `why <path>` to list the documents that declare that file in `governs`, so that I read the spec that applies instead of grepping and guessing.

## Acceptance criteria

- Given a document with `governs: [src/engine/context/**]`, when I run `why src/engine/context/resolve.rs --json`, then the output is a list containing that document's id, type, title, status, `reviewed` and the glob that matched.
- Given two documents whose globs both match a path, when I run `why <path>`, then both appear, each with its own matching glob.
- Given a path no glob matches, when I run `why <path> --json`, then the output is an empty list and the exit code is zero.
- Given `[governs] root = "../app"`, when globs are matched, then they resolve relative to that root, not the docs repo.
- Given a document with `governs` and `reviewed` set, when I run `show <id>` or `show <id> --json`, then both fields are printed.
- Given a document of any type with no `governs` key, when the store loads, then it parses with an empty list and no finding.
- Given a `governs` entry that is not a valid glob, when the store loads, then the load reports which document and which entry failed.

## Notes

Walking skeleton for [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]]. Parse `governs` and `reviewed` on `DocMeta`, load `[governs]`, compile with `globset` at store load, add `governing(store, path)` in the engine and a `why` verb in the CLI. No validation rules, no TUI or web changes; those are later slices. `reviewed` is parsed but not judged; [[RFC-069|RFC-069-document-trust-and-staleness-signals]] owns that.

---

## Relations

**Blocks**

- 🟢 [[STORY-267|STORY-267-catch-a-pin-that-matches-no-file]] Catch a pin that matches no file
- 🟢 [[STORY-268|STORY-268-find-code-no-document-governs]] Find code no document governs
- 🟢 [[STORY-269|STORY-269-look-up-governing-documents-from-the-tui-and-web]] Look up governing documents from the TUI and web
- 🟢 [[STORY-270|STORY-270-stamp-a-document-as-reviewed-against-current-code]] Stamp a document as reviewed against current code

**Implemented by** — 4/4 complete

- 🟢 [[ITERATION-407|ITERATION-407-parse-governs-and-reviewed-frontmatter-and-the-governs-config-section]] Parse governs and reviewed frontmatter and the governs config section
- 🟢 [[ITERATION-408|ITERATION-408-compile-governs-globs-at-store-load-and-answer-governing]] Compile governs globs at store load and answer governing
- 🟢 [[ITERATION-409|ITERATION-409-add-the-why-path-verb]] Add the why path verb
- 🟢 [[ITERATION-410|ITERATION-410-print-governs-and-reviewed-in-show]] Print governs and reviewed in show

**Implements**

- 🟢 [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_407["ITERATION-407 Parse governs and reviewed frontmatter and the governs config section"]
  ITERATION_408["ITERATION-408 Compile governs globs at store load and answer governing"]
  ITERATION_409["ITERATION-409 Add the why path verb"]
  ITERATION_410["ITERATION-410 Print governs and reviewed in show"]
  RFC_068["RFC-068 Module pins and code ownership lookup"]
  STORY_265["STORY-265 Find the documents that govern a file"]
  STORY_267["STORY-267 Catch a pin that matches no file"]
  STORY_268["STORY-268 Find code no document governs"]
  STORY_269["STORY-269 Look up governing documents from the TUI and web"]
  STORY_270["STORY-270 Stamp a document as reviewed against current code"]
  STORY_265 -->|implements| RFC_068
  STORY_265 -->|blocks| STORY_267
  STORY_265 -->|blocks| STORY_268
  STORY_265 -->|blocks| STORY_269
  STORY_265 -->|blocks| STORY_270
  ITERATION_407 -->|implements| STORY_265
  ITERATION_408 -->|implements| STORY_265
  ITERATION_409 -->|implements| STORY_265
  ITERATION_410 -->|implements| STORY_265
  style STORY_265 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-265-find-the-documents-that-govern-a-file.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/stories/STORY-265-find-the-documents-that-govern-a-file.md) · mirror, do not edit here</sub>
