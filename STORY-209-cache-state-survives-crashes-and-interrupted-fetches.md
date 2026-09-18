# STORY-209 — Cache state survives crashes and interrupted fetches

🟢 `complete` · [[story|Stories]] · 2026-07-16 · agent · edited 2026-07-17

> **Related to** [[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] Codebase health: high-priority solvable issues (2026-07-16) 🟡

## Value

As a user with github-issues or clickup-tasks backends, my local cache state survives crashes and interrupted fetches — no silent loss of freshness metadata or cached docs.

## Acceptance Criteria

- AC1: Given a corrupt (present but unparseable) `cache.lock`, when any cache operation runs, then it fails with a clear error and never persists a defaulted-empty lock; an absent file still yields a clean default. ([[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] C1)
- AC2: All sidecar persistence (`cache_lock`, `issue_map`, `task_map`, sync state, dispatch state) writes via one shared temp-file+rename atomic helper. ([[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] C5 mechanics)
- AC3: Given `fetch_all` fails partway (e.g. disk full), then the previously cached docs for that type remain intact — staging dir + swap or write-then-delete-stale. Applies to both `issue_cache` and `clickup_cache`. ([[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] C4)

## Out of scope

Advisory interprocess file locking (C5 lock half) — separate story if multi-process contention shows up in practice.

---

## Relations

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-297|ITERATION-297-crash-safe-sidecar-cache-persistence]] Crash-safe sidecar cache persistence

**Related to**

- 🟡 [[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] Codebase health: high-priority solvable issues (2026-07-16)

<details><summary>Graph</summary>

```mermaid
graph LR
  AUDIT_018["AUDIT-018 Codebase health: high-priority solvable issues (2026-07-16)"]
  ITERATION_297["ITERATION-297 Crash-safe sidecar cache persistence"]
  STORY_209["STORY-209 Cache state survives crashes and interrupted fetches"]
  STORY_209 -->|related-to| AUDIT_018
  ITERATION_297 -->|implements| STORY_209
  style STORY_209 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-209-cache-state-survives-crashes-and-interrupted-fetches.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/stories/STORY-209-cache-state-survives-crashes-and-interrupted-fetches.md) · mirror, do not edit here</sub>
