# STORY-304 — Document that reviewed is not approval

🟡 `draft` · [[story|Stories]] · 2026-10-05 · Jack Kaloger · edited 2026-10-05

> **Implements** [[RFC-069|RFC-069-document-trust-and-staleness-signals]] Document trust and staleness signals 🟢

## Value

As a pack author, I want the README to say what `reviewed` means, so I do not read it as approval.

## Acceptance Criteria

- AC1: README states `reviewed` is the commit a document's content was last checked against. It is stamped on any status change ([[STORY-274|STORY-274-stamp-reviewed-when-i-move-a-document-s-status]]) and by `pin`.
- AC2: README states `reviewed` is not approval: a transition to any status stamps it, and approval is a status or relation the pack defines.
- AC3: README states there is no per-type opt-out today.

## Scope

### In Scope

- Docs only. The staleness paragraph is `README.md:61`; the stamp is `STORY-274`.

### Out of Scope

- Per-type opt-out of the stamp. Deferred until a second consumer needs it; indirection needs two uses.

---

## Relations

**Implements**

- 🟢 [[RFC-069|RFC-069-document-trust-and-staleness-signals]] Document trust and staleness signals

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_069["RFC-069 Document trust and staleness signals"]
  STORY_304["STORY-304 Document that reviewed is not approval"]
  STORY_304 -->|implements| RFC_069
  style STORY_304 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-304-document-that-reviewed-is-not-approval.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/stories/STORY-304-document-that-reviewed-is-not-approval.md) · mirror, do not edit here</sub>
