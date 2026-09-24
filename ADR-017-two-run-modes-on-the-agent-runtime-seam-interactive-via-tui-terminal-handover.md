# ADR-017 — Interactive run mode via a configurable shell command and TUI terminal handover

⚫ `superseded` · [[adr|ADRs]] · 2026-06-18 · jkaloger · edited 2026-09-20

> **Related to** [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]] Pluggable agent runtime and user-authored prompt templates 🟢

## Context

Interactive agent mode ([[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]], [[RFC-016|RFC-016-init-agents-from-tui]]) runs agents headless: `claude -p` in the background, stdio discarded, polled for completion. A second need surfaced: invoking a live, interactive agent session on a document, like the TUI `e` command hands the terminal to `$EDITOR`, but for a live agent. A live session and a background job are different lifecycles -- one blocks and owns the terminal, the other returns a handle to poll. And the interactive tool varies by machine and project (`claude`, `opencode`, `pi`, or a custom shell/tmux invocation), so it cannot be hardcoded.

## Decision

A template declares one of two run modes via a `mode` frontmatter field (default `headless`); the TUI dialog dispatches by it. The two modes are built differently and are not two methods on one trait.

Headless stays behind `AgentRunner::spawn` (`ClaudeP`, `claude -p`), returning an `AgentHandle` to poll. Interactive is not a method on that trait: it has a single behaviour -- run whatever the project configured -- so per dictum 6 it earns no trait, and folding it into `AgentRunner` would force the claude-specific `ClaudeP` to execute arbitrary opencode/tmux commands.

The interactive command is a global `[agents] interactive` string in toml, run via `bash -lc`. The engine exports the rendered template body as `$LAZYSPEC_PROMPT` and the document path as `$LAZYSPEC_DOC_PATH`; the command references them (`claude "$LAZYSPEC_PROMPT"`, `opencode -p "$LAZYSPEC_PROMPT"`, `tmux new-window claude "$LAZYSPEC_PROMPT"`). Passing the prompt by environment variable rather than interpolating it into the command string avoids shell-quoting rendered markdown. Zero defaults ([[ADR-015|ADR-015-agent-prompts-are-user-authored-templates-with-zero-engine-defaults]]): there is no built-in command; when `[agents] interactive` is unset, interactive actions are unavailable and not offered. `allowed_tools` is a `claude -p` concept and does not apply to interactive, where the configured command owns its tool policy.

Terminal state stays in the TUI. The suspend/run/restore sequence -- leave the alternate screen, disable raw mode, run the child to exit, restore, drain buffered stdin -- lives in the TUI event loop, modelled on `run_editor` (`src/tui/infra/event_loop.rs`). The engine builds the `Command` (program, args, env); it never touches terminal modes (dictum 3: the engine assumes no terminal). Interactive runs are synchronous and leave no `AgentRecord`, matching `e`.

Rejected: `run_interactive` as a second `AgentRunner` method (the interactive command is config, not a runtime impl; forcing it onto the trait makes `ClaudeP` run non-claude tools). Rejected: an argv array instead of a shell string (a custom tmux wrapper and pipes need a shell; the env-var prompt sidesteps argv quoting). Rejected: a per-template or per-type command (the tool is a machine/project property, not per-document). Rejected: terminal handling in the engine (violates dictum 3). Rejected: a baked default command (violates zero-defaults, [[ADR-015|ADR-015-agent-prompts-are-user-authored-templates-with-zero-engine-defaults]]).

## Consequences

- The interactive tool is swappable in toml with no code change: `claude`, `opencode`, `pi`, or a custom shell/tmux command.
- The global `[agents]` block exists solely for this launch command; action gating stays per type and tool scope stays per template ([[ADR-016|ADR-016-per-type-opt-in-for-agent-mode-off-by-default]]).
- A fresh project has no interactive command; interactive actions appear only after `[agents] interactive` is set.
- The TUI gains one more suspend/resume call site beyond the editor; both share the `run_editor` pattern.

---

## Relations

**Related to**

- 🟢 [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]] Pluggable agent runtime and user-authored prompt templates

**Superseded by**

- 🟢 [[ADR-037|ADR-037-remove-web-view-tauri-app-and-agent-subsystem]] Remove web view, Tauri app, and agent subsystem

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_017["ADR-017 Interactive run mode via a configurable shell command and TUI terminal handover"]
  ADR_037["ADR-037 Remove web view, Tauri app, and agent subsystem"]
  RFC_046["RFC-046 Pluggable agent runtime and user-authored prompt templates"]
  ADR_017 -->|related-to| RFC_046
  ADR_037 -->|supersedes| ADR_017
  style ADR_017 stroke-width:3px
```

</details>

<sub>Source: [docs/adrs/ADR-017-two-run-modes-on-the-agent-runtime-seam-interactive-via-tui-terminal-handover.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/adrs/ADR-017-two-run-modes-on-the-agent-runtime-seam-interactive-via-tui-terminal-handover.md) · mirror, do not edit here</sub>
