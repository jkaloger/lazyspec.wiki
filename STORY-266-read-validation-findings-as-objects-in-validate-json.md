# STORY-266 — Read validation findings as objects in validate --json

🟢 `complete` · [[story|Stories]] · 2026-09-07 · Jack Kaloger · edited 2026-09-08

> **Implements** [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup 🟢
>
> **Related to** [[STORY-264|STORY-264-structure-unsatisfied-edge-findings-in-validate-json]] Structure unsatisfied-edge findings in validate --json 🟡
>
> **Blocks** [[STORY-267|STORY-267-catch-a-pin-that-matches-no-file]] Catch a pin that matches no file 🟢
>
> **Blocks** [[STORY-268|STORY-268-find-code-no-document-governs]] Find code no document governs 🟢

As an agent consuming `validate --json`, I want every finding to be an object with a `rule` slug and a `message`, so that I can select findings by rule and read repair data as fields instead of parsing a sentence.

## Acceptance criteria

- Given any validation finding, when `validate --json` reports it, then `warnings` and `errors` contain objects, each with `rule` and `message`, plus the variant's own fields.
- Given the `message` field, when compared with the string `validate --json` emitted before this change, then the text is identical.
- Given human-readable `validate` output, when nothing else changes, then its wording is unchanged.
- Given the TUI validation panel, when a finding renders, then it displays `message` and nothing else about it changes.
- Given the `/lazy` and `/execute` skill prose, when this lands, then any instruction that string-parses a finding reads `rule` or a field instead.

## Notes

Breaking change for `validate --json` consumers, accepted in [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Risks. Must land before any `governs-*` rule because those findings carry fields a string cannot hold. [[STORY-264|STORY-264-structure-unsatisfied-edge-findings-in-validate-json]] asks the same shape for `UnsatisfiedEdge`; this story is the general form and satisfies it once `UnsatisfiedEdge` serialises its fields.

The web has no validation surface — `src/web/server.rs` routes list, fragment, search, graph, doc and static only. The rendering AC covers the TUI alone. Building a web validation view is out of scope here per [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] §Non-goals; it wants its own story.

---

## Relations

**Blocks**

- 🟢 [[STORY-267|STORY-267-catch-a-pin-that-matches-no-file]] Catch a pin that matches no file
- 🟢 [[STORY-268|STORY-268-find-code-no-document-governs]] Find code no document governs

**Implemented by** — 2/2 complete

- 🟢 [[ITERATION-411|ITERATION-411-serialise-validation-findings-as-objects-with-a-rule-slug]] Serialise validation findings as objects with a rule slug
- 🟢 [[ITERATION-412|ITERATION-412-point-skill-prose-at-rule-slugs-instead-of-finding-strings]] Point skill prose at rule slugs instead of finding strings

**Implements**

- 🟢 [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup

**Related to**

- 🟡 [[STORY-264|STORY-264-structure-unsatisfied-edge-findings-in-validate-json]] Structure unsatisfied-edge findings in validate --json

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_411["ITERATION-411 Serialise validation findings as objects with a rule slug"]
  ITERATION_412["ITERATION-412 Point skill prose at rule slugs instead of finding strings"]
  RFC_068["RFC-068 Module pins and code ownership lookup"]
  STORY_264["STORY-264 Structure unsatisfied-edge findings in validate --json"]
  STORY_266["STORY-266 Read validation findings as objects in validate --json"]
  STORY_267["STORY-267 Catch a pin that matches no file"]
  STORY_268["STORY-268 Find code no document governs"]
  STORY_266 -->|implements| RFC_068
  STORY_266 -->|related-to| STORY_264
  STORY_266 -->|blocks| STORY_267
  STORY_266 -->|blocks| STORY_268
  ITERATION_411 -->|implements| STORY_266
  ITERATION_412 -->|implements| STORY_266
  style STORY_266 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-266-read-validation-findings-as-objects-in-validate-json.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/stories/STORY-266-read-validation-findings-as-objects-in-validate-json.md) · mirror, do not edit here</sub>
