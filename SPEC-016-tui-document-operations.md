# SPEC-016 — TUI Document Operations

🟡 `draft` · [[spec|Specs]] · 2026-03-25 · jkaloger · edited 2026-03-27
[[#tui|Tag-tui]] [[#overlays|Tag-overlays]] [[#forms|Tag-forms]]

> **Related to** [[STORY-006|STORY-006-create-form-ui-and-input-handling]] Create Form UI and Input Handling 🟢
>
> **Related to** [[STORY-007|STORY-007-document-creation-on-submit]] Document Creation on Submit 🟢
>
> **Related to** [[STORY-008|STORY-008-delete-confirmation-dialog]] Delete Confirmation Dialog 🟢
>
> **Related to** [[STORY-016|STORY-016-status-picker]] Status Picker 🟢
>
> **Related to** [[STORY-046|STORY-046-tui-warnings-panel]] TUI warnings panel 🟢
>
> **Related to** [[STORY-073|STORY-073-tui-async-document-creation]] TUI async document creation 🟢

## Summary

The TUI provides six modal overlay dialogs for document lifecycle operations: creating documents, deleting documents, changing status, adding relations, reviewing warnings, and triggering the fix command. Each overlay is an independent state machine stored as a struct on `App`, activated by a keybinding and dismissed with Escape or a confirm action. All overlays render as centered popups using ratatui's `Clear` widget to punch through the underlying dashboard.

## Create Form

**src/tui/state/forms.rs** @ `7b2e5ae` (CreateForm)
```rust
pub struct CreateForm {
    pub active: bool,
    pub doc_type: DocType,
    pub focused_field: FormField,
    pub title: String,
    pub author: String,
    pub tags: String,
    pub related: String,
    pub error: Option<String>,
    pub loading: bool,
    pub status_message: Option<String>,
    pub state: crate::spinners::SpinnerState,
    /// When set, the event loop auto-dismisses the overlay once this deadline
    /// passes. Used to hold the success face on screen briefly before teardown
    /// so a create that finishes instantly still renders its success frame.
    pub dismiss_at: Option<std::time::Instant>,
}
```

The create form opens when the user presses `n` from normal mode. `open_create_form` resets the form state and sets `doc_type` to the currently selected type in the type panel.

**src/tui/state/app.rs** @ `7b2e5ae` (open_create_form)
```rust
pub fn open_create_form(&mut self) {
        self.create_form.reset();
        self.create_form.active = true;
        self.create_form.doc_type = self.current_type().clone();
    }
```

The form presents four fields: Title, Author, Tags, and Related. Field focus cycles with Tab (forward) and Shift+Tab (backward) through the `FormField` enum, which defines the order Title, Author, Tags, Related. Each field is a plain `String`; text input appends characters and backspace pops. The focused field's label renders in cyan with a trailing underscore cursor.

**src/tui/state/forms.rs** @ `7b2e5ae` (FormField)
```rust
pub enum FormField {
    Title,
    Author,
    Tags,
    Related,
}
```

On Enter, `submit_create_form` validates that the title is non-empty and that any relation string resolves to an existing document. Tags are parsed as a comma-separated string. Relations accept the format `type:ID` (e.g. `implements:RFC-001`) or a bare ID that defaults to `related-to`. If the document type uses `NumberingStrategy::Reserved`, the submission spawns a background thread that performs the git remote operations and sends `AppEvent::CreateProgress` messages back through the channel. The form enters a loading state where inputs are disabled and a status message (e.g. "Querying remote for latest tag...") replaces the footer. Non-reserved types submit synchronously on the main thread.

**src/tui/state/app.rs** @ `7b2e5ae` (submit_create_form)
```rust
pub fn submit_create_form(&mut self, root: &Path, config: &Config) -> Result<()> {
        let title = self.create_form.title.trim().to_string();
        if title.is_empty() {
            self.create_form.error = Some("Title is required".to_string());
            return Err(anyhow!("Title is required"));
        }

        let doc_type_str = self.create_form.doc_type.to_string().to_lowercase();

        let author = if self.create_form.author.trim().is_empty() {
            "unknown".to_string()
        } else {
            self.create_form.author.trim().to_string()
        };

        let relations = match self.parse_relations() {
            Ok(r) => r,
            Err(e) => {
                self.create_form.error = Some(e.to_string());
                return Err(e);
            }
        };

        let tags_str = self.create_form.tags.trim().to_string();

        let type_def = config.type_by_name(&doc_type_str);
        let is_reserved = type_def
            .map(|td| matches!(td.numbering, NumberingStrategy::Reserved))
            .unwrap_or(false);

        if is_reserved {
            let root = root.to_path_buf();
            let config = config.clone();
            let doc_type_str = doc_type_str.clone();
            let title = title.clone();
            let author = author.clone();
            let tags_str = tags_str.clone();
            let relations = relations.clone();
            let tx = self.event_tx.clone();
            let doc_type = self.create_form.doc_type.clone();

            self.create_form.loading = true;
            self.create_form.state = crate::spinners::SpinnerState::Loading;
            self.create_form.status_message = Some("Reserving...".to_string());
            let _ = self.event_tx.send(AppEvent::CreateStarted);

            std::thread::spawn(move || {
                let thread_fs = crate::engine::fs::RealFileSystem;
                let progress_tx = tx.clone();
                let result = (|| -> Result<CreateResult, String> {
                    let store = Store::load(&root, &config).map_err(|e| e.to_string())?;
                    let path = crate::engine::ops::create::run(
                        &root,
                        &config,
                        &store,
                        &doc_type_str,
                        &title,
                        &author,
                        &crate::engine::git_ref::GitCli,
                        |p| {
                            let message = match &p {
                                ReservationProgress::QueryingRemote => {
                                    "Querying remote for latest tag...".to_string()
                                }
                                ReservationProgress::PushAttempt {
                                    attempt,
                                    max,
                                    candidate,
                                } => {
                                    format!(
                                        "Push attempt {}/{} for candidate {}...",
                                        attempt, max, candidate
                                    )
                                }
                                ReservationProgress::PushRejected { candidate } => {
                                    format!(
                                        "Push rejected for candidate {}, retrying...",
                                        candidate
                                    )
                                }
                                ReservationProgress::Reserved { number } => {
                                    format!("Reserved number {}", number)
                                }
                            };
                            let state = p.spinner_state();
                            let _ = progress_tx.send(AppEvent::CreateProgress { message, state });
                        },
                    )
                    .map_err(|e| e.to_string())?;

                    let relative = path.strip_prefix(&root).unwrap_or(&path).to_path_buf();
                    let relative_str = relative.to_string_lossy().to_string();

                    if !tags_str.is_empty() {
                        let tags: Vec<String> = tags_str
                            .split(',')
                            .map(|t| t.trim().to_string())
                            .filter(|t| !t.is_empty())
                            .collect();
                        update_tags(&root, &config, &relative, &tags, &thread_fs)
                            .map_err(|e| e.to_string())?;
                    }

                    if !relations.is_empty() {
                        let store = Store::load(&root, &config).map_err(|e| e.to_string())?;
                        for (rel_type, target_path) in &relations {
                            crate::engine::ops::link::link_with_config(
                                &root,
                                &store,
                                &relative_str,
                                rel_type,
                                &target_path.to_string_lossy(),
                                &thread_fs,
                                Some(&config),
                            )
                            .map_err(|e| e.to_string())?;
                        }
                    }

                    Ok(CreateResult {
                        path: relative,
                        doc_type,
                    })
                })();

                let _ = tx.send(AppEvent::CreateComplete { result });
            });

            return Ok(());
        }

        let path = crate::engine::ops::create::run(
            root,
            config,
            &self.store,
            &doc_type_str,
            &title,
            &author,
            &crate::engine::git_ref::GitCli,
            |_| {},
        )?;
        let relative = path.strip_prefix(root).unwrap_or(&path).to_path_buf();
        let relative_str = relative.to_string_lossy().to_string();

        if !tags_str.is_empty() {
            let tags: Vec<String> = tags_str
                .split(',')
                .map(|t| t.trim().to_string())
                .filter(|t| !t.is_empty())
                .collect();
            update_tags(root, config, &relative, &tags, &*self.fs)?;
        }

        // Reload the store before applying relations so the new doc is resolvable
        let _ = self.store.reload_file(root, &relative, &*self.fs);

        // Apply relations
        for (rel_type, target_path) in &relations {
            crate::engine::ops::link::link_with_config(
                root,
                &self.store,
                &relative_str,
                rel_type,
                &target_path.to_string_lossy(),
                &*self.fs,
                Some(config),
            )?;
        }

        // Reload again to pick up the relation changes
        let _ = self.store.reload_file(root, &relative, &*self.fs);
        self.filtered_docs_cache = None;

        let doc_type = self.create_form.doc_type.clone();
        if let Some(type_idx) = self.doc_types.iter().position(|t| *t == doc_type) {
            self.selected_type = type_idx;
            self.build_doc_tree();
            if let Some(doc_idx) = self.doc_tree.iter().position(|n| n.path == relative) {
                self.selected_doc = doc_idx;
            }
        }

        self.close_create_form();
        self.gh_issue_map_stale = true;
        self.recompute_unpushed_count(config);
        Ok(())
    }
```

On success, the form closes and the TUI navigates to the new document by selecting its type and scrolling to its position in the doc tree. On failure, the form re-enables inputs and displays the error inline.

## Delete Confirmation

**src/tui/state/forms.rs** @ `7b2e5ae` (DeleteConfirm)
```rust
pub struct DeleteConfirm {
    pub active: bool,
    pub doc_path: PathBuf,
    pub doc_title: String,
    pub references: Vec<(String, PathBuf)>,
}
```

Pressing `d` with a document selected calls `open_delete_confirm`, which pre-fetches all documents that reference the target via `store.referenced_by()`. The dialog displays the document title and, if references exist, lists each referencing document with its relation type. If no references exist, the references section is omitted entirely. The popup height adjusts dynamically based on reference count.

**src/tui/state/app.rs** @ `7b2e5ae` (confirm_delete)
```rust
pub fn confirm_delete(&mut self, root: &Path, config: &Config) -> Result<()> {
        let doc_path = self.delete_confirm.doc_path.clone();
        let doc_path_str = doc_path.to_string_lossy().to_string();
        crate::engine::ops::delete::run_with_config(
            root,
            &self.store,
            &doc_path_str,
            Some(config),
            &*self.git,
        )?;
        self.store.remove_file(&doc_path);
        self.filtered_docs_cache = None;

        self.close_delete_confirm();
        self.build_doc_tree();
        self.clamp_selected_doc();
        self.recompute_unpushed_count(config);
        Ok(())
    }
```

Enter delegates to `cli::delete::run()`, removes the document from the store, rebuilds the doc tree, and clamps the selection index to stay in bounds. Escape cancels without modification.

## Status Picker

**src/tui/state/forms.rs** @ `7b2e5ae` (StatusPicker)
```rust
pub struct StatusPicker {
    pub active: bool,
    pub selected: usize,
    pub doc_path: PathBuf,
    /// The selected document's type lifecycle states, in declared order. The
    /// picker lists and writes back from this rather than a hardcoded set.
    pub states: Vec<String>,
    pub error: Option<String>,
}
```

The status picker opens with `s` and lists all five statuses: Draft, Review, Accepted, Rejected, Superseded. The current document's status is pre-selected by index. Each status renders in its assigned color (yellow for Draft, blue for Review, green for Accepted, red for Rejected, gray for Superseded). Navigation uses `j`/`k`. Enter writes the new status to the document's frontmatter via `cli::update::run()`, reloads the store, and closes the picker.

**src/tui/state/app.rs** @ `7b2e5ae` (confirm_status_change)
```rust
pub fn confirm_status_change(&mut self, root: &Path, config: &Config) -> Result<()> {
        let status = match self.status_picker.states.get(self.status_picker.selected) {
            Some(s) => Status::new(s),
            None => return Err(anyhow!("invalid status index")),
        };
        let doc_path = self.status_picker.doc_path.clone();
        let doc_path_str = doc_path.to_string_lossy().to_string();

        let outcome = match crate::engine::ops::update::run_with_config(
            &self.hook_env,
            root,
            &self.store,
            &doc_path_str,
            &[("status", &status.to_string())],
            config,
            &*self.git,
        ) {
            Ok(outcome) => outcome,
            Err(e) => {
                self.status_picker.error = Some(e.to_string());
                return Err(e);
            }
        };
        for path in &outcome.touched {
            self.store.reload_file(root, path, &*self.fs)?;
        }
        self.filtered_docs_cache = None;
        self.build_doc_tree();
        self.status_picker.error = None;
        self.close_status_picker();
        if !outcome.findings.is_empty() {
            let lines: Vec<String> = outcome.findings.iter().map(|f| f.to_string()).collect();
            self.open_message = Some(lines.join("\n"));
        }
        self.recompute_unpushed_count(config);
        Ok(())
    }
```

The picker is available in both Types and Filters view modes. If no document is selected, the keybinding is a no-op.

## Link Editor

**src/tui/state/forms.rs** @ `7b2e5ae` (LinkEditor)
```rust
pub struct LinkEditor {
    pub active: bool,
    pub doc_path: PathBuf,
    pub rel_type_index: usize,
    pub query: String,
    pub results: Vec<PathBuf>,
    pub selected: usize,
    pub error: Option<String>,
    /// Set when the viewed doc lives in a store that can never be the source of
    /// a relation (a `github-milestones` doc). The editor offers no relation
    /// types and the overlay shows an empty-state message instead of candidates.
    pub source_blocked: bool,
}
```

The link editor opens with `r` and provides two controls: a relation type selector and a search field. The relation type cycles through `implements`, `supersedes`, `blocks`, and `related-to` (the `REL_TYPES` constant sourced from `RelationType::ALL_STRS`) via Tab. The search field filters all documents in the store by matching the lowercased query against each document's `ID: Title` string. Results update live on each keystroke via `update_link_search`, which excludes the source document and sorts alphabetically. The selected result is highlighted with `>` prefix and cyan bold styling. If no documents match, "(no matches)" is displayed.

**src/tui/state/app.rs** @ `7b2e5ae` (confirm_link)
```rust
pub(crate) fn confirm_link(&mut self, root: &Path, config: &Config) -> Result<()> {
        let selected = self.link_editor.selected;
        let target_path = match self.link_editor.results.get(selected) {
            Some(p) => p.clone(),
            None => return Ok(()),
        };
        let from = self.link_editor.doc_path.to_string_lossy().to_string();
        let to = target_path.to_string_lossy().to_string();
        let rel_type = self
            .rel_types
            .get(self.link_editor.rel_type_index)
            .map(|s| s.as_str())
            .unwrap_or("related-to")
            .to_string();

        let outcome = match crate::engine::ops::link::link_with_config(
            root,
            &self.store,
            &from,
            &rel_type,
            &to,
            &*self.fs,
            Some(config),
        ) {
            Ok(o) => o,
            Err(e) => {
                self.link_editor.error = Some(e.to_string());
                return Err(e);
            }
        };
        // Inverse keywords flip direction, so the modified file is the target,
        // not the viewed doc. Reload whichever file actually changed.
        self.store.reload_file(root, &outcome.source, &*self.fs)?;
        self.filtered_docs_cache = None;
        self.build_doc_tree();
        self.link_editor.error = None;
        self.close_link_editor();
        self.recompute_unpushed_count(config);
        Ok(())
    }
```

Enter calls `cli::link::link()` to write the relation into the source document's frontmatter, reloads the store, and closes the editor.

## Warnings Panel

The warnings panel toggles with `w` and aggregates three sources: parse errors from the store, validation errors, and validation warnings. The `total_warnings_count` method sums all three. Each entry renders as two lines: the file path or error message on the first line, and a description on the second. Parse errors show in yellow, validation errors in red, validation warnings in yellow. The list is scrollable with `j`/`k`.

When no warnings exist, the panel shows either "No warnings" or the output of the most recent fix run.

## Fix Integration

Pressing `f` inside the warnings panel sets `fix_request = true`. The event loop picks this up on the next tick, runs `cli::fix::run_human()` against all parse error paths, reloads the store, refreshes validation, and stores the fix output in `fix_result` for display. This is a synchronous operation that blocks the event loop for the duration of the fix.

---

## Relations

**Related to**

- 🟢 [[STORY-006|STORY-006-create-form-ui-and-input-handling]] Create Form UI and Input Handling
- 🟢 [[STORY-007|STORY-007-document-creation-on-submit]] Document Creation on Submit
- 🟢 [[STORY-008|STORY-008-delete-confirmation-dialog]] Delete Confirmation Dialog
- 🟢 [[STORY-016|STORY-016-status-picker]] Status Picker
- 🟢 [[STORY-046|STORY-046-tui-warnings-panel]] TUI warnings panel
- 🟢 [[STORY-073|STORY-073-tui-async-document-creation]] TUI async document creation

<details><summary>Graph</summary>

```mermaid
graph LR
  SPEC_016["SPEC-016 TUI Document Operations"]
  STORY_006["STORY-006 Create Form UI and Input Handling"]
  STORY_007["STORY-007 Document Creation on Submit"]
  STORY_008["STORY-008 Delete Confirmation Dialog"]
  STORY_016["STORY-016 Status Picker"]
  STORY_046["STORY-046 TUI warnings panel"]
  STORY_073["STORY-073 TUI async document creation"]
  SPEC_016 -->|related-to| STORY_006
  SPEC_016 -->|related-to| STORY_007
  SPEC_016 -->|related-to| STORY_008
  SPEC_016 -->|related-to| STORY_016
  SPEC_016 -->|related-to| STORY_046
  SPEC_016 -->|related-to| STORY_073
  style SPEC_016 stroke-width:3px
```

</details>

<sub>Source: [docs/specs/SPEC-016-tui-document-operations.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/specs/SPEC-016-tui-document-operations.md) · mirror, do not edit here</sub>
