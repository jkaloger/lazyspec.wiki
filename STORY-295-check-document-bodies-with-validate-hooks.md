# STORY-295 — Check document bodies with validate hooks

🟢 `complete` · [[story|Stories]] · 2026-09-28 · Jack Kaloger · edited 2026-09-29

> **Implements** [[RFC-075|RFC-075-user-defined-hooks-external-commands-on-lazyspec-events]] User-defined hooks: external commands on lazyspec events 🔵

## Value

As a project maintainer, I add a `validate` hook to `.lazyspec.toml` and see its findings wherever lazyspec shows validation, so I can check my own rules for document bodies without changing lazyspec. Someone who clones the repo runs none of it until they trust it.

## Acceptance Criteria

- AC1: A `[[hooks]]` entry with `event = "validate"`, `run` (an argv array) and optional `types` runs once per validate, with every matching document as JSON on stdin (the `show --json` shape, including parts and a content hash).
- AC2: The hook's `findings` (`id`, `part`, `line`, `severity`, `message`) appear in `validate`, `status`, the TUI, in human and `--json` output, looking the same as built-in findings and naming the hook.
- AC3: A non-zero exit, invalid JSON, a timeout (30s default, `timeout` per hook) or any `updates` in the output becomes one error finding naming the hook, including its stderr.
- AC4: Until the hooks are trusted, every hook is skipped and one warning names `hook trust`. `hook trust` records a hash of the `[[hooks]]` table and of each in-repo `run` target, in user-local state outside the repo. Editing either one makes the hooks untrusted again.
- AC5: `hook list [--json]` shows each hook's name, event, scope and trust state. `--no-hooks` skips all hooks.
- AC6: The TUI's quick validation refresh shows the hook findings from the last full pass and spawns no hook processes. A full validate refreshes them.

## Out of scope

Transitions ([[STORY-296|STORY-296-run-hooks-on-status-changes]]). Packs ([[STORY-297|STORY-297-ship-hooks-in-a-workflow-pack]]). Per-user trust scope.

---

## Relations

**Implements**

- 🔵 [[RFC-075|RFC-075-user-defined-hooks-external-commands-on-lazyspec-events]] User-defined hooks: external commands on lazyspec events

**Related to**

- 🟢 [[ITERATION-447|ITERATION-447-rfc-075-hooks-follow-ups]] RFC-075 hooks follow-ups

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_447["ITERATION-447 RFC-075 hooks follow-ups"]
  RFC_075["RFC-075 User-defined hooks: external commands on lazyspec events"]
  STORY_295["STORY-295 Check document bodies with validate hooks"]
  STORY_295 -->|implements| RFC_075
  ITERATION_447 -->|related-to| STORY_295
  style STORY_295 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-295-check-document-bodies-with-validate-hooks.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/stories/STORY-295-check-document-bodies-with-validate-hooks.md) · mirror, do not edit here</sub>
