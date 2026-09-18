# ITERATION-207 — Expose document attributes in show and status JSON

🟡 `draft` · [[iteration|Iterations]] · 2026-06-23 · jkaloger · edited 2026-06-24

> **Implements** [[STORY-152|STORY-152-expose-document-attributes-in-show-and-status-json]] Expose document attributes in show and status --json 🟢

<!-- intent: plan the concrete changes that satisfy a story's acceptance criteria -->

## Changes

- Depends [[ITERATION-205|ITERATION-205-implement-custom-frontmatter-attribute-schema-and-validation]] (`DocMeta.attributes`).
- `AttrValue`: derive `Serialize` -> JSON (Int->number, Date->`YYYY-MM-DD` string, Raw->passthrough).
- `src/cli/show.rs` (show `--json` builder): add `"attributes"` field from `DocMeta.attributes`. Empty map -> `{}`.
- `src/cli/status.rs` (status `--json`, per-doc entry): add `"attributes"` per document. Empty -> `{}`.
- README: note `attributes` field in show/status JSON schema.

## Test Plan

- AC1: `show <id> --json` w/ attrs -> `.attributes` typed (int number, enum string, date string). cli integration.
- AC2: `status --json` -> each doc entry has `.attributes`. cli integration.
- AC3: doc w/o attrs -> `.attributes == {}` present, stable shape. cli integration.

## Notes

- Principle 2: agents read same attrs as TUI.
- Stable empty `{}` so consumers needn't null-check.

---

## Relations

**Implements**

- 🟢 [[STORY-152|STORY-152-expose-document-attributes-in-show-and-status-json]] Expose document attributes in show and status --json

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_207["ITERATION-207 Expose document attributes in show and status JSON"]
  STORY_152["STORY-152 Expose document attributes in show and status --json"]
  ITERATION_207 -->|implements| STORY_152
  style ITERATION_207 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-207-expose-document-attributes-in-show-and-status-json.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/iterations/ITERATION-207-expose-document-attributes-in-show-and-status-json.md) · mirror, do not edit here</sub>
