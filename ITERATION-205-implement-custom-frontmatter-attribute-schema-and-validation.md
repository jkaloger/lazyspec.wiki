# ITERATION-205 — Implement custom frontmatter attribute schema and validation

🟡 `draft` · [[iteration|Iterations]] · 2026-06-23 · jkaloger · edited 2026-06-24

> **Implements** [[STORY-150|STORY-150-custom-frontmatter-attribute-schema-capture-and-validation]] Custom frontmatter attribute schema, capture, and validation 🟢

<!-- intent: plan the concrete changes that satisfy a story's acceptance criteria -->

## Changes

- `src/engine/config.rs` (~`:195` `TypeDef`): add `attributes: Vec<AttrDef>`, `#[serde(default)]`.
  - New `struct AttrDef { name: String, kind: AttrKind, #[serde(default)] required: bool, #[serde(default)] values: Vec<String> }`.
  - New `enum AttrKind { Int, Float, Str, Enum, Date, Bool }`, serde rename lowercase.
- `src/engine/document.rs`:
  - New `enum AttrValue { Int(i64), Float(f64), Str(String), Bool(bool), Date(NaiveDate), Raw(serde_yaml::Value) }`. `Raw` = undeclared keys.
  - `RawFrontmatter` (`:197`): capture leftover keys via `#[serde(flatten)] extra: BTreeMap<String, serde_yaml::Value>`.
  - `DocMeta` (`:182`): add `attributes: BTreeMap<String, AttrValue>`. `parse()` (`:285`) coerce extra keys against type schema -> typed `AttrValue`, undeclared -> `Raw`. Date reuse `deserialize_naive_date` (`:11`).
- Validation: where validate rules run (engine validate module). Per doc, per declared attr:
  - wrong kind / enum not in `values` / missing `required` -> error.
  - undeclared key -> warning.
  - Schema lookup = doc type's `TypeDef.attributes`.

## Test Plan

- AC1: config w/ `[[types.attributes]]` deserializes -> `TypeDef.attributes` populated, all 6 kinds parse. unit.
- AC2: doc frontmatter `estimate: 5` -> `DocMeta.attributes["estimate"] == Int(5)`; `date` attr -> `Date`. unit.
- AC3: wrong kind / bad enum / missing required each -> validate **error**. 3 cases.
- AC4: undeclared key -> validate **warning**, doc still parses. unit.

## Notes

- `AttrValue::Raw` resolves [[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]] review gap (undeclared keys need a home).
- Additive to `DocMeta` (hot struct) — keep map empty-default so existing parse paths unchanged.
- No TUI/CLI surfacing here ([[ITERATION-207|ITERATION-207-expose-document-attributes-in-show-and-status-json]]).

---

## Relations

**Implements**

- 🟢 [[STORY-150|STORY-150-custom-frontmatter-attribute-schema-capture-and-validation]] Custom frontmatter attribute schema, capture, and validation

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_205["ITERATION-205 Implement custom frontmatter attribute schema and validation"]
  STORY_150["STORY-150 Custom frontmatter attribute schema, capture, and validation"]
  ITERATION_205 -->|implements| STORY_150
  style ITERATION_205 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-205-implement-custom-frontmatter-attribute-schema-and-validation.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/iterations/ITERATION-205-implement-custom-frontmatter-attribute-schema-and-validation.md) · mirror, do not edit here</sub>
