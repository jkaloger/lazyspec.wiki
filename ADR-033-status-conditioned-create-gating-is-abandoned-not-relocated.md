# ADR-033 — Status-conditioned create gating is abandoned, not relocated

🟢 `accepted` · [[adr|ADRs]] · 2026-08-31 · Jack Kaloger · edited 2026-09-03

> **Related to** [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG 🟢
>
> **Supersedes** [[ADR-022|ADR-022-status-conditioned-gates-instead-of-a-phase-axis]] ~~Status-conditioned gates instead of a phase axis~~ ⚫

## Context

[[ADR-022|ADR-022-status-conditioned-gates-instead-of-a-phase-axis]] chose status-conditioned gating over a phase axis and hung it on the parent-child rule as `require_parent_status`, with the explicit consequence that "`create <child>` refuses when the gate is unmet". [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] carried that forward onto the edge table as `require_to_status`, a per-target-type map, and [[STORY-255|STORY-255-gate-document-creation-on-the-target-s-status]] shipped it in `create`.

Implementation exposed what the gate actually is. `create` takes no target document -- `--parent` controls directory nesting only -- so the gate could only ask "does *any* document of that type sit at the required status?" On an empty project that is a hard wall with no escape hatch; on a project where one story has ever reached `accepted` it is permanently satisfied and never fires again. A one-time speed bump, not a workflow gate. [[STORY-255|STORY-255-gate-document-creation-on-the-target-s-status]]'s acceptance criteria ("create against a story at `draft` is refused") describe per-document targeting the command does not have.

The refusal also contradicted the rest of the same RFC. [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] §Design states "an edge absent from the table is a finding, never a refused command", and [[STORY-262|STORY-262-derive-agent-type-boundaries-from-the-edge-table]] already wanted the agent to *report* an unmet gate rather than propose a create that would fail. Dictum 1 puts the tool's job at producing, validating and serving structured markdown: validation reports findings, it does not police authoring.

## Decision

No lazyspec command refuses a create because of another document's status. `require_to_status` is removed from `EdgeDef`, the config schema and the README; the scalar `require_parent_status` gate in `create` is left to die with `[[rules]]` in [[STORY-259|STORY-259-retire-the-rules-table]] and gets no successor. Status-conditioned gating is abandoned, not relocated -- this supersedes [[ADR-022|ADR-022-status-conditioned-gates-instead-of-a-phase-axis]] rather than moving its carrier again. Edges describe the DAG and drive validation findings only.

## Consequences

Authoring is never blocked by the state of some other document, so a fresh project can write its first iteration without first dragging a story to `accepted`, and no `--force` escape hatch has to be invented. The edge table gains one coherent policy where it had two: every edge condition is a finding.

The planning-to-delivery handoff loses its config enforcement. [[ADR-022|ADR-022-status-conditioned-gates-instead-of-a-phase-axis]] rested non-aggression on two facts together -- the gate, and the skill never auto-crossing a type boundary. Only the second remains, so an agent that ignores its instructions can now author an iteration against a `draft` story and nothing stops it; the misordering surfaces in `validate` after the fact rather than at the moment of authoring. Teams that wanted the hard gate have no way to express it.

## Revisit when

- Agents are observed crossing the planning-to-delivery boundary in practice, and a `validate` finding after the fact proves too weak to correct it.
- `create` gains a real target argument, making a gate a check on one named document rather than an existence query across the project -- the defect that killed this one would no longer apply.

---

## Relations

**Related to**

- 🟢 [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG
- ⚫ [[STORY-255|STORY-255-gate-document-creation-on-the-target-s-status]] ~~Gate document creation on the target's status~~

**Superseded by**

- 🟣 [[ADR-036|ADR-036-structural-create-gate-supersedes-adr-033]] Structural create gate supersedes ADR-033

**Supersedes**

- ⚫ [[ADR-022|ADR-022-status-conditioned-gates-instead-of-a-phase-axis]] ~~Status-conditioned gates instead of a phase axis~~

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_022["ADR-022 Status-conditioned gates instead of a phase axis"]
  ADR_033["ADR-033 Status-conditioned create gating is abandoned, not relocated"]
  ADR_036["ADR-036 Structural create gate supersedes ADR-033"]
  RFC_067["RFC-067 Consolidated edge table for the document DAG"]
  STORY_255["STORY-255 Gate document creation on the target's status"]
  ADR_033 -->|related-to| RFC_067
  ADR_033 -->|supersedes| ADR_022
  ADR_036 -->|supersedes| ADR_033
  STORY_255 -->|related-to| ADR_033
  style ADR_033 stroke-width:3px
```

</details>

<sub>Source: [docs/adrs/ADR-033-status-conditioned-create-gating-is-abandoned-not-relocated.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/adrs/ADR-033-status-conditioned-create-gating-is-abandoned-not-relocated.md) · mirror, do not edit here</sub>
