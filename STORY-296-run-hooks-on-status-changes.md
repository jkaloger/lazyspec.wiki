# STORY-296 — Run hooks on status changes

🟢 `complete` · [[story|Stories]] · 2026-09-28 · Jack Kaloger · edited 2026-09-29

> **Implements** [[RFC-075|RFC-075-user-defined-hooks-external-commands-on-lazyspec-events]] User-defined hooks: external commands on lazyspec events 🔵

## Value

As a project maintainer, I add `pre-transition` hooks that can block a status change or update other documents as part of it, so a document can't reach a status until it meets my rules, and moving it can change related documents all at once, in any store.

## Acceptance Criteria

- AC1: `event = "pre-transition"` with optional `types`, `from` and `to` runs on a matching status change from `update --status` or the TUI. It receives the document being moved, `transition { from, to }`, and the documents of any `context_types`. Hooks run in the order they are declared.
- AC2: Any error finding blocks the move and stops the remaining hooks. The CLI exits non-zero with the findings (also in `--json`). The TUI shows the findings and leaves the status as it was. Warning findings are reported and the move still happens.
- AC3: `updates` entries (`id`, optional `part`, `hash`, `body`) are all checked (the document exists, its hash matches, the update targets body only) before any is saved, then saved together with the status through the `update --body` / `--part` engine path. Any failure saves nothing.
- AC4: `hook run <event> <id> [--dry-run] [--json]` is a CLI command that fires either event without changing status (for `pre-transition`, `from` and `to` are both the current status). `--dry-run` saves nothing.

## Out of scope

Creating documents from hooks. `post-*` events.

---

## Relations

**Implemented by** — 2/2 complete

- 🟢 [[ITERATION-447|ITERATION-447-rfc-075-hooks-follow-ups]] RFC-075 hooks follow-ups
- 🟢 [[ITERATION-448|ITERATION-448-rfc-075-review-work-fixes]] RFC-075 review-work fixes

**Implements**

- 🔵 [[RFC-075|RFC-075-user-defined-hooks-external-commands-on-lazyspec-events]] User-defined hooks: external commands on lazyspec events

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_447["ITERATION-447 RFC-075 hooks follow-ups"]
  ITERATION_448["ITERATION-448 RFC-075 review-work fixes"]
  RFC_075["RFC-075 User-defined hooks: external commands on lazyspec events"]
  STORY_296["STORY-296 Run hooks on status changes"]
  STORY_296 -->|implements| RFC_075
  ITERATION_447 -->|implements| STORY_296
  ITERATION_448 -->|implements| STORY_296
  style STORY_296 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-296-run-hooks-on-status-changes.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/stories/STORY-296-run-hooks-on-status-changes.md) · mirror, do not edit here</sub>
