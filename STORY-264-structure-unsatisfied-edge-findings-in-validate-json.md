# STORY-264 — Structure unsatisfied-edge findings in validate --json

🟡 `draft` · [[story|Stories]] · 2026-09-02 · Jack Kaloger · edited 2026-09-03

> **Implements** [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG 🟢

As an agent assembling a boundary report, I want `validate --json` findings to carry the edge's structure, so that I read the edge name, the admitted types and the severity as fields instead of parsing a sentence.

## Acceptance criteria

- Given an unsatisfied edge, when `validate --json` reports it, then the finding carries `edge`, `from`, `to`, `via`, `severity` and the document id as separate fields alongside the rendered message.
- Given `/lazy`'s Stop-at-Type-Boundary, when this lands, then its prose reads the set from the finding and drops the instruction to cross-reference `config --json` for it.
- Given the human-readable output, when nothing else changes, then its wording is unchanged.

## Notes

Recorded by [[ITERATION-401|ITERATION-401-report-every-permitted-target-type-at-a-boundary]] and [[ITERATION-402|ITERATION-402-report-the-unsatisfied-edge-not-a-gate-that-no-longer-exists]]. The shipped workaround, "do not string-parse the finding, read `config --json` instead", is prose in `skills/lazy/SKILL.md` and stays wrong-shaped until this lands. `UnsatisfiedEdge` in `src/engine/validation.rs` already holds the fields; the JSON renderer flattens them.

---

## Relations

**Implements**

- 🟢 [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG

**Related to**

- 🟢 [[STORY-266|STORY-266-read-validation-findings-as-objects-in-validate-json]] Read validation findings as objects in validate --json

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_067["RFC-067 Consolidated edge table for the document DAG"]
  STORY_264["STORY-264 Structure unsatisfied-edge findings in validate --json"]
  STORY_266["STORY-266 Read validation findings as objects in validate --json"]
  STORY_264 -->|implements| RFC_067
  STORY_266 -->|related-to| STORY_264
  style STORY_264 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-264-structure-unsatisfied-edge-findings-in-validate-json.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/stories/STORY-264-structure-unsatisfied-edge-findings-in-validate-json.md) · mirror, do not edit here</sub>
