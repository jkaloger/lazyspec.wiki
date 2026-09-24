# STORY-263 — Declare edges from the configure-type write steps

🟡 `draft` · [[story|Stories]] · 2026-09-02 · Jack Kaloger · edited 2026-09-03

> **Implements** [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG 🟢

As a DAG designer running `/configure-type`, I want the skill's write steps to declare the new type's edges, so that a type it creates participates in the DAG instead of shipping with no edges.

## Acceptance criteria

- Given the interview, when the user names a type the new one points at, then the write steps emit a `config add-edge` call with `from`, `to`, `via` and `required` drawn from the answers.
- Given a type that points at nothing, when the interview ends, then the skill says so and writes no edge rather than inventing one.
- Given the verification checklist, when it runs, then it reads `edges` from `config --json` and confirms the declared rows are present.

## Notes

Recorded by [[ITERATION-400|ITERATION-400-describe-parent-type-as-containment-not-linkage]] and confirmed by the [[STORY-262|STORY-262-derive-agent-type-boundaries-from-the-edge-table]] review: `skills/configure-type/SKILL.md` tells the agent that a DAG constraint is a separate `[[edges]]` row and then never instructs it to write one. `config add-edge` exists since [[ITERATION-392|ITERATION-392-add-an-edge-from-the-config-cli]].

---

## Relations

**Implements**

- 🟢 [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_067["RFC-067 Consolidated edge table for the document DAG"]
  STORY_263["STORY-263 Declare edges from the configure-type write steps"]
  STORY_263 -->|implements| RFC_067
  style STORY_263 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-263-declare-edges-from-the-configure-type-write-steps.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/stories/STORY-263-declare-edges-from-the-configure-type-write-steps.md) · mirror, do not edit here</sub>
