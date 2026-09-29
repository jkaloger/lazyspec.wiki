# STORY-289 — Require a parent when creating a document that needs one

🟡 `draft` · [[story|Stories]] · 2026-09-12 · Jack Kaloger · edited 2026-09-14

> **Implements** [[RFC-071|RFC-071-mechanical-agent-conformance]] Mechanical agent conformance 🟣
>
> **Related to** [[ADR-036|ADR-036-structural-create-gate-supersedes-adr-033]] Structural create gate supersedes ADR-033 🟣

## Context

As a human whose repo carries 30 orphaned iterations, I want `create` to refuse a document that needs a parent unless I name one or opt out, so that the link happens at creation instead of never.

[[ADR-033|ADR-033-status-conditioned-create-gating-is-abandoned-not-relocated]] said an after-the-fact finding would clear none of them, and it has cleared none of them — 19 predate the verb skills, one arrived since. [[ADR-036|ADR-036-structural-create-gate-supersedes-adr-033]] supersedes it with a structural gate.

## Acceptance Criteria

- **Given** a type on the `from` side of a required chain edge, **when** I run `create` without `--parent` or `--orphan`, **then** it refuses and names both flags.
- **Given** `--parent <ID>`, **then** the document is created and the chain link is written in the same operation.
- **Given** a `--parent` of the wrong type for the edge, **then** it refuses and names the expected type.
- **Given** `--orphan`, **then** the document is created unlinked and the existing validation finding still reports it.
- **Given** a type on no required chain edge, **then** `create` is unchanged.

## Scope

### In Scope

- The gate in `create`, `--orphan`, the `--parent` link write, the refusal messages.

### Out of Scope

- Status-conditioned gating. [[ADR-033|ADR-033-status-conditioned-create-gating-is-abandoned-not-relocated]] stands on that point; this gate is structural only.
- Retrofitting the 30 existing orphans.

---

## Relations

**Implements**

- 🟣 [[RFC-071|RFC-071-mechanical-agent-conformance]] Mechanical agent conformance

**Related to**

- 🟣 [[ADR-036|ADR-036-structural-create-gate-supersedes-adr-033]] Structural create gate supersedes ADR-033

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_036["ADR-036 Structural create gate supersedes ADR-033"]
  RFC_071["RFC-071 Mechanical agent conformance"]
  STORY_289["STORY-289 Require a parent when creating a document that needs one"]
  STORY_289 -->|implements| RFC_071
  STORY_289 -->|related-to| ADR_036
  style STORY_289 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-289-require-a-parent-when-creating-a-document-that-needs-one.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/stories/STORY-289-require-a-parent-when-creating-a-document-that-needs-one.md) · mirror, do not edit here</sub>
