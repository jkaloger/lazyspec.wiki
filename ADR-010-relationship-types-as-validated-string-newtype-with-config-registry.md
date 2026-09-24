# ADR-010 — Relationship types as validated string newtype with config registry

🟢 `accepted` · [[adr|ADRs]] · 2026-06-18 · jkaloger · edited 2026-06-18
[[#config|Tag-config]] [[#relationships|Tag-relationships]] [[#architecture|Tag-architecture]]

> **Related to** [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]] Unopinionated document types and relationships 🟢

## Context

`RelationType` is a closed Rust enum (`src/engine/document.rs:116`): 4 variants, ~89 references across 12 files. To let projects declare their own relationship vocabulary, the set must be defined by config at runtime, not by an enum at compile time. Doc types already solved this: `DocType(String)` newtype (`document.rs:54`) accepts any string, validated by rules rather than by the type system.

## Decision

Replace the `RelationType` enum with a `RelationType(String)` newtype, mirroring `DocType`. Relationship vocabulary is declared in `[[relationships]]` as `RelationshipDef { name, inverse }` and loaded into a registry on `Config`. The newtype stays unvalidated as a value; `link` rejects an unknown relationship via registry lookup and `validate` flags unknowns. `FromStr` stays pure (string → newtype). Type-pair constraints are out of scope here — they remain in `[[rules]]` (see [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]]).

Rejected: a hybrid `enum + Other(String)` (two representations of one value, defeats exhaustiveness) and an interned handle (compiler-grade machinery with no measured perf need across pass-through sites; violates principle 6).

## Consequences

- Doc types and relationship types are modeled identically — one mental model.
- The ~89-site change is mechanical because parsing stays pure and validation is a separate registry check.
- Validity is a runtime/validation property, not a compile-time guarantee; unknown relationships surface at `link` and `validate`, consistent with how unknown doc types behave today.

---

## Relations

**Related to**

- 🟢 [[ADR-030|ADR-030-document-dag-as-a-single-edge-table]] Document DAG as a single edge table
- 🟢 [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]] Unopinionated document types and relationships

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_010["ADR-010 Relationship types as validated string newtype with config registry"]
  ADR_030["ADR-030 Document DAG as a single edge table"]
  RFC_042["RFC-042 Unopinionated document types and relationships"]
  ADR_010 -->|related-to| RFC_042
  ADR_030 -->|related-to| ADR_010
  style ADR_010 stroke-width:3px
```

</details>

<sub>Source: [docs/adrs/ADR-010-relationship-types-as-validated-string-newtype-with-config-registry.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/adrs/ADR-010-relationship-types-as-validated-string-newtype-with-config-registry.md) · mirror, do not edit here</sub>
