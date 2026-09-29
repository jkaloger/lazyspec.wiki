# ITERATION-421 — Configure the staleness bands and the per-type driver

🟢 `complete` · [[iteration|Iterations]] · 2026-09-08 · Jack Kaloger · edited 2026-09-08

> **Implements** [[STORY-272|STORY-272-see-how-stale-a-document-is]] See how stale a document is 🟢
>
> **Blocks** [[ITERATION-422|ITERATION-422-compute-a-document-s-staleness-band]] Compute a document's staleness band 🟢

## Objective

`[staleness]` thresholds and a per-type `staleness` driver key load, round-trip through the config writer, and reach the schema.

## Satisfies

[[STORY-272|STORY-272-see-how-stale-a-document-is]], no AC on its own. AC3's thresholds and AC4's driver read this config; the compute slice satisfies them.

## Context

- Story + ACs: [[STORY-272|STORY-272-see-how-stale-a-document-is]]
- Shape, defaults and which types get `drift`: [[RFC-069|RFC-069-document-trust-and-staleness-signals]] §Design "Configuration"
- Touch:
  - `src/engine/config.rs:1244` `GovernsConfig` is the precedent for a new global table: struct, `default_*` fns, `Default` impl, field on `Config` (`:1137`), field on the raw config (`:1362`), unwrap in the raw-to-`Config` conversion (`:1902`).
  - `src/engine/config.rs:823` `status_authority` is the precedent for a new `[[types]]` key: `#[serde(default)]` on `TypeDef`, every `TypeDef` literal in tests, the writer at `src/engine/config_write.rs:101`, the round-trip test at `config.rs:4779` and the decor test at `config_write.rs:1539`.
  - `.lazyspec.toml` -- spec, convention and dictum get `staleness = "drift"`. RFC and ADR stay default.
  - `README.md:970` documents `[governs]`; `[staleness]` goes beside it, plus the per-type key in §Custom types.
- `aging` and `stale` are `"90d"` strings. No duration crate is in `Cargo.toml` and none is being added -- parse `<n>d` and error on anything else. The band table only ever compares whole days, so days is all the parse has to yield.
- Driver is an enum with two values, not a bool and not a string. Default is `age`; an unknown value is a config error, the way every other enum key in this file behaves.

## Tasks

1. Test-first: the table parses `"90d"`/`"180d"`; an absent table gives the same defaults; `aging = "ninety"` is a config error, not a panic.
2. Test-first: `staleness = "drift"` on a `[[types]]` entry parses, absent is `age`, an unknown value errors.
3. Implement both, following `GovernsConfig` and `status_authority`.
4. Writer: the type key survives a rewrite with its decor, and setting it writes the key.
5. `.lazyspec.toml`: spec, convention, dictum to `drift`.
6. README: the `[staleness]` table and the per-type key.

## Out of scope

- `[staleness].finding` -- [[STORY-273|STORY-273-report-stale-documents-as-validation-findings]], with the validation rule it configures. Nothing in this story reads it.
- `compute`, `show`, `why`. Nothing reads either key when this lands, by design.
- Stamping `reviewed` -- [[STORY-274|STORY-274-stamp-reviewed-when-i-move-a-document-s-status]].

## Principles/conventions

`cargo run --quiet -- convention`. [[DICTUM-005|DICTUM-005-tech-stack]]: `<n>d` is a dozen lines, not a dependency.

## Verification

`cargo run --quiet -- config show --json | jq '.staleness, (.documents.types[] | select(.name=="spec") | .staleness)'` gives the thresholds and `"drift"`.

---

## Relations

**Blocks**

- 🟢 [[ITERATION-422|ITERATION-422-compute-a-document-s-staleness-band]] Compute a document's staleness band

**Implements**

- 🟢 [[STORY-272|STORY-272-see-how-stale-a-document-is]] See how stale a document is

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_421["ITERATION-421 Configure the staleness bands and the per-type driver"]
  ITERATION_422["ITERATION-422 Compute a document's staleness band"]
  STORY_272["STORY-272 See how stale a document is"]
  ITERATION_421 -->|implements| STORY_272
  ITERATION_421 -->|blocks| ITERATION_422
  style ITERATION_421 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-421-configure-the-staleness-bands-and-the-per-type-driver.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/iterations/ITERATION-421-configure-the-staleness-bands-and-the-per-type-driver.md) · mirror, do not edit here</sub>
