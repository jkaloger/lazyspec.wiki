# ADR-022 — Status-conditioned gates instead of a phase axis

⚫ `superseded` · [[adr|ADRs]] · 2026-06-21 · jkaloger · edited 2026-09-03
[[#status|Tag-status]] [[#gates|Tag-gates]] [[#workflow|Tag-workflow]] [[#config|Tag-config]]

> **Related to** [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] Config-driven agent skills and workflow 🟢

## Context

[[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] must let a planning phase settle before work moves into building: teams write planning docs (`spec`/`rfc`/`adr`), refine into intermediate docs (`feature`/`story`), and only then break a story into an `iteration`. The skills must not aggressively drive from planning into delivery.

Options for representing this: an explicit ordered `phase` axis with gated boundaries, a per-type `handoff` flag, or status-conditioned gates on the existing parent-child rules. A `phase` axis is a new first-class concept; the real handoff in practice is status-conditioned (you don't refine an RFC into stories until it is `ratified`).

## Decision

No phase/banding axis. The parent-child validation rule gains an optional `require_parent_status`: a child type is creatable only once its parent reaches a named status. `create <child>` refuses when the gate is unmet.

Non-aggression is structural from two facts together: the gate makes downstream creation ineligible until upstream approval, and the skill never auto-crosses a type boundary (spawning a child of a different type is always a human-initiated step; only within-doc progression flows automatically). Banding is implicit in the gates plus the existing DAG topology.

## Consequences

- No new axis to learn or maintain; gates reuse the parent-child rule and the status DAG ([[ADR-021|ADR-021-per-type-inline-status-dags]]/023).
- The planning→delivery handoff is enforced by config, not by prompt-begging the agent.
- A coarse "phase" view, if ever wanted for display, is derivable from topology + gates rather than stored.

Locked for [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]].

---

## Relations

**Related to**

- 🟢 [[ADR-030|ADR-030-document-dag-as-a-single-edge-table]] Document DAG as a single edge table
- 🟢 [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] Config-driven agent skills and workflow

**Superseded by**

- 🟢 [[ADR-033|ADR-033-status-conditioned-create-gating-is-abandoned-not-relocated]] Status-conditioned create gating is abandoned, not relocated

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_022["ADR-022 Status-conditioned gates instead of a phase axis"]
  ADR_030["ADR-030 Document DAG as a single edge table"]
  ADR_033["ADR-033 Status-conditioned create gating is abandoned, not relocated"]
  RFC_048["RFC-048 Config-driven agent skills and workflow"]
  ADR_022 -->|related-to| RFC_048
  ADR_030 -->|related-to| ADR_022
  ADR_033 -->|supersedes| ADR_022
  style ADR_022 stroke-width:3px
```

</details>

<sub>Source: [docs/adrs/ADR-022-status-conditioned-gates-instead-of-a-phase-axis.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/adrs/ADR-022-status-conditioned-gates-instead-of-a-phase-axis.md) · mirror, do not edit here</sub>
