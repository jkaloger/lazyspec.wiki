# ADR-020 — Authorship is a ceiling on AI autonomy

🟢 `accepted` · [[adr|ADRs]] · 2026-06-21 · jkaloger · edited 2026-06-23
[[#skills|Tag-skills]] [[#authorship|Tag-authorship]] [[#config|Tag-config]]

> **Related to** [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] Config-driven agent skills and workflow 🟢

## Context

[[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] distinguishes human-written, AI-assisted, and AI-generated document types. A team needs "this type is human-written" to be an enforced property, not a hint an agent can talk itself past, while still letting a human choose a more manual mode on any type.

Authoring is three verbs, monotone in AI autonomy: `scaffold < co-write < generate`. The open question was whether the type's `authorship` field is a default (overridable upward), a lock (one permitted verb), or a ceiling.

## Decision

`authorship` is a ceiling on AI autonomy. The field names the maximum verb: `human` = scaffold only, `assisted` = up to co-write, `generated` = up to generate. A verb at or below the ceiling is always allowed; a verb above it is refused. A human can always drop to a more manual mode, never escalate past the configured ceiling.

Enforcement is ceiling-in-data: the ceiling is reported in `config --json` and honored by the skill, with a `validate` rule as a detective backstop. The binary cannot prevent over-ceiling authoring at the point of writing, because prose bodies are produced by file edits, not a CLI mutation.

## Consequences

- "Human-authored doc type" is a guarantee at the sanctioned path (the skill refuses, validate flags violations), matching the existing honor-system trust model for "don't edit files directly".
- The monotone ordering keeps the model simple: one field, three values, a total order.
- Not preventive against an agent that ignores the tooling. Accepted; same trust boundary as the rest of the skill rules.

Locked for [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]].

---

## Relations

**Related to**

- 🟢 [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] Config-driven agent skills and workflow

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_020["ADR-020 Authorship is a ceiling on AI autonomy"]
  RFC_048["RFC-048 Config-driven agent skills and workflow"]
  ADR_020 -->|related-to| RFC_048
  style ADR_020 stroke-width:3px
```

</details>

<sub>Source: [docs/adrs/ADR-020-authorship-is-a-ceiling-on-ai-autonomy.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/adrs/ADR-020-authorship-is-a-ceiling-on-ai-autonomy.md) · mirror, do not edit here</sub>
