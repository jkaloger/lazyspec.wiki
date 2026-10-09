# RFC-042 — Unopinionated document types and relationships

🟢 `accepted` · [[rfc|RFCs]] · 2026-06-18 · jkaloger · edited 2026-06-18
[[#config|Tag-config]] [[#types|Tag-types]] [[#relationships|Tag-relationships]] [[#architecture|Tag-architecture]]

## Problem

Engine bakes the RFC→Story→Iteration ontology into code. `default_types()` (`src/engine/config.rs:351`) hardcodes 7 types. `default_rules()` (`config.rs:385`) hardcodes relationship names (`implements`) and parent-child chains. `Directories{rfcs,adrs,stories,iterations}` (`config.rs:244`) is a named-field struct that structurally assumes those 4 types exist. Relationship types are a closed enum: `RelationType` (`src/engine/document.rs:116`), 4 variants, ~89 references across 12 files spanning all three layers, with `FromStr`/`Display`/`resolve_rel_keyword` and inverse aliases all hardcoded.

Doc types are already open at the model level — `DocType(String)` newtype (`document.rs:54`) accepts any string; the opinionation is only the config fallback and `Directories`. Relationship types are not: the enum is closed, so a project can't add a relationship vocabulary without a code change.

## Intent

Engine carries no built-in document types, relationship types, relationship names, or validation rules. All declared in `.lazyspec.toml`. The sole home for defaults is the config `init` writes (and `fix` injects on migration). A fresh checkout's behavior is identical to today because `init` writes the same starter set; the difference is that the set lives in config, not code.

## Design

Resolved decisions (each has an ADR):

1. **Relationship model mirrors `DocType`.** `RelationType` becomes a `RelationType(String)` newtype validated against a config-loaded registry, exactly as doc types already work. No closed enum. ([[ADR-010|ADR-010-relationship-types-as-validated-string-newtype-with-config-registry]])
2. **Vocabulary vs constraints split.** A relationship's *vocabulary* (name + inverse) lives in `[[relationships]]`. Type-pair *constraints* (which types may link with which relationship) stay in `[[rules]]`, referencing relationships by name. Relations are arbitrary doc→doc at the model level (`related: Vec<Relation>` on every `DocMeta`); constraints are a validation-layer concern only.
3. **Strict load, zero engine defaults.** Missing `[[types]]` or `[[relationships]]` is a hard error. No silent fallback in the load path. ([[ADR-011|ADR-011-strict-config-load-with-no-engine-baked-defaults]])
4. **Migration via `fix`.** `fix` gains a `--config` flag and a lenient config read (bypassing strict load) that injects the standard `[[relationships]]`/`[[rules]]` blocks. The strict-load error names `fix` as the remedy. ([[ADR-012|ADR-012-config-migration-via-fix-config-with-lenient-read]])

Decided by precedent (mirror `DocType`):

- The newtype stays unvalidated as a value; `link` errors on an unknown relationship via registry lookup, and `validate` flags unknowns. `FromStr` stays pure (string → newtype), so the ~89-site refactor is mechanical.
- #55's inverse mechanism (store once, flip on display) is unchanged; only the *source* of inverse names moves from `INVERSE_STRS`/`resolve_rel_keyword` to the config `inverse` field.
- `Directories` named struct deleted; dirs derive from `types`. The `"story"→"stories"` pluralization helper dies with the defaults (`plural` is already a required `TypeDef` field).

`context` traversal already walks relationships generically (no type literals in `context.rs`), so the ontology removal does not touch chain traversal.

## Interface sketch

```toml
@draft [[relationships]]
name = "implements"
inverse = "implemented-by"   # omit => symmetric (e.g. related-to)

[[relationships]]
name = "related-to"

# constraints reference relationships by name, unchanged shape:
[[rules]]
shape = "parent-child"
child = "story"
parent = "rfc"
link = "implements"
```

```rust
@draft pub struct RelationType(String);              // mirrors DocType(String)

@draft pub struct RelationshipDef {                  // one per [[relationships]]
    name: String,
    inverse: Option<String>,
}
```

`> [unresolved: src/engine/document.rs#RelationType`] — enum replaced by the newtype above.
`> [unresolved: src/engine/config.rs#Directories`] — deleted; dirs derived from `types`.

## Stories

1. **Strict config-driven doc types.** Remove `default_types`/`directories_from_types`/`types_from_directories`, generalize away `Directories`, strict-load error for missing `[[types]]`. Model already open, so mostly deletion + error wiring.
2. **Relationship vocabulary as config.** `[[relationships]]` + `RelationshipDef` registry; `RelationType` enum → newtype; `link`/`unlink`/`validate` consume the registry; inverse sourced from config. The ~89-site change; ships atomically as one compile unit.
3. **`init` writes relationships + rules.** `init` currently scaffolds `[[types]]` only; add the standard `[[relationships]]` and `[[rules]]` blocks.
4. **`fix --config` migration.** Lenient config read, inject missing `[[relationships]]`/`[[rules]]`, strict-load error guides users to it.

## Open questions

None blocking. Sequencing note: story 2 is the heavy slice and should land before story 4 (migration must know the complete relationship set).

---

## Relations

**Implemented by** — 0/5 complete

- 🟢 [[STORY-125|STORY-125-strict-config-driven-document-types]] Strict config-driven document types
- 🟢 [[STORY-126|STORY-126-relationship-vocabulary-as-config]] Relationship vocabulary as config
- 🟢 [[STORY-127|STORY-127-init-writes-relationships-and-rules]] init writes relationships and rules
- 🟢 [[STORY-128|STORY-128-fix-config-migration]] fix --config migration
- 🟡 [[STORY-301|STORY-301-show-inverse-relations-on-a-document]] Show inverse relations on a document

**Related to**

- 🟢 [[ADR-010|ADR-010-relationship-types-as-validated-string-newtype-with-config-registry]] Relationship types as validated string newtype with config registry
- 🟢 [[ADR-011|ADR-011-strict-config-load-with-no-engine-baked-defaults]] Strict config load with no engine-baked defaults
- 🟢 [[ADR-012|ADR-012-config-migration-via-fix-config-with-lenient-read]] Config migration via fix --config with lenient read
- 🟢 [[RFC-043|RFC-043-fuzzy-search-across-cli-and-tui]] Fuzzy search across CLI and TUI
- ⚫ [[RFC-044|RFC-044-fast-linked-document-creation]] ~~Fast linked-document creation~~
- 🟢 [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] Config-driven agent skills and workflow
- 🟢 [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_010["ADR-010 Relationship types as validated string newtype with config registry"]
  ADR_011["ADR-011 Strict config load with no engine-baked defaults"]
  ADR_012["ADR-012 Config migration via fix --config with lenient read"]
  RFC_042["RFC-042 Unopinionated document types and relationships"]
  RFC_043["RFC-043 Fuzzy search across CLI and TUI"]
  RFC_044["RFC-044 Fast linked-document creation"]
  RFC_048["RFC-048 Config-driven agent skills and workflow"]
  RFC_067["RFC-067 Consolidated edge table for the document DAG"]
  STORY_125["STORY-125 Strict config-driven document types"]
  STORY_126["STORY-126 Relationship vocabulary as config"]
  STORY_127["STORY-127 init writes relationships and rules"]
  STORY_128["STORY-128 fix --config migration"]
  STORY_301["STORY-301 Show inverse relations on a document"]
  ADR_010 -->|related-to| RFC_042
  ADR_011 -->|related-to| RFC_042
  ADR_012 -->|related-to| RFC_042
  RFC_043 -->|related-to| RFC_042
  RFC_044 -->|related-to| RFC_042
  RFC_048 -->|related-to| RFC_042
  RFC_067 -->|related-to| RFC_042
  STORY_125 -->|implements| RFC_042
  STORY_126 -->|implements| RFC_042
  STORY_127 -->|implements| RFC_042
  STORY_128 -->|implements| RFC_042
  STORY_301 -->|implements| RFC_042
  style RFC_042 stroke-width:3px
```

</details>

<sub>Source: [docs/rfcs/RFC-042-unopinionated-document-types-and-relationships.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/rfcs/RFC-042-unopinionated-document-types-and-relationships.md) · mirror, do not edit here</sub>
