# STORY-199 — Write through create, update and advance to ClickUp

🟢 `complete` · [[story|Stories]] · 2026-07-05 · unknown · edited 2026-07-10

> **Implements** [[RFC-056|RFC-056-clickup-store]] ClickUp store 🟢

As a developer, I want create/update/advance on a ClickUp-backed doc to write through to the ClickUp task, so lazyspec is a full read-write client in the same class as `ticket` (not read-only).

Implements [[RFC-056|RFC-056-clickup-store]] (ClickUp store). Journey step: act + manage. Depends on the read-skeleton story (registry + cache + TaskMap must exist first).

## Acceptance criteria

- Given a type bound to a ClickUp List, when I run `lazyspec create`, then a new ClickUp task is created via the ClickUp API and mirrored to the local cache.
- Given an existing ClickUp-backed doc, when I run `update` (body or attributes), then the ClickUp task is edited via the API, and `priority`/`estimate`/`due` round-trip to ClickUp's native fields.
- Given `advance`, when I move the doc's status, then the raw ClickUp status string is pushed to ClickUp; lazyspec does not duplicate ClickUp's transition gating (ClickUp enforces its own rules).
- Given a locally stale doc, when a write races an external ClickUp change, then the write is rejected via optimistic-lock on `TaskMap.updated_at`.
- Given a ClickUp-backed doc, when I delete it, then the ClickUp task is archived (`archived: true`), never hard-deleted, and the doc drops from the local cache on next sync.

## Enabler acceptance criteria (folded from [[RFC-056|RFC-056-clickup-store]] story 0)

- Given the write path, then it dispatches through the non-generic store registry introduced by the read-skeleton story; no new generic type param is added to `dispatch_for_type`.

## Non-functional

- Errors classified by real `reqwest::Error` variants and HTTP status codes, not stderr-substring scraping.

---

## Relations

**Implemented by** — 6/6 complete

- 🟢 [[ITERATION-270|ITERATION-270-clickup-write-through-create]] ClickUp write-through: create
- 🟢 [[ITERATION-271|ITERATION-271-clickup-write-through-update-native-field-round-trip]] ClickUp write-through: update + native field round-trip
- 🟢 [[ITERATION-272|ITERATION-272-clickup-write-through-advance-status-push]] ClickUp write-through: advance status push
- 🟢 [[ITERATION-273|ITERATION-273-clickup-write-through-optimistic-lock-on-taskmap-updated-at]] ClickUp write-through: optimistic-lock on TaskMap.updated_at
- 🟢 [[ITERATION-279|ITERATION-279-clickup-write-through-delete-archives-task]] ClickUp write-through: delete archives task
- 🟢 [[ITERATION-282|ITERATION-282-tui-editor-save-pushes-clickup-task-body]] tui editor save pushes clickup task body

**Implements**

- 🟢 [[RFC-056|RFC-056-clickup-store]] ClickUp store

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_270["ITERATION-270 ClickUp write-through: create"]
  ITERATION_271["ITERATION-271 ClickUp write-through: update + native field round-trip"]
  ITERATION_272["ITERATION-272 ClickUp write-through: advance status push"]
  ITERATION_273["ITERATION-273 ClickUp write-through: optimistic-lock on TaskMap.updated_at"]
  ITERATION_279["ITERATION-279 ClickUp write-through: delete archives task"]
  ITERATION_282["ITERATION-282 tui editor save pushes clickup task body"]
  RFC_056["RFC-056 ClickUp store"]
  STORY_199["STORY-199 Write through create, update and advance to ClickUp"]
  STORY_199 -->|implements| RFC_056
  ITERATION_270 -->|implements| STORY_199
  ITERATION_271 -->|implements| STORY_199
  ITERATION_272 -->|implements| STORY_199
  ITERATION_273 -->|implements| STORY_199
  ITERATION_279 -->|implements| STORY_199
  ITERATION_282 -->|implements| STORY_199
  style STORY_199 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-199-write-through-create-update-and-advance-to-clickup.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/stories/STORY-199-write-through-create-update-and-advance-to-clickup.md) · mirror, do not edit here</sub>
