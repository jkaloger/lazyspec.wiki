# STORY-022 — Expanded Validation

⚫ `superseded` · [[story|Stories]] · 2026-03-05 · jkaloger · edited 2026-09-04
[[#cli|Tag-cli]] [[#agents|Tag-agents]] [[#validation|Tag-validation]]

> **Implements** [[RFC-007|RFC-007-agent-native-cli]] Agent-Native CLI 🟢

## Context

Validation currently checks broken links, unlinked iterations, and unlinked ADRs. It doesn't catch semantic inconsistencies across the relationship graph, like accepted work under a superseded parent. Agents and CI need these signals to avoid building on stale foundations.

## Acceptance Criteria

### AC1: Superseded parent warning

**Given** an accepted document that implements a superseded document
**When** `lazyspec validate` is run
**Then** a warning is reported indicating the parent has been superseded

### AC2: Rejected parent error

**Given** an accepted or draft document that implements a rejected document
**When** `lazyspec validate` is run
**Then** an error is reported indicating the parent has been rejected

### AC3: Orphaned acceptance warning

**Given** an accepted iteration whose parent story is still in draft
**When** `lazyspec validate` is run
**Then** a warning is reported indicating the iteration is accepted but its parent story is not

### AC4: Warning vs error severity

**Given** validation results with both warnings and errors
**When** `lazyspec validate` is run
**Then** only errors affect the exit code (exit 2). Warnings alone result in exit 0.

### AC5: Warnings flag

**Given** validation results with warnings
**When** `lazyspec validate` is run without `--warnings`
**Then** only errors are displayed
**When** `lazyspec validate --warnings` is run
**Then** both errors and warnings are displayed

### AC6: JSON output includes severity

**Given** validation results
**When** `lazyspec validate --json` is run
**Then** the output contains separate `errors` and `warnings` arrays

## Scope

### In Scope

- New validation rules: superseded parent, rejected parent, orphaned acceptance
- Warning/error severity distinction
- `--warnings` flag
- Updated JSON output with separate arrays
- Integration with `status --json` inline validation

### Out of Scope

- Git-based staleness detection (date comparisons via git history)
- Custom validation rules or configuration
- Auto-fixing validation issues

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-008|ITERATION-008-expanded-validation]] Expanded Validation

**Implements**

- 🟢 [[RFC-007|RFC-007-agent-native-cli]] Agent-Native CLI

**Related to**

- 🟢 [[ITERATION-406|ITERATION-406-remove-acceptance-gating-validation-findings]] Remove acceptance-gating validation findings
- 🟡 [[SPEC-011|SPEC-011-project-status-and-validation]] Project Status and Validation

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_008["ITERATION-008 Expanded Validation"]
  ITERATION_406["ITERATION-406 Remove acceptance-gating validation findings"]
  RFC_007["RFC-007 Agent-Native CLI"]
  SPEC_011["SPEC-011 Project Status and Validation"]
  STORY_022["STORY-022 Expanded Validation"]
  STORY_022 -->|implements| RFC_007
  ITERATION_008 -->|implements| STORY_022
  ITERATION_406 -->|related-to| STORY_022
  SPEC_011 -->|related-to| STORY_022
  style STORY_022 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-022-expanded-validation.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/stories/STORY-022-expanded-validation.md) · mirror, do not edit here</sub>
