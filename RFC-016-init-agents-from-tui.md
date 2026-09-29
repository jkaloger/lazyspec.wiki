# RFC-016 — Init agents from tui

⚫ `superseded` · [[rfc|RFCs]] · 2026-03-08 · @jkaloger · edited 2026-06-18
[[#tui|Tag-tui]] [[#agents|Tag-agents]] [[#ai|Tag-ai]]

## Summary

Allow invoking agents from the tui

This would instantiate an agent in headless mode from the tui to

- Auto complete an idea sketch/feature idea from an rfc
- Auto create all stories from a rfc
- Auto create implementations from stories

Allow iterating on rfcs,stories,implementations

- A view of all current/past agents is visible in a new screen
- This would show all agents invoked from the tui
- Users can open the agent view, similar to $EDITOR

Support for Claude only to start with, need to build in support for other agents

A workflow might look like;

- select an rfc from docuemnts list
- `a` to invoke agent with dialog
  - expand document
  - create stories/iterations from rfc/story (this must be derived from config i.e. parent child rules)
  - custom prompt

Custom prompts need to be picked up from .lazyspec/agents/

---

## Relations

**Implemented by** — 3/3 complete

- ⚫ [[STORY-051|STORY-051-agent-invocation-from-tui]] ~~Agent invocation from TUI~~
- ⚫ [[STORY-052|STORY-052-agent-management-screen]] ~~Agent management screen~~
- ⚫ [[STORY-053|STORY-053-custom-agent-prompts]] ~~Custom agent prompts~~

**Related to**

- 🟢 [[AUDIT-001|AUDIT-001-architecture-documentation-review]] Architecture Documentation Review

**Superseded by**

- ⚫ [[RFC-036|RFC-036-agent-orchestration-daemon]] ~~Agent Orchestration Daemon~~
- 🟢 [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]] Pluggable agent runtime and user-authored prompt templates

<details><summary>Graph</summary>

```mermaid
graph LR
  AUDIT_001["AUDIT-001 Architecture Documentation Review"]
  RFC_016["RFC-016 Init agents from tui"]
  RFC_036["RFC-036 Agent Orchestration Daemon"]
  RFC_046["RFC-046 Pluggable agent runtime and user-authored prompt templates"]
  STORY_051["STORY-051 Agent invocation from TUI"]
  STORY_052["STORY-052 Agent management screen"]
  STORY_053["STORY-053 Custom agent prompts"]
  AUDIT_001 -->|related-to| RFC_016
  RFC_036 -->|supersedes| RFC_016
  RFC_046 -->|supersedes| RFC_016
  STORY_051 -->|implements| RFC_016
  STORY_052 -->|implements| RFC_016
  STORY_053 -->|implements| RFC_016
  style RFC_016 stroke-width:3px
```

</details>

<sub>Source: [docs/rfcs/RFC-016-init-agents-from-tui.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/rfcs/RFC-016-init-agents-from-tui.md) · mirror, do not edit here</sub>
