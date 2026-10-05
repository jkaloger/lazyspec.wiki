# ADR-016 — Per-type opt-in for agent mode, off by default

⚫ `superseded` · [[adr|ADRs]] · 2026-06-18 · jkaloger · edited 2026-09-20

> **Related to** [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]] Pluggable agent runtime and user-authored prompt templates 🟢

## Context

Interactive agent mode is always available. Every document type offers the same fixed action set with no opt-in and no off switch, regardless of whether the project wants agents involved with that type.

## Decision

Gate agent mode per document type via an `agents: Vec<String>` field on `TypeDef`, defaulting to empty (`#[serde(default)]`). Entries are template file stems under `.lazyspec/agents/`. An absent or empty list is the valid "off" state for that type, not a load error. The action set for a document is its type's `agents` list intersected with the templates that actually loaded; a named-but-missing template is reported. Action gating is per type and `allowed_tools` is per template (frontmatter); neither is global. The one global `[agents]` key is the interactive launch command ([[ADR-017|ADR-017-two-run-modes-on-the-agent-runtime-seam-interactive-via-tui-terminal-handover]]), which selects which tool a terminal-handover session runs -- a machine/project property, not which actions a type exposes.

Rejected: a global `[agents]` block as the gating mechanism plus a per-type allowlist (two-level config for one concern). Rejected: always-on with no gating (no opt-in, the status quo being removed).

## Consequences

- Agent mode is off by default; a type opts in explicitly by listing template stems.
- Tool scope is authored alongside each prompt rather than centrally configured.
- Adding or removing an action for a type is a config edit, not a code change.

---

## Relations

**Related to**

- 🟢 [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]] Pluggable agent runtime and user-authored prompt templates

**Superseded by**

- 🟢 [[ADR-037|ADR-037-remove-web-view-tauri-app-and-agent-subsystem]] Remove web view, Tauri app, and agent subsystem

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_016["ADR-016 Per-type opt-in for agent mode, off by default"]
  ADR_037["ADR-037 Remove web view, Tauri app, and agent subsystem"]
  RFC_046["RFC-046 Pluggable agent runtime and user-authored prompt templates"]
  ADR_016 -->|related-to| RFC_046
  ADR_037 -->|supersedes| ADR_016
  style ADR_016 stroke-width:3px
```

</details>

<sub>Source: [docs/adrs/ADR-016-per-type-opt-in-for-agent-mode-off-by-default.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/adrs/ADR-016-per-type-opt-in-for-agent-mode-off-by-default.md) · mirror, do not edit here</sub>
