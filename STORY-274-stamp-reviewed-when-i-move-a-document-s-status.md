# STORY-274 — Stamp reviewed when I move a document's status

🟢 `complete` · [[story|Stories]] · 2026-09-08 · Jack Kaloger · edited 2026-09-08

> **Implements** [[RFC-069|RFC-069-document-trust-and-staleness-signals]] Document trust and staleness signals 🟢

As a document author who has just moved a document's status after checking it against the code, I want that transition to record the current commit in `reviewed`, so that the review I just did resets the staleness clock without a second command.

## Acceptance criteria

- Given a document at any status, when I run `update <id> --status <next>`, then `reviewed` is written with the current `HEAD` sha and the transition succeeds.
- Given a status change made from the TUI, the web status form, or the advance skill, when it completes, then `reviewed` is stamped the same way, because all of them route through `Store::update_status`.
- Given a `drift` type document reported `stale`, when I transition its status and re-run `validate`, then it no longer reports `stale`.
- Given a type with `status_authority` set and a status arriving through `fetch`, when the store is written, then `reviewed` is left unchanged.
- Given that same type, when a human runs `update <id> --status <next>` locally, then the board card moves and `reviewed` is stamped.
- Given a repository with no commits or a detached state where `HEAD` cannot be read, when I run `update <id> --status <next>`, then the transition still succeeds and `reviewed` is left unchanged.

## Notes

One engine hook, `Store::update_status`, covers the CLI, TUI, web and skill callers. A local transition is a human looking at the document against current code; a status synced from a project board is not. `pin <id>` ([[STORY-270|STORY-270-stamp-a-document-as-reviewed-against-current-code]]) remains the way to stamp without a transition.

---

## Relations

**Blocked by**

- 🟢 [[STORY-272|STORY-272-see-how-stale-a-document-is]] See how stale a document is

**Implemented by** — 2/2 complete

- 🟢 [[ITERATION-427|ITERATION-427-stamp-reviewed-on-a-local-status-transition]] Stamp reviewed on a local status transition
- 🟢 [[ITERATION-428|ITERATION-428-stamp-reviewed-on-a-board-bound-transition-never-on-a-fetch]] Stamp reviewed on a board-bound transition, never on a fetch

**Implements**

- 🟢 [[RFC-069|RFC-069-document-trust-and-staleness-signals]] Document trust and staleness signals

**Related to**

- 🟢 [[STORY-276|STORY-276-bound-the-cost-of-staleness-on-the-validation-path]] Bound the cost of staleness on the validation path

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_427["ITERATION-427 Stamp reviewed on a local status transition"]
  ITERATION_428["ITERATION-428 Stamp reviewed on a board-bound transition, never on a fetch"]
  RFC_069["RFC-069 Document trust and staleness signals"]
  STORY_272["STORY-272 See how stale a document is"]
  STORY_274["STORY-274 Stamp reviewed when I move a document's status"]
  STORY_276["STORY-276 Bound the cost of staleness on the validation path"]
  STORY_274 -->|implements| RFC_069
  ITERATION_427 -->|implements| STORY_274
  ITERATION_428 -->|implements| STORY_274
  STORY_272 -->|blocks| STORY_274
  STORY_276 -->|related-to| STORY_274
  style STORY_274 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-274-stamp-reviewed-when-i-move-a-document-s-status.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-274-stamp-reviewed-when-i-move-a-document-s-status.md) · mirror, do not edit here</sub>
