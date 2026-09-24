# ADR-019 — Binary owns data, skill owns prose

🟢 `accepted` · [[adr|ADRs]] · 2026-06-21 · jkaloger · edited 2026-06-23
[[#skills|Tag-skills]] [[#cli|Tag-cli]] [[#architecture|Tag-architecture]]

> **Related to** [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] Config-driven agent skills and workflow 🟢

## Context

Config-driven workflow skills ([[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]]) need two things to drive spec-driven development over an arbitrary DAG: the structural facts (what types exist, their relations, statuses, gates, intent) and the authoring methodology (how to write each type well, how to run the build loop). The facts are derivable from config; the methodology is prose that iterates often and cannot be derived.

Three altitudes were considered for where the routing/guidance logic lives: a binary command that emits ready-to-act guidance (prose in Rust), skills that hold everything (logic re-authored per agent runtime), or a split.

## Decision

The binary owns data; the skill owns prose. The binary serves config and document state as JSON (`config --json`, plus existing `status`/`context --json`) and enforces config invariants on the existing mutation commands. It does **not** decide what verb to run next. The skill reads that data, computes eligibility/ceiling/gate state, and applies authoring methodology held in markdown.

For v1 there is no routing/eligibility "brain" command (`next`/`guide`). The derivation lives in skill prose.

## Consequences

- The data layer is identical across runtimes and testable in Rust; prose stays fast to iterate.
- Eligibility/ceiling/gate derivation in prose is untestable and is the one real per-runtime drift vector. Mitigated because the skill prose is single-sourced portable markdown (skill ≈ AGENTS.md).
- Escape valve: if prose eligibility proves fragile, promote a `next`/`guide` command into the binary. The data contract already exists, so promotion is additive.

Locked for [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]].

---

## Relations

**Related to**

- 🟢 [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] Config-driven agent skills and workflow

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_019["ADR-019 Binary owns data, skill owns prose"]
  RFC_048["RFC-048 Config-driven agent skills and workflow"]
  ADR_019 -->|related-to| RFC_048
  style ADR_019 stroke-width:3px
```

</details>

<sub>Source: [docs/adrs/ADR-019-binary-owns-data-skill-owns-prose.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/adrs/ADR-019-binary-owns-data-skill-owns-prose.md) · mirror, do not edit here</sub>
