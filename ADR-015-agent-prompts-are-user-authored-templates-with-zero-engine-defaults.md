# ADR-015 — Agent prompts are user-authored templates with zero engine defaults

⚫ `superseded` · [[adr|ADRs]] · 2026-06-18 · jkaloger · edited 2026-09-20

> **Related to** [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]] Pluggable agent runtime and user-authored prompt templates 🟢

## Context

Interactive agent prompts are hardcoded in Rust: `build_expand_prompt` and `build_create_children_prompt` in `src/tui/agent.rs`. A project cannot change what an agent is told without recompiling lazyspec. This contradicts the strict-config / no-engine-defaults stance of [[ADR-011|ADR-011-strict-config-load-with-no-engine-baked-defaults]] and the unopinionated-taxonomy direction of [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]], both of which hold that the engine carries no default ontology and config is the sole source.

## Decision

Agent prompts are user-authored templates at `.lazyspec/agents/<name>.md` (YAML frontmatter plus a minijinja body rendered in strict-undefined mode). The engine ships zero default prompts and `init` writes none. With no template files and no per-type config, agent mode does not appear -- there is no embedded prompt to fall back to. The hardcoded `build_expand_prompt` / `build_create_children_prompt` are deleted; their capabilities (expanding a document, deriving children) become templates a project authors if it wants them, using the `document.*` and `child_types` render variables.

Rejected: `init` writes starter templates (still an opinion the engine owns about what agents should do). Rejected: embedded fallback prompts overridable by file (a baked default, the exact thing [[ADR-011|ADR-011-strict-config-load-with-no-engine-baked-defaults]] removes).

## Consequences

- Agent behaviour is owned entirely by the project; there are no surprise built-in actions.
- A fresh project has agent mode off until it authors templates and opts a type in.
- [[STORY-053|STORY-053-custom-agent-prompts]] (custom agent prompts) is subsumed: there is no separate "custom" path; all prompts are templates.

---

## Relations

**Related to**

- 🟢 [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]] Pluggable agent runtime and user-authored prompt templates

**Superseded by**

- 🟢 [[ADR-037|ADR-037-remove-web-view-tauri-app-and-agent-subsystem]] Remove web view, Tauri app, and agent subsystem

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_015["ADR-015 Agent prompts are user-authored templates with zero engine defaults"]
  ADR_037["ADR-037 Remove web view, Tauri app, and agent subsystem"]
  RFC_046["RFC-046 Pluggable agent runtime and user-authored prompt templates"]
  ADR_015 -->|related-to| RFC_046
  ADR_037 -->|supersedes| ADR_015
  style ADR_015 stroke-width:3px
```

</details>

<sub>Source: [docs/adrs/ADR-015-agent-prompts-are-user-authored-templates-with-zero-engine-defaults.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/adrs/ADR-015-agent-prompts-are-user-authored-templates-with-zero-engine-defaults.md) · mirror, do not edit here</sub>
