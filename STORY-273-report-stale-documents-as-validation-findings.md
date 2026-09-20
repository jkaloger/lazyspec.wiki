# STORY-273 — Report stale documents as validation findings

🟢 `complete` · [[story|Stories]] · 2026-09-08 · Jack Kaloger · edited 2026-09-08

> **Implements** [[RFC-069|RFC-069-document-trust-and-staleness-signals]] Document trust and staleness signals 🟢

As a maintainer keeping documentation honest, I want `validate` to report every stale document as a finding, so that documentation rot is a list I can work down in CI rather than something I only notice when a document misleads me.

## Acceptance criteria

- Given documents whose bands are `fresh`, `aging` and `stale`, when I run `validate --json`, then exactly the `stale` one produces a finding with `rule: "stale"` and its computed staleness as fields.
- Given `[staleness] finding = "error"`, when I run `validate`, then the finding is an error and the exit code is non-zero; given `finding = "warning"`, then it is a warning and the exit code is zero.
- Given `[staleness]` with no `finding` key, when I run `validate`, then the finding is a warning (the default).
- Given `[staleness] finding` omitted by setting it off, when I run `validate`, then no `stale` findings are emitted and no staleness computation runs.
- Given a stale document, when I open the TUI validation panel or the web validation view, then the finding appears there with its message, carried by the existing object finding shape with no per-surface special casing.
- Given a project with no stale documents, when I run `validate --json`, then no `stale` finding appears.

## Notes

Adds `ValidationIssue::Stale { path, staleness }` and the `[staleness].finding` severity knob, consuming `compute` from the skeleton slice. Serialises through the object finding shape landed by [[STORY-266|STORY-266-read-validation-findings-as-objects-in-validate-json]], so the CLI, TUI validation panel and web validation view carry it without further change.

---

## Relations

**Blocked by**

- 🟢 [[STORY-272|STORY-272-see-how-stale-a-document-is]] See how stale a document is

**Implemented by** — 2/2 complete

- 🟢 [[ITERATION-425|ITERATION-425-emit-the-stale-validation-finding]] Emit the stale validation finding
- 🟢 [[ITERATION-426|ITERATION-426-carry-stale-findings-to-validate-s-surfaces]] Carry stale findings to validate's surfaces

**Implements**

- 🟢 [[RFC-069|RFC-069-document-trust-and-staleness-signals]] Document trust and staleness signals

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_425["ITERATION-425 Emit the stale validation finding"]
  ITERATION_426["ITERATION-426 Carry stale findings to validate's surfaces"]
  RFC_069["RFC-069 Document trust and staleness signals"]
  STORY_272["STORY-272 See how stale a document is"]
  STORY_273["STORY-273 Report stale documents as validation findings"]
  STORY_273 -->|implements| RFC_069
  ITERATION_425 -->|implements| STORY_273
  ITERATION_426 -->|implements| STORY_273
  STORY_272 -->|blocks| STORY_273
  style STORY_273 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-273-report-stale-documents-as-validation-findings.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/stories/STORY-273-report-stale-documents-as-validation-findings.md) · mirror, do not edit here</sub>
