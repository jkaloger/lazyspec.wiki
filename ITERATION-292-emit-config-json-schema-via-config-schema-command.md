# ITERATION-292 — Emit config JSON Schema via config schema command

🟢 `complete` · [[iteration|Iterations]] · 2026-07-10 · jkaloger · edited 2026-07-16

> **Implements** [[STORY-204|STORY-204-assert-clickup-custom-task-type-on-clickup-tasks-types]] Assert ClickUp custom task type on clickup-tasks types 🟢

## Objective

`lazyspec config schema` emit JSON Schema for `.lazyspec.toml`, derived from parse-path structs.

## Satisfies

[[STORY-204|STORY-204-assert-clickup-custom-task-type-on-clickup-tasks-types]] AC1–AC6.

## Context

- Story + ACs: [[STORY-204|STORY-204-assert-clickup-custom-task-type-on-clickup-tasks-types]]
- Design: [[RFC-058|RFC-058-toml-config-schema-for-llm-reference-and-lsp-autocomplete]] (schema source of truth = `RawConfig`, not `Config`)
- Conventions: docs/convention (layering principle 3, ecosystem norms principle 5)
- Touch: `Cargo.toml` (add `schemars` 1.x direct — already in lock via serde_with), `src/engine/config.rs` (`RawConfig` at 641 + nested types: `TypeDef`, `Lifecycle`, `Edge`, `RelationshipDef`, `ValidationRule`, `Severity`, `Traversal`, `NumberingStrategy`, `Authorship`, `AttrDef`, `AttrKind`, `StoreBackend`, `ReservedConfig`, store/ui/github/web/agents sub-structs), `src/cli/config.rs` (`ConfigCommand` enum), `src/main.rs` (dispatch ~454), `README.md` (config inspection section ~507)

## Tasks

1. Add `schemars = "1"` to Cargo.toml.
2. Derive `JsonSchema` on `RawConfig` + every type it references transitively. Serde attrs already correct — schemars honor them.
3. Doc comments on top-level `RawConfig` fields + all `TypeDef` fields (condense from README config sections) → schema `description`s.
4. Engine fn `config_schema() -> schemars::Schema` in `src/engine/config.rs`. `RawConfig` stay private.
5. CLI: `ConfigCommand::Schema` variant, print schema pretty JSON to stdout. Works without project. `--json` flag accepted, same output.
6. Tests: schema is valid JSON + has `properties.types`; repo's own `.lazyspec.toml` (toml→json) validates against schema (use `jsonschema` dev-dep or assert structural spot-checks: `shape` tag enum, `severity` enum values, kebab store names); invalid enum value fails.
7. README: document `config schema` under config inspection section.

## Out of scope

- CI release-asset publish + `init` writing `#:schema` header → follow-up story ([[RFC-058|RFC-058-toml-config-schema-for-llm-reference-and-lsp-autocomplete]] story 3)
- Doc comments beyond top-level + TypeDef (rest of structs best-effort, not gated)
- SchemaStore, runtime schema validation

## Verification

`cargo run -- config schema | jq .` succeed outside repo dir. Schema `$defs` contain `ValidationRule` variants keyed by `shape`. `cargo test` green, `cargo fmt --check`, `cargo clippy` clean.

---

## Relations

**Implements**

- 🟢 [[STORY-204|STORY-204-assert-clickup-custom-task-type-on-clickup-tasks-types]] Assert ClickUp custom task type on clickup-tasks types

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_292["ITERATION-292 Emit config JSON Schema via config schema command"]
  STORY_204["STORY-204 Assert ClickUp custom task type on clickup-tasks types"]
  ITERATION_292 -->|implements| STORY_204
  style ITERATION_292 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-292-emit-config-json-schema-via-config-schema-command.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/iterations/ITERATION-292-emit-config-json-schema-via-config-schema-command.md) · mirror, do not edit here</sub>
