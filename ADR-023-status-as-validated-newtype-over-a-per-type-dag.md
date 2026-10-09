# ADR-023 — Status as validated newtype over a per-type DAG

🟢 `accepted` · [[adr|ADRs]] · 2026-06-21 · jkaloger · edited 2026-06-23
[[#status|Tag-status]] [[#config|Tag-config]] [[#types|Tag-types]]

> **Related to** [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] Config-driven agent skills and workflow 🟢

## Context

Status is the one closed axis in lazyspec: a fixed 7-variant enum (`> [unresolved: src/engine/document.rs#Status`)] with no transition model. Types are open ([[RFC-042|RFC-042-unopinionated-document-types-and-relationships]]) and relations are a validated string newtype with a config registry ([[ADR-010|ADR-010-relationship-types-as-validated-string-newtype-with-config-registry]]). Once [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] makes status carry workflow weight (gating, the `advance` verb), the closed enum forces lazyspec's vocabulary (`accepted`, `in-progress`) onto every user and leaves the binary unable to validate transitions or name the sensible next status.

## Decision

Status becomes a validated string newtype, mirroring the [[ADR-010|ADR-010-relationship-types-as-validated-string-newtype-with-config-registry]] pattern used for `RelationType`. A document's status is validated against its owning type's lifecycle `states` ([[ADR-021|ADR-021-per-type-inline-status-dags]]). Transitions are the lifecycle's declared `edges`: `update --status` rejects any move not on an edge.

The current 7 statuses become the starter config's default lifecycle. `fix --config` injects that default DAG into pre-existing configs as the migration path.

## Consequences

- Status vocabulary and transitions are user-defined, consistent with the open type and relation models.
- "Unconstrained any→any" becomes "transitions are the edges you declared", yielding transition validation for free.
- Touches every site that constructs or matches the `Status` enum (serialize/parse/display, TUI filters, list filtering). Scoped into [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] Story 1.
- Migration is mechanical via `fix --config`; existing documents keep their current status values, which are present in the default lifecycle.

Locked for [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]]. Extends [[ADR-010|ADR-010-relationship-types-as-validated-string-newtype-with-config-registry]]; pairs with [[ADR-021|ADR-021-per-type-inline-status-dags]].

---

## Relations

**Related to**

- 🟢 [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] Config-driven agent skills and workflow

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_023["ADR-023 Status as validated newtype over a per-type DAG"]
  RFC_048["RFC-048 Config-driven agent skills and workflow"]
  ADR_023 -->|related-to| RFC_048
  style ADR_023 stroke-width:3px
```

</details>

<sub>Source: [docs/adrs/ADR-023-status-as-validated-newtype-over-a-per-type-dag.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/adrs/ADR-023-status-as-validated-newtype-over-a-per-type-dag.md) · mirror, do not edit here</sub>
