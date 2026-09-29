# ITERATION-366 — Parse and expose the edge table

🟢 `complete` · [[iteration|Iterations]] · 2026-08-31 · Jack Kaloger · edited 2026-09-03

> **Implements** [[STORY-254|STORY-254-declare-an-edge-whose-target-may-be-any-of-several-types]] Declare an edge whose target may be any of several types 🟢
>
> **Blocks** [[ITERATION-367|ITERATION-367-enforce-edges-in-validate]] Enforce edges in validate 🟢

## Objective

`[[edges]]` rows parse into an `EdgeDef`, are rejected at load when they name an unknown type or relationship, and appear in `config --json` and the emitted JSON schema.

## Satisfies

[[STORY-254|STORY-254-declare-an-edge-whose-target-may-be-any-of-several-types]] AC4, AC5, AC6. AC1, AC2, AC3, AC7 deferred — see Out of scope.

## Context

- Story + ACs: [[STORY-254|STORY-254-declare-an-edge-whose-target-may-be-any-of-several-types]]
- Table shape and field semantics: [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] §Interface sketch, §Design
- Conventions: `lazyspec convention` — dictum 2 (`--json` is not optional), dictum 3 (engine owns the type, CLI only formats), dictum 6 (no indirection before a second use)
- Touch:
  - `src/engine/config.rs` — `EdgeDef` beside `ValidationRule` (L27-47); `Config.edges` (L638); the raw loader struct (L808-811); strict-load checks (L1082-1190); the schema assertion (L1469-1487)
  - `src/cli/config.rs` — `--json` already serialises `Config`; confirm edges land and cover it

## Tasks

1. Test-first: `to = "story"` (scalar) and `to = ["story"]` (list) deserialise identically.
2. Add `EdgeDef` with `name`, `from: String`, `to: Vec<String>` (scalar-or-list serde), `via: String`, `required: Option<Severity>`. Concrete `String`/`Vec<String>` fields, **not** the RFC's `TypeSelector`/`RelSelector` enums — those exist to carry `"*"`, which arrives in [[STORY-256|STORY-256-wildcard-edge-endpoints-for-a-short-starter-config]]. Per dictum 6, introduce them at that second use.
3. Add `edges: Vec<EdgeDef>` to `Config` and the raw loader struct, defaulting empty so every config that predates the table still loads.
4. Test-first: an edge naming an unknown type or unknown relationship fails load with a message carrying both the unknown identifier and the offending edge's `name`. Then implement it in the strict-load path alongside the existing type/relationship checks.
5. Test: `config --json` carries declared edges with every field populated, and extend the existing JSON-schema assertion to cover `EdgeDef`.

## Out of scope

- The validation checker that enforces an edge (AC1, AC2, AC3) and rules/edges coexistence (AC7) → next iteration on [[STORY-254|STORY-254-declare-an-edge-whose-target-may-be-any-of-several-types]].
- `traversal` on the edge → [[STORY-257|STORY-257-walk-the-document-dag-from-the-edge-table]].
- `require_to_status` → [[STORY-255|STORY-255-gate-document-creation-on-the-target-s-status]].
- `"*"` endpoints, the selector enums, and rejecting `required` on a wildcard `from` → [[STORY-256|STORY-256-wildcard-edge-endpoints-for-a-short-starter-config]].
- `fix --config` migration → [[STORY-258|STORY-258-migrate-an-existing-config-to-the-edge-table]]. Retiring `[[rules]]` → [[STORY-259|STORY-259-retire-the-rules-table]]. Editors → [[STORY-260|STORY-260-edit-edges-in-the-tui-settings-panel]], [[STORY-261|STORY-261-edit-edges-from-the-config-cli-and-init]].

## Principles / conventions

`lazyspec convention` and the dictums it lists. Test-driven per the project's testing convention.

## Verification

`cargo run -- config --json | jq .edges` returns `[]` on this repo (which declares no edges yet), not `null` and not an error.

---

## Relations

**Blocks**

- 🟢 [[ITERATION-367|ITERATION-367-enforce-edges-in-validate]] Enforce edges in validate

**Implements**

- 🟢 [[STORY-254|STORY-254-declare-an-edge-whose-target-may-be-any-of-several-types]] Declare an edge whose target may be any of several types

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_366["ITERATION-366 Parse and expose the edge table"]
  ITERATION_367["ITERATION-367 Enforce edges in validate"]
  STORY_254["STORY-254 Declare an edge whose target may be any of several types"]
  ITERATION_366 -->|implements| STORY_254
  ITERATION_366 -->|blocks| ITERATION_367
  style ITERATION_366 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-366-parse-and-expose-the-edge-table.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/iterations/ITERATION-366-parse-and-expose-the-edge-table.md) · mirror, do not edit here</sub>
