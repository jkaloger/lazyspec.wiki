# STORY-210 — Mutating commands fail cleanly and report truthfully

🟢 `complete` · [[story|Stories]] · 2026-07-16 · agent · edited 2026-07-17

> **Related to** [[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] Codebase health: high-priority solvable issues (2026-07-16) 🟡

## Value

As a lazyspec user (human or agent), mutating commands either do exactly what they report or fail with a clear error — never panic, never silently drop data.

## Acceptance Criteria

- AC1: Given a doc whose frontmatter has a bare `related:` (YAML null), when I `lazyspec link A rel B`, then the link is written (value coerced to a sequence) — no panic. ([[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] C2)
- AC2: Given a git-ref-stored doc, when I `update` a key not yet present in its frontmatter, then the key is inserted; values with YAML-significant characters are escaped/quoted. Frontmatter round-trips through serde_yaml as `set_provenance` does. ([[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] C3)
- AC3: Given `RFC-1` and `RFC-12` both exist, when I reference `RFC-1/child`, then resolution prefers the exact parent id and errors on genuine ambiguity, mirroring `resolve_unqualified`. ([[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] C6)
- AC4: `create --json` output carries the real assigned document id, not `""`. ([[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] F5)

---

## Relations

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-298|ITERATION-298-mutation-correctness-fixes-link-panic-git-ref-update-shorthand-ambiguity-create-json-id]] Mutation correctness fixes: link panic, git-ref update, shorthand ambiguity, create json id

**Related to**

- 🟡 [[AUDIT-018|AUDIT-018-codebase-health-high-priority-solvable-issues-2026-07-16]] Codebase health: high-priority solvable issues (2026-07-16)

<details><summary>Graph</summary>

```mermaid
graph LR
  AUDIT_018["AUDIT-018 Codebase health: high-priority solvable issues (2026-07-16)"]
  ITERATION_298["ITERATION-298 Mutation correctness fixes: link panic, git-ref update, shorthand ambiguity, create json id"]
  STORY_210["STORY-210 Mutating commands fail cleanly and report truthfully"]
  STORY_210 -->|related-to| AUDIT_018
  ITERATION_298 -->|implements| STORY_210
  style STORY_210 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-210-mutating-commands-fail-cleanly-and-report-truthfully.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/stories/STORY-210-mutating-commands-fail-cleanly-and-report-truthfully.md) · mirror, do not edit here</sub>
