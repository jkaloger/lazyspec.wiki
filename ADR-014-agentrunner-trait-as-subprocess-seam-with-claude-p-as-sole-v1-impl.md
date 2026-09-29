# ADR-014 — AgentRunner trait as subprocess seam with claude -p as sole v1 impl

⚫ `superseded` · [[adr|ADRs]] · 2026-06-18 · jkaloger · edited 2026-09-20

> **Related to** [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]] Pluggable agent runtime and user-authored prompt templates 🟢

## Context

`AgentSpawner::spawn` in `src/tui/agent.rs` constructs the agent process inline with `Command::new("claude").args(["-p", prompt])`. Two problems follow. There is no seam to substitute the subprocess in tests, so spawning behaviour is exercised only by actually launching `claude`. And the runtime is fixed to one binary; admitting another (pi, opencode server) means editing the spawner.

## Decision

Define an `AgentRunner` trait at the subprocess-spawn boundary. The justification is dictum 4: spawning a child process is I/O, and I/O boundaries are defined by traits so production and test code share one interface. This is not a dictum 6 argument -- the trait is warranted by the test seam alone, independent of how many runtimes exist.

v1 ships exactly one implementation, `ClaudeP`, which runs `claude -p`. pi and opencode-server are the concrete future implementations that fix the trait's shape, but neither ships in v1. `AgentSpawner` keeps ownership of history records, polling, and status, and delegates process creation to an injected `AgentRunner`.

Rejected: leaving `Command::new("claude")` inline (no test seam, no pluggability). Rejected: a closed `enum Runtime` (a fixed set does not match the open, plugin-style growth toward pi/opencode and forces a match arm edit per backend).

## Consequences

- Tests inject a fake `AgentRunner` and assert on `AgentContext` without launching a process.
- A new runtime adds one trait impl and touches no spawner code.
- The TUI constructs the concrete `ClaudeP` and hands it in; the engine stays free of any assumption about which binary runs.

---

## Relations

**Related to**

- 🟢 [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]] Pluggable agent runtime and user-authored prompt templates

**Superseded by**

- 🟢 [[ADR-037|ADR-037-remove-web-view-tauri-app-and-agent-subsystem]] Remove web view, Tauri app, and agent subsystem

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_014["ADR-014 AgentRunner trait as subprocess seam with claude -p as sole v1 impl"]
  ADR_037["ADR-037 Remove web view, Tauri app, and agent subsystem"]
  RFC_046["RFC-046 Pluggable agent runtime and user-authored prompt templates"]
  ADR_014 -->|related-to| RFC_046
  ADR_037 -->|supersedes| ADR_014
  style ADR_014 stroke-width:3px
```

</details>

<sub>Source: [docs/adrs/ADR-014-agentrunner-trait-as-subprocess-seam-with-claude-p-as-sole-v1-impl.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/adrs/ADR-014-agentrunner-trait-as-subprocess-seam-with-claude-p-as-sole-v1-impl.md) · mirror, do not edit here</sub>
