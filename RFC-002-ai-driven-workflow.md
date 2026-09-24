# RFC-002 — AI-Driven Development Workflow

🟢 `accepted` · [[rfc|RFCs]] · 2026-03-05 · jkaloger · edited 2026-03-27
[[#ai|Tag-ai]] [[#workflow|Tag-workflow]] [[#agents|Tag-agents]] [[#skills|Tag-skills]]

> **Supersedes** [[RFC-001|RFC-001-my-first-rfc]] Core Document Management Tool 🟢

## Summary

Extend lazyspec to support an agent-driven development workflow by renaming document types to match the development lifecycle (RFC -> Story -> Iteration), adding full-text search, strict validation, and Superpowers skill files that guide AI agents through the workflow.

## Problem

The original Spec/Plan naming doesn't convey the relationship between design intent and implementation work. Agents need structured guidance on how to use lazyspec, and the validation rules need to enforce the document hierarchy (every iteration must link to a story, every ADR must have at least one relation).

## Design Intent

### Document Type Rename

| Before | After | Purpose |
|--------|-------|---------|
| Spec | Story | Acceptance criteria for a vertical slice of work |
| Plan | Iteration | Implementation log against a Story |
| RFC | RFC (unchanged) | Design intent and problem framing |
| ADR | ADR (unchanged) | Architectural decision record |

The hierarchy becomes: RFC (intent) -> Story (acceptance criteria) -> Iteration (implementation). Each level links to the one above via `implements`.

### Story Template

Stories use given/when/then acceptance criteria. Each AC must be independently testable and readable by a non-technical stakeholder.

### Iteration Template

Iterations document changes made, test plans, and notes. They must link to a parent Story.

### Search

New `lazyspec search <query>` command. Case-insensitive substring matching across titles, tags, and body content. Supports `--type` filtering and `--json` output for agent consumption.

### Strict Validation

All validation is strict. No flags to weaken it.

| Check | Rule |
|-------|------|
| Broken links | All `related` targets must resolve |
| Iteration linkage | Every iteration must `implement` a story |
| ADR linkage | Every ADR must have at least one relation |

### Agent Skills

Five Superpowers skill files in `skills/`:

- `write-rfc` - proposing designs
- `create-story` - starting features with ACs
- `create-iteration` - TDD implementation against a story
- `resolve-context` - gathering the RFC->Story->Iteration chain
- `review-iteration` - two-stage review (AC compliance, then code quality)

## Stories

1. Story and Iteration document types (rename, templates, search command, strict validation)
2. Agent workflow skills (five skill files)

---

## Relations

**Implemented by** — 1/2 complete

- 🟢 [[STORY-004|STORY-004-story-iteration-types]] Story and Iteration Document Types
- ⚫ [[STORY-005|STORY-005-agent-workflow-skills]] ~~Agent Workflow Skills~~

**Related to**

- 🟢 [[AUDIT-001|AUDIT-001-architecture-documentation-review]] Architecture Documentation Review
- 🟢 [[RFC-007|RFC-007-agent-native-cli]] Agent-Native CLI
- 🟡 [[RFC-025|RFC-025-spec-kit-and-openspec-document-support]] Spec-kit and OpenSpec Document Support
- 🟡 [[RFC-026|RFC-026-evergreen-architecture-documentation-skills]] Evergreen Architecture Documentation Skills
- 🟢 [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] Config-driven agent skills and workflow

**Supersedes**

- 🟢 [[RFC-001|RFC-001-my-first-rfc]] Core Document Management Tool

<details><summary>Graph</summary>

```mermaid
graph LR
  AUDIT_001["AUDIT-001 Architecture Documentation Review"]
  RFC_001["RFC-001 Core Document Management Tool"]
  RFC_002["RFC-002 AI-Driven Development Workflow"]
  RFC_007["RFC-007 Agent-Native CLI"]
  RFC_025["RFC-025 Spec-kit and OpenSpec Document Support"]
  RFC_026["RFC-026 Evergreen Architecture Documentation Skills"]
  RFC_048["RFC-048 Config-driven agent skills and workflow"]
  STORY_004["STORY-004 Story and Iteration Document Types"]
  STORY_005["STORY-005 Agent Workflow Skills"]
  RFC_002 -->|supersedes| RFC_001
  AUDIT_001 -->|related-to| RFC_002
  RFC_007 -->|related-to| RFC_002
  RFC_025 -->|related-to| RFC_002
  RFC_026 -->|related-to| RFC_002
  RFC_048 -->|related-to| RFC_002
  STORY_004 -->|implements| RFC_002
  STORY_005 -->|implements| RFC_002
  style RFC_002 stroke-width:3px
```

</details>

<sub>Source: [docs/rfcs/RFC-002-ai-driven-workflow.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/rfcs/RFC-002-ai-driven-workflow.md) · mirror, do not edit here</sub>
