# STORY-208 — Remove the lease subsystem

🟢 `complete` · [[story|Stories]] · 2026-07-16 · agent · edited 2026-07-17

> **Implements** [[RFC-061|RFC-061-remove-residual-orchestration-leases-claiming-heartbeat]] Remove residual orchestration: leases, claiming, heartbeat 🟢
>
> **Related to** [[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] Codebase health: high-priority solvable issues (2026-07-16) 🟡

## Value

As a lazyspec user, my doc writes are not gated on a distributed lock, and the CLI surface matches the doc-tool scope. Executes [[RFC-061|RFC-061-remove-residual-orchestration-leases-claiming-heartbeat]] (full removal, scope defined there).

## Acceptance Criteria

- AC1: `claim`, `release`, `leases`, `heartbeat` subcommands gone; invoking them yields clap's standard unknown-subcommand error.
- AC2: `create`, `update`, and status transitions run no lease gate (`check_lease_gate*` deleted with call sites).
- AC3: a config carrying a stray `[coordination]` block still parses (ignored); regression test exists.
- AC4: `git_ref.rs::push_ref_with_lease` and the `GitRefOps` trait untouched ([[RFC-061|RFC-061-remove-residual-orchestration-leases-claiming-heartbeat]] carve-out).
- AC5: no lease/coordination reference remains in TUI, web view, README, or templates; CHANGELOG notes the breaking CLI change and the orphaned-refs prune one-liner.
- AC6: README command table and TUI keybinding table match the shipped surface ([[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] F8 — sync while stripping lease docs).

## Notes

Scope, motivation, migration: [[RFC-061|RFC-061-remove-residual-orchestration-leases-claiming-heartbeat]]. Findings: [[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] F6 (+ moot lease findings list).

---

## Relations

**Implemented by** — 2/2 complete

- 🟢 [[ITERATION-295|ITERATION-295-remove-lease-engine-cli-commands-gates-and-coordination-config]] Remove lease engine, CLI commands, gates, and coordination config
- 🟢 [[ITERATION-296|ITERATION-296-purge-lease-traces-from-tui-web-docs-and-sync-readme-tables]] Purge lease traces from TUI-web-docs and sync README tables

**Implements**

- 🟢 [[RFC-061|RFC-061-remove-residual-orchestration-leases-claiming-heartbeat]] Remove residual orchestration: leases, claiming, heartbeat

**Related to**

- 🟡 [[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] Codebase health: high-priority solvable issues (2026-07-16)

<details><summary>Graph</summary>

```mermaid
graph LR
  AUDIT_018["AUDIT-018 Codebase health: high-priority solvable issues (2026-07-16)"]
  ITERATION_295["ITERATION-295 Remove lease engine, CLI commands, gates, and coordination config"]
  ITERATION_296["ITERATION-296 Purge lease traces from TUI-web-docs and sync README tables"]
  RFC_061["RFC-061 Remove residual orchestration: leases, claiming, heartbeat"]
  STORY_208["STORY-208 Remove the lease subsystem"]
  STORY_208 -->|implements| RFC_061
  STORY_208 -->|related-to| AUDIT_018
  ITERATION_295 -->|implements| STORY_208
  ITERATION_296 -->|implements| STORY_208
  style STORY_208 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-208-remove-the-lease-subsystem.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/stories/STORY-208-remove-the-lease-subsystem.md) · mirror, do not edit here</sub>
