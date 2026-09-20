# STORY-270 — Stamp a document as reviewed against current code

🟢 `complete` · [[story|Stories]] · 2026-09-07 · Jack Kaloger · edited 2026-09-08

> **Implements** [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup 🟢
>
> **Blocks** [[STORY-271|STORY-271-repair-a-pin-after-a-module-rename]] Repair a pin after a module rename 🟢

As a document author who has just checked a document against the code it governs, I want `pin <id>` to record the current commit in `reviewed`, so that one verb captures the review and later tooling has an anchor to diff from.

## Acceptance criteria

- Given a document, when I run `pin <id>`, then its frontmatter gains `reviewed: <HEAD sha>` and `show <id>` prints it.
- Given a document that already has `reviewed`, when I run `pin <id>`, then the value is replaced with the current `HEAD`.
- Given a document with `@ref` directives, when I run `pin <id>`, then blob hashes are pinned exactly as before, in the same run.
- Given `pin <id> --json`, when it succeeds, then the output includes the `reviewed` sha written.
- Given a repo with no git history or a detached state where `HEAD` cannot be read, when I run `pin <id>`, then the command reports the failure and leaves the document unchanged.

## Notes

Extends the existing verb; no `review <id>` alias, per [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] decision 6. `HEAD` is read through `GitRefOps::head`, so the fake in tests returns a fixed sha.

---

## Relations

**Blocked by**

- 🟢 [[STORY-265|STORY-265-find-the-documents-that-govern-a-file]] Find the documents that govern a file

**Blocks**

- 🟢 [[STORY-271|STORY-271-repair-a-pin-after-a-module-rename]] Repair a pin after a module rename

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-418|ITERATION-418-stamp-reviewed-with-head-when-pinning]] Stamp reviewed with HEAD when pinning

**Implements**

- 🟢 [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_418["ITERATION-418 Stamp reviewed with HEAD when pinning"]
  RFC_068["RFC-068 Module pins and code ownership lookup"]
  STORY_265["STORY-265 Find the documents that govern a file"]
  STORY_270["STORY-270 Stamp a document as reviewed against current code"]
  STORY_271["STORY-271 Repair a pin after a module rename"]
  STORY_270 -->|implements| RFC_068
  STORY_270 -->|blocks| STORY_271
  ITERATION_418 -->|implements| STORY_270
  STORY_265 -->|blocks| STORY_270
  style STORY_270 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-270-stamp-a-document-as-reviewed-against-current-code.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/stories/STORY-270-stamp-a-document-as-reviewed-against-current-code.md) · mirror, do not edit here</sub>
