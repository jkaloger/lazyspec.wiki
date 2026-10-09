# STORY-267 — Catch a pin that matches no file

🟢 `complete` · [[story|Stories]] · 2026-09-07 · Jack Kaloger · edited 2026-09-08

> **Implements** [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup 🟢
>
> **Blocks** [[STORY-271|STORY-271-repair-a-pin-after-a-module-rename]] Repair a pin after a module rename 🟢

As a document author, I want `validate` to warn when a `governs` glob matches nothing, so that a pin left behind by a refactor is visible instead of silently governing nothing.

## Acceptance criteria

- Given a document whose `governs` glob matches zero files under root, when I run `validate`, then a `governs-no-match` warning names the document and the glob.
- Given the same case, when I run `validate --json`, then the finding carries `rule: governs-no-match`, `path`, `glob` and `message`.
- Given a glob that matches at least one file, when I run `validate`, then no `governs-no-match` finding is emitted for it.
- Given a document with several globs where one matches nothing, when I run `validate`, then exactly one finding is emitted, for that glob.
- Given the TUI validation panel, when this finding exists, then it appears there with the same message.

## Notes

Warning severity, fixed. The `renamed` and `suggested_glob` fields are empty here; a later story fills them from git when `reviewed` is set.

The web has no validation surface, so the rendering AC covers the TUI alone. See [[STORY-266|STORY-266-read-validation-findings-as-objects-in-validate-json]] Notes.

---

## Relations

**Blocked by**

- 🟢 [[STORY-265|STORY-265-find-the-documents-that-govern-a-file]] Find the documents that govern a file
- 🟢 [[STORY-266|STORY-266-read-validation-findings-as-objects-in-validate-json]] Read validation findings as objects in validate --json

**Blocks**

- 🟢 [[STORY-271|STORY-271-repair-a-pin-after-a-module-rename]] Repair a pin after a module rename

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-413|ITERATION-413-emit-governs-no-match-for-a-glob-that-matches-nothing]] Emit governs-no-match for a glob that matches nothing

**Implements**

- 🟢 [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_413["ITERATION-413 Emit governs-no-match for a glob that matches nothing"]
  RFC_068["RFC-068 Module pins and code ownership lookup"]
  STORY_265["STORY-265 Find the documents that govern a file"]
  STORY_266["STORY-266 Read validation findings as objects in validate --json"]
  STORY_267["STORY-267 Catch a pin that matches no file"]
  STORY_271["STORY-271 Repair a pin after a module rename"]
  STORY_267 -->|implements| RFC_068
  STORY_267 -->|blocks| STORY_271
  ITERATION_413 -->|implements| STORY_267
  STORY_265 -->|blocks| STORY_267
  STORY_266 -->|blocks| STORY_267
  style STORY_267 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-267-catch-a-pin-that-matches-no-file.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/stories/STORY-267-catch-a-pin-that-matches-no-file.md) · mirror, do not edit here</sub>
