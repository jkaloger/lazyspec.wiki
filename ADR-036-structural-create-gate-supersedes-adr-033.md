# ADR-036 — Structural create gate supersedes ADR-033

🟣 `review` · [[adr|ADRs]] · 2026-09-07 · Jack Kaloger · edited 2026-09-07

> **Supersedes** [[ADR-033|ADR-033-status-conditioned-create-gating-is-abandoned-not-relocated]] Status-conditioned create gating is abandoned, not relocated 🟢
>
> **Related to** [[RFC-071|RFC-071-mechanical-agent-conformance]] Mechanical agent conformance 🟣

## Context

[[ADR-033|ADR-033-status-conditioned-create-gating-is-abandoned-not-relocated]] removed `require_to_status` and let `require_parent_status` die: no `create` refuses because of another document's status. Its consequence was explicit: an agent that ignores its instructions can author an iteration against a `draft` story and nothing stops it. It named two revisit triggers: agents observed crossing the boundary with the after-the-fact finding proving too weak, and `create` gaining a real target argument so a gate checks one named document rather than an existence query across the project.

The second trigger is the one this decision satisfies. `create --parent <id>` exists today, but on the filesystem store it means directory placement (a subdir child, promoting a flat parent) plus a same-store check, and writes no frontmatter relation. On github-issues it creates a native sub-issue. The link that satisfies the edge is a second command, and it is the command agents forget: the dogfood repo carries 30 `iterations-need-stories` errors, nearly all from before the verb skills, and the after-the-fact finding has cleared none of them.

The failure [[ADR-033|ADR-033-status-conditioned-create-gating-is-abandoned-not-relocated]] left open is not "wrong status on the parent". It is "no parent named".

## Decision

`create <type>` refuses when the type sits on the `from` side of a chain edge whose `required` is `error` and neither `--parent <id>` nor `--orphan` is given. The refusal names the edge, its `via`, and the candidate parent types.

`--parent <id>` writes the relation at create time: the parent's type selects the matching edge when the child type has several, and the first entry of that edge's `via` is the relation written. Existing `--parent` placement and same-store behaviour are unchanged.

`--orphan` creates without a parent and without a link. The unsatisfied edge remains a `validate` error, as today.

No status is read. The gate is structural: it asks whether a parent was named, not what state it is in. [[ADR-033|ADR-033-status-conditioned-create-gating-is-abandoned-not-relocated]]'s reasoning against status conditions stands untouched.

## Consequences

An agent cannot create an unlinked delivery document by omission. It can only do so by typing `--orphan`, which is a decision the human can see in the transcript and the reviewer can grep for.

A fresh project still writes its first iteration without a story: `--orphan` is the escape hatch [[ADR-033|ADR-033-status-conditioned-create-gating-is-abandoned-not-relocated]] wanted to avoid inventing, but it gates omission rather than state, so it costs one flag and no coordination.

Edges with `required = "warning"` gate nothing. `stories-need-rfcs` stays advisory.

`--parent` now carries two meanings on the filesystem store, placement and relation. They were always meant to travel together; the relation was the missing half.

## Revisit when

- `--orphan` appears in transcripts at a rate that says the gate is friction rather than a check.
- A store backend cannot write the relation at create time, so the gate would refuse what the store cannot then satisfy.

---

## Relations

**Related to**

- 🟣 [[RFC-071|RFC-071-mechanical-agent-conformance]] Mechanical agent conformance
- 🟡 [[STORY-289|STORY-289-require-a-parent-when-creating-a-document-that-needs-one]] Require a parent when creating a document that needs one

**Supersedes**

- 🟢 [[ADR-033|ADR-033-status-conditioned-create-gating-is-abandoned-not-relocated]] Status-conditioned create gating is abandoned, not relocated

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_033["ADR-033 Status-conditioned create gating is abandoned, not relocated"]
  ADR_036["ADR-036 Structural create gate supersedes ADR-033"]
  RFC_071["RFC-071 Mechanical agent conformance"]
  STORY_289["STORY-289 Require a parent when creating a document that needs one"]
  ADR_036 -->|supersedes| ADR_033
  ADR_036 -->|related-to| RFC_071
  STORY_289 -->|related-to| ADR_036
  style ADR_036 stroke-width:3px
```

</details>

<sub>Source: [docs/adrs/ADR-036-structural-create-gate-supersedes-adr-033.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/adrs/ADR-036-structural-create-gate-supersedes-adr-033.md) · mirror, do not edit here</sub>
