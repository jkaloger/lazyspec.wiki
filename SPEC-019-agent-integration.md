# SPEC-019 — Agent Integration

🟡 `draft` · [[spec|Specs]] · 2026-03-25 · jkaloger · edited 2026-03-27
[[#tui|Tag-tui]] [[#agent|Tag-agent]] [[#claude|Tag-claude]]

> **Implements** [[STORY-051|STORY-051-agent-invocation-from-tui]] ~~Agent invocation from TUI~~ ⚫
>
> **Implements** [[STORY-052|STORY-052-agent-management-screen]] Agent management screen 🟢
>
> **Implements** [[STORY-053|STORY-053-custom-agent-prompts]] ~~Custom agent prompts~~ ⚫

## Summary

The agent integration subsystem allows users to spawn headless Claude CLI sessions from within the TUI. It is gated behind the `agent` Cargo feature flag: all related structs, view modes, key handlers, and rendering functions are compiled conditionally via `#[cfg(feature = "agent")]`. When disabled, the TUI compiles and runs without any agent-related code paths.

## Agent Spawner

**src/tui/agent.rs** @ `021d597` (AgentSpawner)
```rust
pub struct AgentSpawner {
    running: Vec<(String, Child)>,
    pub records: Vec<AgentRecord>,
    runner: Arc<dyn AgentRunner>,
    history_dir: PathBuf,
}
```

`AgentSpawner` owns a list of running child processes and their corresponding records. On construction it loads all persisted records from disk via `load_all_records`. The `spawn` method launches a new `claude` process with `Command::new("claude")`, passing `-p <prompt>`, `--session-id <uuid>`, and `--allowedTools Read,Edit,Write,Bash(lazyspec *)`. All three stdio handles (stdin, stdout, stderr) are set to `Stdio::null()`, so the subprocess runs fully headless and does not compete with the TUI for terminal access.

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

Each spawn generates a UUID v4 session ID and creates an `AgentRecord` containing the session ID, document title, document path, action name, status, and timestamps. The record is immediately persisted to disk and pushed onto the in-memory `records` vec.

## Completion Polling

**src/tui/agent.rs** @ `021d597` (AgentStatus)
```rust
pub enum AgentStatus {
    Running,
    Complete,
    Failed,
}
```

The event loop calls `poll_finished` on every tick (approximately every 16ms). This method iterates the `running` vec and calls `try_wait()` on each `Child`. A successful exit maps to `AgentStatus::Complete`; a non-zero exit or an error maps to `AgentStatus::Failed`. Finished processes are removed from the `running` vec, and their on-disk records are updated with the new status and a `finished_at` timestamp via `update_record_status`.

## Record Persistence

Records are stored as individual JSON files in `~/.lazyspec/agents/`, named `{session_id}.json`. The directory is created lazily by `agent_history_dir`. `load_all_records` reads every `.json` file in the directory, skips any that fail to deserialize, and returns records sorted by `started_at` in descending order. `save_record` writes a pretty-printed JSON file. `update_record_status` reads, patches, and rewrites the file for a given session ID.

## Built-in Prompts

> [unresolved: src/tui/agent.rs#build_expand_prompt]

The "Expand document" prompt instructs the agent to flesh out sparse sections of a document while preserving YAML frontmatter. It embeds the full document content and the file path, and directs the agent to use the Edit tool for in-place modification.

> [unresolved: src/tui/agent.rs#build_create_children_prompt]

The "Create children" prompt instructs the agent to generate child documents using `lazyspec create {child_type}`. The child type is derived from the project's `ParentChild` validation rules in config. If no rule maps the selected document's type to a child type, the action is not offered.

## Custom Prompt Input

**src/tui/views/overlays.rs** @ `021d597` (draw_agent_dialog)
```rust
pub fn draw_agent_dialog(f: &mut Frame, app: &App) {
    let area = f.area();
    let dialog = &app.agent_dialog;

    if let Some(ref buffer) = dialog.text_input {
        let popup_width = (area.width * 50 / 100)
            .max(30)
            .min(area.width.saturating_sub(4));
        let popup_height = 6u16.min(area.height.saturating_sub(4));
        let x = (area.width.saturating_sub(popup_width)) / 2;
        let y = (area.height.saturating_sub(popup_height)) / 2;
        let popup_area = Rect::new(x, y, popup_width, popup_height);

        f.render_widget(Clear, popup_area);

        let title = format!(" Custom Prompt — {} ", dialog.doc_title);
        let lines = vec![
            Line::from(""),
            Line::from(vec![
                Span::styled("  > ", Style::default().fg(Color::Cyan)),
                Span::raw(format!("{}_", buffer)),
            ]),
            Line::from(""),
            Line::from(vec![
                Span::styled("  Enter", Style::default().fg(Color::DarkGray)),
                Span::raw(" submit  "),
                Span::styled("Esc", Style::default().fg(Color::DarkGray)),
                Span::raw(" back"),
            ]),
        ];

        let paragraph = Paragraph::new(lines).block(
            Block::default()
                .borders(Borders::ALL)
                .border_type(BorderType::Rounded)
                .border_style(Style::default().fg(Color::Cyan))
                .title(title),
        );
        f.render_widget(paragraph, popup_area);
        return;
    }

    let action_count = dialog.actions.len() as u16;
    let missing_lines = if dialog.missing.is_empty() { 0 } else { 1 };
    let content_height = action_count + missing_lines + 2;
    let popup_width = (area.width * 40 / 100)
        .max(20)
        .min(area.width.saturating_sub(4));
    let popup_height = content_height.min(area.height.saturating_sub(4));
    let x = (area.width.saturating_sub(popup_width)) / 2;
    let y = (area.height.saturating_sub(popup_height)) / 2;
    let popup_area = Rect::new(x, y, popup_width, popup_height);

    f.render_widget(Clear, popup_area);

    let mut items: Vec<ListItem> = dialog
        .actions
        .iter()
        .map(|action| ListItem::new(action_label(action)))
        .collect();

    // Render-only footer: the named-but-missing templates. It is NOT part of
    // `dialog.actions`, so Up/Down/Enter (which clamp to actions.len()) never land
    // on it.
    if !dialog.missing.is_empty() {
        items.push(ListItem::new(Line::from(Span::styled(
            format!("  ! missing templates: {}", dialog.missing.join(", ")),
            Style::default().fg(Color::DarkGray),
        ))));
    }

    let title = format!(" Agent Actions \u{2014} {} ", dialog.doc_title);

    let list = List::new(items)
        .block(
            Block::default()
                .borders(Borders::ALL)
                .border_type(BorderType::Rounded)
                .border_style(Style::default().fg(Color::Cyan))
                .title(title),
        )
        .highlight_style(Style::default().add_modifier(Modifier::REVERSED));

    let mut state = ListState::default().with_selected(Some(dialog.selected_index));
    f.render_stateful_widget(list, popup_area, &mut state);
}
```

When the user selects "Custom prompt" from the agent dialog, the dialog transitions to a text input state. The `AgentDialog` struct's `text_input` field switches from `None` to `Some(String::new())`. On submit, the user's text is combined with the document content into a prompt of the form "Here is the document:\n\n{content}\n\nUser request: {input}" and spawned as a new agent.

## Agent Dialog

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

The agent dialog is a modal overlay activated by pressing `a` on a selected document in Types view. It populates its `actions` vec with "Expand document" and "Custom prompt" unconditionally, and adds "Create children" only when the document's type has a matching `ParentChild` rule in config. Navigation uses Up/Down arrows with wrapping. Esc closes the dialog. The dialog is rendered as a `List` widget with `REVERSED` highlight style.

## Agents Screen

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

The agents screen is a dedicated `ViewMode::Agents` variant, reachable by cycling views with the backtick key. It renders a `Table` with columns for status icon, truncated session ID, document title, action, and start time. Status icons are: yellow `●` for running, green `✔` for complete, red `✘` for failed. When no records exist, a centered empty-state message is shown. A footer displays keybindings for `e` (open document), `r` (resume session), and backtick (switch view).

## Session Resume

**src/tui/views/keys.rs** @ `021d597` (handle_agents_key)
```rust
fn handle_agents_key(&mut self, code: KeyCode, modifiers: KeyModifiers) {
        let record_count = self.agent_spawner.records.len();

        if modifiers.contains(KeyModifiers::CONTROL) {
            match code {
                KeyCode::Char('d') => {
                    let jump = self.doc_list_height / 2;
                    self.agent_selected_index =
                        (self.agent_selected_index + jump).min(record_count.saturating_sub(1));
                }
                KeyCode::Char('u') => {
                    let jump = self.doc_list_height / 2;
                    self.agent_selected_index = self.agent_selected_index.saturating_sub(jump);
                }
                _ => {}
            }
            return;
        }

        match code {
            KeyCode::Char('j') | KeyCode::Down => {
                self.agent_selected_index =
                    (self.agent_selected_index + 1).min(record_count.saturating_sub(1));
            }
            KeyCode::Char('k') | KeyCode::Up => {
                self.agent_selected_index = self.agent_selected_index.saturating_sub(1);
            }
            KeyCode::Char('e') => {
                if record_count > 0 {
                    let doc_path = &self.agent_spawner.records[self.agent_selected_index].doc_path;
                    self.editor_request = Some(self.store.root.join(doc_path));
                }
            }
            KeyCode::Char('r') => {
                if record_count > 0 {
                    let record = &self.agent_spawner.records[self.agent_selected_index];
                    if record.status != AgentStatus::Running {
                        self.resume_request = Some(record.session_id.clone());
                    }
                }
            }
            KeyCode::Char('q') => {
                self.should_quit = true;
            }
            KeyCode::Char('`') => {
                self.cycle_mode();
            }
            KeyCode::Char('5') => {
                self.enter_settings();
            }
            KeyCode::Char('?') => {
                self.show_help = true;
                self.help_scroll = 0;
            }
            _ => {}
        }
    }
```

Pressing `r` on a non-running agent record in the agents screen sets `resume_request` to that record's session ID. The event loop then leaves alternate screen, disables raw mode, runs `claude --resume <session_id>` as a blocking subprocess, and re-enters alternate screen on return. After resume, the store is fully reloaded to pick up any changes the agent made.

## Key Handling

**src/tui/views/keys.rs** @ `021d597` (handle_agent_dialog_key)
```rust
fn handle_agent_dialog_key(&mut self, code: KeyCode, config: &Config) {
        use crate::tui::state::forms::AgentAction;

        if self.agent_dialog.text_input.is_some() {
            self.handle_agent_text_input_key(code);
            return;
        }

        match code {
            KeyCode::Esc => {
                self.agent_dialog.active = false;
            }
            KeyCode::Up => {
                if self.agent_dialog.selected_index > 0 {
                    self.agent_dialog.selected_index -= 1;
                } else {
                    self.agent_dialog.selected_index =
                        self.agent_dialog.actions.len().saturating_sub(1);
                }
            }
            KeyCode::Down => {
                if self.agent_dialog.actions.is_empty() {
                    return;
                }
                self.agent_dialog.selected_index =
                    (self.agent_dialog.selected_index + 1) % self.agent_dialog.actions.len();
            }
            KeyCode::Enter => {
                let action = match self
                    .agent_dialog
                    .actions
                    .get(self.agent_dialog.selected_index)
                    .cloned()
                {
                    Some(a) => a,
                    None => return,
                };

                match action {
                    AgentAction::Custom => {
                        // Full Custom spawn is the next unit; just open the input.
                        self.agent_dialog.text_input = Some(String::new());
                    }
                    AgentAction::Template(prompt) => {
                        use crate::engine::prompt::RunMode;
                        match prompt.mode {
                            RunMode::Headless => {
                                // Existing slice-4 path (AgentSpawner/AgentRunner, records AgentRecord).
                                let doc_path = self.agent_dialog.doc_path.clone();
                                let doc_title = self.agent_dialog.doc_title.clone();
                                self.agent_dialog.active = false;

                                let doc = match self.store.get(&doc_path).cloned() {
                                    Some(d) => d,
                                    None => return,
                                };

                                let ctx = match crate::engine::prompt::build_render_context(
                                    &self.store,
                                    &doc,
                                    &*self.fs,
                                ) {
                                    Ok(c) => c,
                                    Err(_) => return,
                                };

                                let rendered = match crate::engine::prompt::render(&prompt, &ctx) {
                                    Ok(r) => r,
                                    Err(_) => return,
                                };

                                let full_path = self.store.root.join(&doc_path);
                                let _ = self.agent_spawner.spawn(
                                    &rendered,
                                    prompt.allowed_tools.as_deref(),
                                    &full_path,
                                    &doc_title,
                                    &prompt.name,
                                );
                            }
                            RunMode::Interactive => {
                                // Render the tmpl body for the doc (slice-2 render entrypoint).
                                let doc_path = self.agent_dialog.doc_path.clone();
                                let doc = match self.store.get(&doc_path).cloned() {
                                    Some(d) => d,
                                    None => return,
                                };
                                let ctx = match crate::engine::prompt::build_render_context(
                                    &self.store,
                                    &doc,
                                    &*self.fs,
                                ) {
                                    Ok(c) => c,
                                    Err(_) => return,
                                };
                                let rendered = match crate::engine::prompt::render(&prompt, &ctx) {
                                    Ok(r) => r,
                                    Err(_) => return,
                                };
                                self.agent_dialog.active = false;
                                self.interactive_request =
                                    Some(crate::tui::state::forms::InteractiveRequest {
                                        cmd: config.agents.interactive.clone().unwrap(),
                                        prompt: rendered,
                                        doc_path: self.store.root.join(&doc_path),
                                    });
                            }
                        }
                    }
                }
            }
            _ => {}
        }
    }
```

Agent key handling is split across three `#[cfg(feature = "agent")]` methods on `App`. `handle_agent_dialog_key` dispatches the action menu (Up/Down/Enter/Esc). If the selected action is "Custom prompt", it transitions to text input mode rather than spawning immediately. `handle_agent_text_input_key` handles character input, backspace, Esc (back to menu), and Enter (submit). `handle_agents_key` manages the agents screen with j/k navigation, Ctrl-d/u half-page jumps, `e` to open the document in `$EDITOR`, `r` to resume, and `q` to quit.

---

## Relations

**Implements**

- ⚫ [[STORY-051|STORY-051-agent-invocation-from-tui]] ~~Agent invocation from TUI~~
- 🟢 [[STORY-052|STORY-052-agent-management-screen]] Agent management screen
- ⚫ [[STORY-053|STORY-053-custom-agent-prompts]] ~~Custom agent prompts~~

<details><summary>Graph</summary>

```mermaid
graph LR
  SPEC_019["SPEC-019 Agent Integration"]
  STORY_051["STORY-051 Agent invocation from TUI"]
  STORY_052["STORY-052 Agent management screen"]
  STORY_053["STORY-053 Custom agent prompts"]
  SPEC_019 -->|implements| STORY_051
  SPEC_019 -->|implements| STORY_052
  SPEC_019 -->|implements| STORY_053
  style SPEC_019 stroke-width:3px
```

</details>

<sub>Source: [docs/specs/SPEC-019-agent-integration.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/specs/SPEC-019-agent-integration.md) · mirror, do not edit here</sub>
