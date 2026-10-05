# STORY-268 — Find code no document governs

🟢 `complete` · [[story|Stories]] · 2026-09-07 · Jack Kaloger · edited 2026-09-08

> **Implements** [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup 🟢

As a maintainer seeding pins, I want `validate` to list files in scope that no document governs, so that the unpinned modules are a finding I can work down in CI rather than a gap nobody sees.

## Acceptance criteria

- Given `[governs] scope = ["src/**"]` and `unowned = "warning"`, when I run `validate`, then one `governs-unowned` warning is emitted per file under scope that no document's glob matches.
- Given `unowned = "error"`, when unowned files exist, then the findings are errors and `validate` exits non-zero.
- Given no `unowned` key in config, when I run `validate`, then no `governs-unowned` findings are emitted, whatever `scope` says.
- Given `scope` narrowed to one module, when I run `validate`, then files outside that module are not reported.
- Given `validate --json`, when an unowned file is reported, then the finding carries `rule: governs-unowned`, `file` and `message`, so `jq 'select(.rule=="governs-unowned") | .file'` lists the files.
- Given this repo's own config, when the story lands, then `scope` and `unowned` are set to values that pass `validate`.

## Notes

Default off, per [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Configuration: an unpinned repo turning this on gets one finding per file. Dogfooding requirement in the last criterion is what grows pin density here.

---

## Relations

**Blocked by**

- 🟢 [[STORY-265|STORY-265-find-the-documents-that-govern-a-file]] Find the documents that govern a file
- 🟢 [[STORY-266|STORY-266-read-validation-findings-as-objects-in-validate-json]] Read validation findings as objects in validate --json

**Implemented by** — 2/2 complete

- 🟢 [[ITERATION-414|ITERATION-414-emit-governs-unowned-for-in-scope-files-no-document-governs]] Emit governs-unowned for in-scope files no document governs
- 🟢 [[ITERATION-415|ITERATION-415-seed-this-repo-pins-and-turn-unowned-on]] Seed this repo pins and turn unowned on

**Implements**

- 🟢 [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_414["ITERATION-414 Emit governs-unowned for in-scope files no document governs"]
  ITERATION_415["ITERATION-415 Seed this repo pins and turn unowned on"]
  RFC_068["RFC-068 Module pins and code ownership lookup"]
  STORY_265["STORY-265 Find the documents that govern a file"]
  STORY_266["STORY-266 Read validation findings as objects in validate --json"]
  STORY_268["STORY-268 Find code no document governs"]
  STORY_268 -->|implements| RFC_068
  ITERATION_414 -->|implements| STORY_268
  ITERATION_415 -->|implements| STORY_268
  STORY_265 -->|blocks| STORY_268
  STORY_266 -->|blocks| STORY_268
  style STORY_268 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-268-find-code-no-document-governs.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-268-find-code-no-document-governs.md) · mirror, do not edit here</sub>
