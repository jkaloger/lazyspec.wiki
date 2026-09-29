# STORY-262 — Derive agent type boundaries from the edge table

🟢 `complete` · [[story|Stories]] · 2026-08-29 · Jack Kaloger · edited 2026-09-03

> **Implements** [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG 🟢

As an agent following the lazyspec workflow, I want type boundaries from one source, so that I stop deriving them from the union of two mechanisms that can disagree.

The `/lazy` and `/execute` skills currently instruct agents to read boundaries from `parent_type` edges *and* parent-child rules, taking the union, with explicit warnings that a config may encode the DAG entirely in one or the other. With the edge table that instruction collapses.

## Acceptance criteria

- Given the `/lazy` skill prose, when this story lands, then boundary derivation reads the edge table, and the union-of-two-sources instruction is gone.
- Given the `/execute` skill prose, when this story lands, then the same holds.
- Given `parent_type`, when the prose describes it, then it is described as containment — shared store backend and directory nesting — and explicitly not as a linkage constraint.
- Given an edge with a set-valued `to`, when an agent reports a boundary crossing, then it names every permitted target type, so the human is offered the real choice rather than one arbitrary member.
- Given a required edge with nothing satisfying it, when the agent reaches that boundary, then it reports the unsatisfied edge at the severity `required` gave it, and never as a status a parent must reach before a `create` is permitted.

## Notes

Depends on [[STORY-257|STORY-257-walk-the-document-dag-from-the-edge-table]]: the prose should describe traversal as it actually behaves once edges own it.

The set-valued reporting criterion matters most. An agent that says "create a story" when a spike or bug would do is the same failure as a validation message that names one permitted type out of three.

The last criterion was written as "given a gated edge, when the gate is unmet, then the agent reports the gate rather than proposing a `create` that will be refused". No such edge exists: [[ADR-033|ADR-033-status-conditioned-create-gating-is-abandoned-not-relocated]] abandoned status-conditioned create gating outright and [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] §Design gives the edge table one policy — a row is satisfied or unsatisfied, and every unsatisfied row is a validation finding, not a refusal. [[ITERATION-402|ITERATION-402-report-the-unsatisfied-edge-not-a-gate-that-no-longer-exists]] amended the criterion to name what the binary actually reports. The behaviour it asks for is unchanged; only its premise is.

---

## Relations

**Blocked by**

- 🟢 [[STORY-257|STORY-257-walk-the-document-dag-from-the-edge-table]] Walk the document DAG from the edge table

**Implemented by** — 5/5 complete

- 🟢 [[ITERATION-398|ITERATION-398-derive-type-boundaries-in-lazy-from-the-edge-table]] Derive type boundaries in /lazy from the edge table
- 🟢 [[ITERATION-399|ITERATION-399-retire-the-union-instruction-from-the-standing-skill-rules]] Retire the union instruction from the standing skill rules
- 🟢 [[ITERATION-400|ITERATION-400-describe-parent-type-as-containment-not-linkage]] Describe parent_type as containment, not linkage
- 🟢 [[ITERATION-401|ITERATION-401-report-every-permitted-target-type-at-a-boundary]] Report every permitted target type at a boundary
- 🟢 [[ITERATION-402|ITERATION-402-report-the-unsatisfied-edge-not-a-gate-that-no-longer-exists]] Report the unsatisfied edge, not a gate that no longer exists

**Implements**

- 🟢 [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_398["ITERATION-398 Derive type boundaries in /lazy from the edge table"]
  ITERATION_399["ITERATION-399 Retire the union instruction from the standing skill rules"]
  ITERATION_400["ITERATION-400 Describe parent_type as containment, not linkage"]
  ITERATION_401["ITERATION-401 Report every permitted target type at a boundary"]
  ITERATION_402["ITERATION-402 Report the unsatisfied edge, not a gate that no longer exists"]
  RFC_067["RFC-067 Consolidated edge table for the document DAG"]
  STORY_257["STORY-257 Walk the document DAG from the edge table"]
  STORY_262["STORY-262 Derive agent type boundaries from the edge table"]
  STORY_262 -->|implements| RFC_067
  ITERATION_398 -->|implements| STORY_262
  ITERATION_399 -->|implements| STORY_262
  ITERATION_400 -->|implements| STORY_262
  ITERATION_401 -->|implements| STORY_262
  ITERATION_402 -->|implements| STORY_262
  STORY_257 -->|blocks| STORY_262
  style STORY_262 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-262-derive-agent-type-boundaries-from-the-edge-table.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/stories/STORY-262-derive-agent-type-boundaries-from-the-edge-table.md) · mirror, do not edit here</sub>
