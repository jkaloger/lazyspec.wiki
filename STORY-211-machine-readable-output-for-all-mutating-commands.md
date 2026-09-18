# STORY-211 — Machine-readable output for all mutating commands

🟢 `complete` · [[story|Stories]] · 2026-07-16 · agent · edited 2026-07-17

> **Related to** [[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] Codebase health: high-priority solvable issues (2026-07-16) 🟡

## Value

As an agent driving lazyspec, every mutating command gives me machine-readable output (CONVENTION principle 2).

## Acceptance Criteria

- AC1: `delete`, `link`, `unlink`, `ignore`, `unignore` each accept `--json` and emit a structured outcome (doc id/path, action, targets), mirroring the `tag` command pattern.
- AC2: Human output without the flag is unchanged.
- AC3: README/help updated where these flags are documented.

## Out of scope

`setup` and `skills` JSON support ([[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] F4 tail) — interactive flows, separate design.

---

## Relations

**Implemented by** — 2/2 complete

- 🟢 [[ITERATION-299|ITERATION-299-add-json-to-delete-link-unlink-ignore-unignore]] Add --json to delete, link, unlink, ignore, unignore
- 🟢 [[ITERATION-316|ITERATION-316-surface-push-failure-outcome-in-mutation-json-output]] Surface push-failure outcome in mutation JSON output

**Related to**

- 🟡 [[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] Codebase health: high-priority solvable issues (2026-07-16)

<details><summary>Graph</summary>

```mermaid
graph LR
  AUDIT_018["AUDIT-018 Codebase health: high-priority solvable issues (2026-07-16)"]
  ITERATION_299["ITERATION-299 Add --json to delete, link, unlink, ignore, unignore"]
  ITERATION_316["ITERATION-316 Surface push-failure outcome in mutation JSON output"]
  STORY_211["STORY-211 Machine-readable output for all mutating commands"]
  STORY_211 -->|related-to| AUDIT_018
  ITERATION_299 -->|implements| STORY_211
  ITERATION_316 -->|implements| STORY_211
  style STORY_211 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-211-machine-readable-output-for-all-mutating-commands.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/stories/STORY-211-machine-readable-output-for-all-mutating-commands.md) · mirror, do not edit here</sub>
