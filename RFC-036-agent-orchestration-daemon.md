# RFC-036 — Agent Orchestration Daemon

⚫ `superseded` · [[rfc|RFCs]] · 2026-03-27 · jkaloger · edited 2026-05-09
[[#agents|Tag-agents]] [[#orchestration|Tag-orchestration]] [[#daemon|Tag-daemon]] [[#tui|Tag-tui]]

> **Supersedes** [[RFC-016|RFC-016-init-agents-from-tui]] ~~Init agents from tui~~ ⚫
>
> **Related to** [[RFC-035|RFC-035-git-ref-document-storage-with-lease-based-claiming]] Git Ref Task Coordination 🟢

## Problem

[[RFC-016|RFC-016-init-agents-from-tui]] sketched basic agent invocation from the TUI: press `a`, pick an action, spawn a headless Claude process. Three stories ([[STORY-051|STORY-051-agent-invocation-from-tui]], [[STORY-052|STORY-052-agent-management-screen]], [[STORY-053|STORY-053-custom-agent-prompts]]) implement this as a fire-and-forget model where the TUI spawns processes and polls for completion. Agent records are persisted as JSON files in `~/.lazyspec/agents/`.

[[RFC-035|RFC-035-git-ref-document-storage-with-lease-based-claiming]] added coordination primitives: lease-based locks, agent identity, git-ref storage, and heartbeat. These provide the building blocks for multi-agent workflows but don't address who actually _runs_ the agents.

The gap is an orchestrator. Right now there's nothing that:
- Manages multiple concurrent agents with backpressure
- Streams live output from running agents into the TUI
- Syncs agent progress to the remote so other collaborators can see what's happening
- Recovers from agent crashes (the current `poll_finished` just checks exit status)
- Assigns work automatically based on available iterations

The current `AgentSpawner` in `src/tui/agent.rs` is coupled to the TUI process. If the TUI exits, agent tracking is lost. Records are local JSON files, invisible to other clones. Output is only accessible after completion via `$EDITOR`.

## Intent

Add an orchestrator daemon (`lazyspec daemon`) that runs as a background process, manages headless Claude instances, and exposes an IPC interface for TUI and CLI consumers.

The daemon:
- Spawns and supervises Claude processes using `claude -p --output-format stream-json`
- Claims iterations on behalf of agents using [[RFC-035|RFC-035-git-ref-document-storage-with-lease-based-claiming]]'s lock primitives
- Heartbeats leases on a timer (rather than relying on Claude Code hooks)
- Multiplexes streaming output from all agents over a unix socket
- Syncs agent metadata to `refs/lazyspec/agents/{session-id}` for remote visibility
- Detects and recovers from agent crashes via process monitoring and lease admin-release

The TUI agents view is overhauled to connect to the daemon socket, rendering live streaming output in a scrollable panel rather than showing a static table of completed records.

This RFC supersedes [[RFC-016|RFC-016-init-agents-from-tui]]. Stories [[STORY-051|STORY-051-agent-invocation-from-tui]], [[STORY-052|STORY-052-agent-management-screen]], and [[STORY-053|STORY-053-custom-agent-prompts]] should be deprecated and replaced by the stories identified here.

## Design

### Daemon Process

`lazyspec daemon start` forks a background process:

- PID file at `.lazyspec/daemon.pid`
- Unix socket at `.lazyspec/daemon.sock`
- Log output to `.lazyspec/daemon.log` (rotated by size)
- SIGTERM triggers graceful shutdown: stop accepting new work, wait for running agents to finish their current tool call, then exit
- SIGINT triggers immediate shutdown: send SIGKILL to child processes and exit

**src/tui/agent.rs** @ `021d597` (AgentSpawner)
```rust
pub struct AgentSpawner {
    running: Vec<(String, Child)>,
    pub records: Vec<AgentRecord>,
    runner: Arc<dyn AgentRunner>,
    history_dir: PathBuf,
}
```

The existing `AgentSpawner` struct is replaced by daemon-side agent management. The TUI becomes a thin client that reads from the socket.

```
lazyspec daemon start          # fork to background
lazyspec daemon start --watch  # fork + auto-assign unclaimed iterations
lazyspec daemon stop           # SIGTERM, wait for graceful shutdown
lazyspec daemon status         # report running/stopped, agent count, uptime
```

### Spawning Claude Processes

The daemon spawns headless Claude via `std::process::Command`:

```bash
claude -p "<prompt>" \
  --output-format stream-json \
  --verbose \
  --include-partial-messages \
  --allowedTools "Read,Edit,Bash,Glob,Grep" \
  --append-system-prompt-file <context-file>
```

Each process gets environment variables:
- `LAZYSPEC_AGENT_ID` -- unique identifier for the agent (follows [[RFC-035|RFC-035-git-ref-document-storage-with-lease-based-claiming]]'s identity chain)
- `ASSIGNED_TASK` -- the iteration or document ID

The context file is generated per-agent by running `lazyspec context <iteration-id>` and writing the result to a temp file. This gives the agent the full document chain (RFC -> Story -> Iteration) as system prompt context.

The daemon reads each process's stdout line-by-line, parsing stream-json events. Each event is tagged with the agent's session ID and forwarded to subscribed IPC clients.

**src/tui/agent.rs** @ `021d597` (AgentRecord)
```rust
pub struct AgentRecord {
    pub session_id: String,
    pub doc_title: String,
    pub doc_path: PathBuf,
    pub action: String,
    pub status: AgentStatus,
    pub started_at: String,
    pub finished_at: Option<String>,
}
```

### Work Assignment

Two modes of assignment:

_Explicit assignment_ via CLI:

```
lazyspec assign ITERATION-042
```

This sends an assign message to the daemon over the socket. The daemon claims the iteration ([[RFC-035|RFC-035-git-ref-document-storage-with-lease-based-claiming]] `claim`), generates the context, spawns Claude, and begins streaming.

_Watch mode_ via daemon flag:

```
lazyspec daemon start --watch
```

The daemon polls for unclaimed iterations in `todo` or `in-progress` status on a configurable interval. When it finds one and has capacity below `max_concurrent_agents`, it auto-assigns. This enables a "push iterations, walk away" workflow.

### Agent Metadata in Refs

Per-agent session metadata is stored as a commit on `refs/lazyspec/agents/{session-id}`:

@draft AgentMetadata {
    agent_id: String,
    session_id: String,
    assigned_task: String,
    status: AgentStatus,       // running, complete, failed, cancelled
    started_at: DateTime,
    last_heartbeat: DateTime,
    tokens_in: u64,
    tokens_out: u64,
    tools_used: u32,
    error: Option<String>,
}

The daemon updates the local ref on each significant event (tool call complete, result message, error, status change). Refs are pushed to the remote on a configurable interval (default 30s), batching updates to avoid excessive pushes.

Other clones can see agent progress by fetching `refs/lazyspec/agents/*`. The TUI falls back to reading these refs directly when the daemon isn't running, providing a read-only historical view.

### IPC Protocol

Unix socket at `.lazyspec/daemon.sock`. Newline-delimited JSON, one message per line.

Client to daemon:

| Message | Fields | Effect |
|---------|--------|--------|
| `subscribe` | `agent_id: "*"` or specific ID | Start receiving events for matching agents |
| `unsubscribe` | `agent_id` | Stop receiving events |
| `assign` | `task: "ITERATION-042"` | Claim and spawn an agent for the task |
| `cancel` | `agent_id` | Send SIGTERM to the agent process, release lease |
| `status` | -- | Request daemon status summary |

Daemon to client:

| Message | Fields | Description |
|---------|--------|-------------|
| `agent_event` | `agent_id`, stream-json fields | Forwarded stream-json event from a Claude process |
| `agent_status` | `agent_id`, `status`, metadata | Status change notification |
| `daemon_status` | `agents: [...]`, `uptime`, `watching` | Response to status request |
| `error` | `message`, `agent_id?` | Error notification |

The protocol is deliberately simple. No request IDs or correlation -- clients subscribe to a stream and react to events. The daemon is the single source of truth for agent state.

### TUI Agents View

The current agents view (`draw_agents_screen` in `src/tui/views/panels.rs`) renders a static table of `AgentRecord` structs loaded from JSON files. This is replaced entirely.

The new agents view has two panels:

_Left panel_ -- agent list. Each row shows: status icon (spinner/checkmark/cross), agent ID (truncated), assigned task, elapsed time. Sorted by start time, running agents first.

_Right panel_ -- live output for the selected agent. The daemon streams `text_delta` events from Claude's stream-json output. The TUI accumulates these into a scrollable buffer and renders them as they arrive. Tool calls are shown as collapsed summaries (tool name + result status) with expand-on-enter.

Status bar shows: daemon connection state, agent counts (active/complete/failed), total tokens consumed.

Keybindings:

| Key | Action |
|-----|--------|
| `a` | Assign new work (opens iteration picker) |
| `c` | Cancel selected agent |
| `r` | Restart failed agent (re-assign same task) |
| `Enter` | Open full output log in `$EDITOR` |
| `j/k` | Navigate agent list |
| `Tab` | Switch focus between panels |

When the daemon is not running, the view renders agent metadata from `refs/lazyspec/agents/*` as a read-only table. A banner indicates the daemon is offline and offers `d` to start it.

**src/tui/views/panels.rs** @ `021d597` (draw_agents_screen)
```rust
pub fn draw_agents_screen(f: &mut Frame, app: &App, area: Rect) {
    let layout = Layout::default()
        .direction(Direction::Vertical)
        .constraints([Constraint::Min(0), Constraint::Length(1)])
        .split(area);

    let main_area = layout[0];
    let footer_area = layout[1];

    let block = Block::default()
        .borders(Borders::ALL)
        .border_type(BorderType::Rounded)
        .border_style(Style::default().fg(Color::Cyan))
        .title(" Agents ");

    if app.agent_spawner.records.is_empty() {
        let paragraph = Paragraph::new(
            "No agents have been invoked yet. Press `a` on a document to start one.",
        )
        .style(Style::default().fg(Color::DarkGray))
        .alignment(ratatui::layout::Alignment::Center)
        .block(block);
        f.render_widget(paragraph, main_area);
    } else {
        let rows: Vec<Row> = app
            .agent_spawner
            .records
            .iter()
            .map(|record| {
                let (icon, color) = match record.status {
                    AgentStatus::Running => ("●", Color::Yellow),
                    AgentStatus::Complete => ("✔", Color::Green),
                    AgentStatus::Failed => ("✘", Color::Red),
                };
                Row::new(vec![
                    Cell::from(Span::styled(
                        format!("  {}", icon),
                        Style::default().fg(color),
                    )),
                    Cell::from(Span::raw(format!(
                        "{:<14}",
                        record
                            .session_id
                            .split('-')
                            .next()
                            .unwrap_or(&record.session_id)
                    ))),
                    Cell::from(Span::raw(&*record.doc_title)),
                    Cell::from(Span::raw(&*record.action)),
                    Cell::from(Span::styled(
                        &*record.started_at,
                        Style::default().fg(Color::DarkGray),
                    )),
                ])
            })
            .collect();

        let widths = [
            Constraint::Length(4),
            Constraint::Length(14),
            Constraint::Fill(1),
            Constraint::Length(18),
            Constraint::Min(20),
        ];

        let table = Table::new(rows, widths)
            .block(block)
            .header(
                Row::new(vec!["  ", "Session", "Document", "Action", "Started"]).style(
                    Style::default()
                        .fg(Color::DarkGray)
                        .add_modifier(Modifier::BOLD),
                ),
            )
            .row_highlight_style(Style::default().add_modifier(Modifier::REVERSED));

        let mut state = TableState::default().with_selected(Some(app.agent_selected_index));
        f.render_stateful_widget(table, main_area, &mut state);
    }

    let footer = Line::from(vec![
        Span::styled("e", Style::default().fg(Color::Cyan)),
        Span::raw(": open document  "),
        Span::styled("r", Style::default().fg(Color::Cyan)),
        Span::raw(": resume session  "),
        Span::styled("`", Style::default().fg(Color::Cyan)),
        Span::raw(": switch view"),
    ]);
    f.render_widget(
        Paragraph::new(footer).style(Style::default().fg(Color::DarkGray)),
        footer_area,
    );
}
```
**src/tui/state/forms.rs** @ `021d597` (AgentDialog)
```rust
pub struct AgentDialog {
    pub active: bool,
    pub selected_index: usize,
    pub actions: Vec<AgentAction>,
    /// Stems named in the type's `agents` list with no matching loaded template.
    /// Captured here for the next unit's missing-template footer.
    pub missing: Vec<String>,
    pub doc_path: PathBuf,
    pub doc_title: String,
    pub text_input: Option<String>,
}
```

### Integration with [[RFC-035|RFC-035-git-ref-document-storage-with-lease-based-claiming]]

The daemon is the orchestrator that [[RFC-035|RFC-035-git-ref-document-storage-with-lease-based-claiming]] anticipated in its hooks section. The relationship:

- The daemon calls `lazyspec claim <task> --agent-id <id>` before spawning each agent
- The daemon heartbeats leases on a timer (default every 5 minutes), not via Claude Code hooks. This is more reliable because the daemon controls the timer rather than depending on hook execution frequency.
- When an agent process exits non-zero or disappears, the daemon admin-releases the lease and updates the agent metadata ref to `failed`
- Agent identity: the daemon generates IDs and passes them via `$LAZYSPEC_AGENT_ID`. No ambiguity about who holds the lock.

The Claude Code hooks defined in [[RFC-035|RFC-035-git-ref-document-storage-with-lease-based-claiming]] (`session-start`, `post-tool-use`, `session-end`) are still useful for agents running _outside_ the daemon (e.g. a human running `claude -p` directly). The daemon and hooks are complementary, not competing.

### Configuration

```toml
[orchestration]
max_concurrent_agents = 4
heartbeat_interval = "5m"
metadata_push_interval = "30s"
agent_timeout = "2h"
claude_binary = "claude"
default_allowed_tools = "Read,Edit,Bash,Glob,Grep"
watch_poll_interval = "30s"
```

**.lazyspec.toml** @ `021d597`
```toml
[coordination]
remote = "origin"
lease_duration = "60m"
grace_period = "2m"
max_push_retries = 5

[[types]]
name = "convention"
plural = "convention"
dir = "docs/convention"
prefix = "CONVENTION"
icon = "📜"
singleton = true
authorship = "generated"
staleness = "drift"
lifecycle = { states = ["draft", "review", "accepted", "in-progress", "complete", "rejected", "superseded"], edges = [{ from = "draft", to = "review" }, { from = "review", to = "accepted" }, { from = "review", to = "rejected" }, { from = "accepted", to = "in-progress" }, { from = "in-progress", to = "complete" }, { from = "*", to = "superseded" }] }

[[types]]
name = "dictum"
plural = "dicta"
dir = "docs/convention"
prefix = "DICTUM"
icon = "⚖"
parent_type = "convention"
authorship = "generated"
staleness = "drift"
lifecycle = { states = ["draft", "review", "accepted"], edges = [{ from = "draft", to = "review" }, { from = "review", to = "accepted" }] }

[[types]]
name = "spec"
plural = "specs"
dir = "docs/specs"
prefix = "SPEC"
icon = "📋"
authorship = "generated"
staleness = "drift"
lifecycle = { states = ["draft", "review", "accepted", "in-progress", "complete", "rejected", "superseded"], edges = [{ from = "draft", to = "review" }, { from = "review", to = "accepted" }, { from = "review", to = "rejected" }, { from = "accepted", to = "in-progress" }, { from = "in-progress", to = "complete" }, { from = "*", to = "superseded" }] }

[[types]]
name = "rfc"
plural = "rfcs"
dir = "docs/rfcs"
prefix = "RFC"
icon = "●"
authorship = "generated"
lifecycle = { states = ["draft", "review", "accepted", "in-progress", "complete", "rejected", "superseded"], edges = [{ from = "draft", to = "review" }, { from = "review", to = "accepted" }, { from = "review", to = "rejected" }, { from = "accepted", to = "in-progress" }, { from = "in-progress", to = "complete" }, { from = "*", to = "superseded" }] }

[[types]]
name = "story"
plural = "stories"
dir = "docs/stories"
prefix = "STORY"
icon = "▲"
authorship = "generated"
lifecycle = { states = ["draft", "review", "accepted", "in-progress", "complete", "rejected", "superseded"], edges = [{ from = "draft", to = "review" }, { from = "review", to = "accepted" }, { from = "review", to = "rejected" }, { from = "accepted", to = "in-progress" }, { from = "in-progress", to = "complete" }, { from = "*", to = "superseded" }] }

[[types]]
name = "iteration"
plural = "iterations"
dir = "docs/iterations"
prefix = "ITERATION"
icon = "◆"
agents = ["build"]
authorship = "generated"
lifecycle = { states = ["draft", "review", "accepted", "in-progress", "complete", "rejected", "superseded"], edges = [{ from = "draft", to = "review" }, { from = "review", to = "accepted" }, { from = "review", to = "rejected" }, { from = "accepted", to = "in-progress" }, { from = "in-progress", to = "complete" }, { from = "*", to = "superseded" }] }

[[types]]
name = "adr"
plural = "adrs"
dir = "docs/adrs"
prefix = "ADR"
icon = "■"
authorship = "generated"
lifecycle = { states = ["draft", "review", "accepted", "in-progress", "complete", "rejected", "superseded"], edges = [{ from = "draft", to = "review" }, { from = "review", to = "accepted" }, { from = "review", to = "rejected" }, { from = "accepted", to = "in-progress" }, { from = "in-progress", to = "complete" }, { from = "*", to = "superseded" }] }

[[types]]
name = "audit"
plural = "audits"
dir = "docs/audits"
prefix = "AUDIT"
icon = "🔍"
authorship = "generated"
lifecycle = { states = ["draft", "review", "accepted", "in-progress", "complete", "rejected", "superseded"], edges = [{ from = "draft", to = "review" }, { from = "review", to = "accepted" }, { from = "review", to = "rejected" }, { from = "accepted", to = "in-progress" }, { from = "in-progress", to = "complete" }, { from = "*", to = "superseded" }] }

[[types]]
name = "bug"
plural = "bugs"
dir = "docs/bugs"
prefix = "BUG"
icon = "🐛"
intent = "Report an observed defect — expected vs actual with repro steps — and track it to resolution."
numbering = "incremental"
subdirectory = false
store = "filesystem"
singleton = false
agents = []
authorship = "assisted"
lifecycle = { states = ["reported", "triaged", "in-progress", "fixed", "wontfix"], edges = [{ from = "reported", to = "triaged" }, { from = "triaged", to = "in-progress" }, { from = "in-progress", to = "fixed" }, { from = "reported", to = "wontfix" }, { from = "triaged", to = "wontfix" }] }

[[types.attributes]]
name = "priority"
kind = "enum"
values = ["low", "medium", "high"]

[[types.attributes]]
name = "estimate"
kind = "int"

[[types.attributes]]
name = "due"
kind = "date"

[[relationships]]
name = "implements"
inverse = "implemented-by"

[[relationships]]
name = "supersedes"
inverse = "superseded-by"

[[relationships]]
name = "blocks"
inverse = "blocked-by"
github_native = "dependency"

[[relationships]]
name = "related-to"

[[relationships]]
name = "targets"
inverse = "targeted-by"
github_native = "milestone"

[[relationships]]
name = "member-of"
inverse = "has-member"
github_native = "membership"

[agents]
interactive = 'opencode run "$LAZYSPEC_PROMPT"'

[github]
repo = 'jkaloger/lazyspec'

[templates]
dir = ".lazyspec/templates"

[naming]
pattern = "{type}-{n:03}-{title}.md"

[tui.statusbar]
left = ["mode", "git_branch"]
right = ["version", "help_hint"]

[[edges]]
name = "stories-need-rfcs"
from = "story"
to = "rfc"
via = ["implements", "targets"]
required = "warning"
traversal = "chain"

[[edges]]
name = "iterations-need-stories"
from = "iteration"
to = "story"
via = ["implements", "targets"]
required = "error"
traversal = "chain"

[[edges]]
name = "adrs-need-relations"
from = "adr"
to = "*"
via = "*"
required = "error"

[[edges]]
name = "implements-traversal"
from = "*"
to = "*"
via = "implements"
traversal = "chain"

[[edges]]
name = "related-to-traversal"
from = "*"
to = "*"
via = "related-to"
traversal = "related"

[[edges]]
name = "targets-traversal"
from = "*"
to = "*"
via = "targets"
traversal = "chain"

[governs]
scope = [
  "src/cli/**/*.rs",
  "src/tui/**/*.rs",
  "src/engine/refs/**/*.rs",
  "src/engine/store/**/*.rs",
  "src/engine/ops/fix/**/*.rs",
]
unowned = "error"

```

### Graceful Degradation

| Scenario | Behaviour |
|----------|-----------|
| Remote unreachable | Daemon continues locally. Metadata push retries on next interval. Claims fail if they require remote (configurable). |
| Daemon not running | TUI shows read-only agent history from refs. `lazyspec assign` auto-starts the daemon. |
| Claude binary missing | Daemon logs error on assign attempt, does not crash. |
| Agent process crashes | Daemon detects via waitpid, admin-releases lease, marks agent as failed, pushes metadata. |
| Socket connection lost | TUI reconnects on next poll cycle. Missed events are recoverable from agent metadata refs. |

## Stories

1. Daemon lifecycle -- background process management (fork, PID file, socket bind, signal handling, logging). `lazyspec daemon start/stop/status` subcommands. No agent spawning yet.

2. Agent spawning and supervision -- daemon spawns Claude processes with stream-json, reads stdout, manages child process lifecycle. Process monitoring, crash detection, exit status handling. Context generation via `lazyspec context`.

3. Work assignment -- `lazyspec assign` CLI command that talks to daemon over socket. Claim integration with [[RFC-035|RFC-035-git-ref-document-storage-with-lease-based-claiming]] locks. Heartbeat timer for held leases.

4. Agent metadata refs -- `refs/lazyspec/agents/{session-id}` commit chain. Metadata struct, ref creation/update, periodic push to remote. `lazyspec agents` CLI to list status.

5. IPC protocol -- socket message format, subscribe/unsubscribe, event multiplexing from agent processes to connected clients. Error handling and reconnection.

6. TUI agents view overhaul -- two-panel layout, live streaming output rendering, agent list with status indicators, keybindings for assign/cancel/restart. Daemon connection management and offline fallback.

7. Watch mode -- `--watch` flag for auto-assignment. Poll for unclaimed iterations, concurrency control, configurable intervals.

---

## Relations

**Related to**

- 🟢 [[RFC-035|RFC-035-git-ref-document-storage-with-lease-based-claiming]] Git Ref Task Coordination

**Superseded by**

- ⚫ [[RFC-041|RFC-041-agent-orchestration-daemon-revised]] ~~Agent Orchestration Daemon (revised)~~

**Supersedes**

- ⚫ [[RFC-016|RFC-016-init-agents-from-tui]] ~~Init agents from tui~~

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_016["RFC-016 Init agents from tui"]
  RFC_035["RFC-035 Git Ref Task Coordination"]
  RFC_036["RFC-036 Agent Orchestration Daemon"]
  RFC_041["RFC-041 Agent Orchestration Daemon (revised)"]
  RFC_036 -->|supersedes| RFC_016
  RFC_036 -->|related-to| RFC_035
  RFC_041 -->|supersedes| RFC_036
  style RFC_036 stroke-width:3px
```

</details>

<sub>Source: [docs/rfcs/RFC-036-agent-orchestration-daemon.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/rfcs/RFC-036-agent-orchestration-daemon.md) · mirror, do not edit here</sub>
