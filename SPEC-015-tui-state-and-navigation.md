# SPEC-015 — TUI State and Navigation

🟡 `draft` · [[spec|Specs]] · 2026-03-25 · jkaloger · edited 2026-03-27
[[#tui|Tag-tui]] [[#state|Tag-state]] [[#navigation|Tag-navigation]]

> **Related to** [[STORY-009|STORY-009-flat-navigation-model]] Flat Navigation Model 🟢
>
> **Related to** [[STORY-012|STORY-012-mode-system-and-view-switching]] Mode System and View Switching 🟢
>
> **Related to** [[STORY-042|STORY-042-tui-expandable-tree-nodes]] TUI expandable tree nodes 🟢
>
> **Related to** [[STORY-048|STORY-048-scroll-padding-and-half-page-navigation]] Scroll padding and half-page navigation 🟢
>
> **Related to** [[STORY-015|STORY-015-graph-mode]] Graph Mode 🟢

## Summary

The TUI holds all runtime state in a single `App` struct. Navigation flows through a priority-based key dispatch chain, a cyclic `ViewMode` enum, and a flat document tree built from the store. This spec describes the structural invariants governing state, dispatch, and tree construction.

## App: The God-Struct

**src/tui/state/app.rs** @ `3131a15` (App)
```rust
pub struct App {
    pub fs: Box<dyn FileSystem>,
    /// The git seam every App-owned engine call reads through. Defaulted to the
    /// real CLI in `new` rather than taken as a parameter, so a test that needs
    /// determinism swaps the field (DICTUM-002/003: injected here in the TUI
    /// layer, never constructed in the engine).
    pub git: Box<dyn GitRefOps>,
    pub store: Store,
    pub selected_type: usize,
    pub selected_doc: usize,
    pub doc_types: Vec<DocType>,
    /// Graph-view pivot anchor: the whole-store forest, a type, or a tag. The
    /// TUI only selects the anchor; the re-rooting lives in `resolve_forest` /
    /// `resolve_forest_by_tag` (engine).
    pub graph_anchor: GraphAnchor,
    /// Active graph-view sibling sort column id (ITERATION-209): `path` (topo
    /// identity), `status`, or a declared attribute name. Seeded from
    /// `tui.graph.sort`. Cycled by `o`; presentation-only and sibling-scoped.
    pub graph_sort_col: String,
    /// Whether the active graph sort is reversed (toggled by `O`). Missing
    /// attribute values still sort last regardless.
    pub graph_sort_rev: bool,
    pub should_quit: bool,
    pub fullscreen_doc: bool,
    pub scroll_offset: u16,
    pub search_mode: bool,
    pub search_query: String,
    pub search_results: Vec<std::path::PathBuf>,
    pub search_selected: usize,
    /// True while a search request is in flight on the worker; the overlay
    /// renders a spinner until the matching-generation results land.
    pub search_pending: bool,
    /// Monotonic id stamped onto each dispatched search; results carrying an
    /// older generation are dropped so a slow search never overwrites a newer
    /// query's results.
    pub search_generation: u64,
    /// Sender to the background search worker (BUG-011). Like `event_tx`, a
    /// throwaway channel at construction; the event loop rebinds it when it
    /// spawns the worker, so state code just sends and ignores errors.
    pub search_tx: crossbeam_channel::Sender<SearchRequest>,
    /// The selected document's band once the worker answers (RFC-069 Decision
    /// 6). One slot for one selection, not a cache: it is cleared the moment
    /// [`App::request_staleness`] sees a new key, so a band can never be shown
    /// against a document it was not computed for.
    pub staleness: Option<Staleness>,
    /// Monotonic id stamped onto each dispatched computation; a result carrying
    /// an older generation is dropped, so a git subprocess that outlives its
    /// selection cannot repaint the badge.
    pub staleness_generation: u64,
    /// The `(path, reviewed)` the current slot belongs to, and the dedupe key
    /// that keeps a re-render from re-dispatching. `reviewed` is in the key
    /// because a TUI status change stamps it in place (STORY-274): keyed on
    /// path alone, the pre-stamp band would sit on screen until the cursor left
    /// the document and came back.
    pub staleness_key: Option<(PathBuf, Option<String>)>,
    /// Sender to the background staleness worker, rebound by the event loop
    /// exactly as `search_tx` is.
    pub staleness_tx: crossbeam_channel::Sender<StalenessRequest>,
    /// The last `stale` findings the background worker answered with
    /// (STORY-276), folded into the validation panel by
    /// [`App::fold_validation`] the way the gh fetch warnings beside them are.
    /// Unlike `staleness`, this one is a cache: it holds the previous answer
    /// while the next is being computed, so the panel does not flicker.
    pub background_findings: crate::engine::validation::ValidationResult,
    /// The `validate` hooks' findings from the last worker pass. The quick
    /// refresh folds these in and touches no hook, so the render path does no
    /// hook I/O (STORY-295 AC6).
    pub hook_findings: crate::engine::validation::ValidationResult,
    /// Monotonic id stamped onto each dispatched findings pass; an older
    /// result is dropped, so a slow pass cannot overwrite a newer one.
    pub background_findings_generation: u64,
    pub background_findings_tx: crossbeam_channel::Sender<BackgroundFindingsRequest>,
    /// Cloned into each findings request for the worker, and used directly by
    /// the status picker's transitions. `--no-hooks` lands here.
    pub hook_env: crate::engine::hooks::HookEnv,
    pub show_help: bool,
    pub help_scroll: u16,
    /// Maximum legal `help_scroll` for the current help content + viewport,
    /// written by `draw_help_overlay` each frame (render-feeds-state, like
    /// `doc_list_height`/`fullscreen_height`). 0 when the content fits.
    pub help_max_scroll: u16,
    pub preview_tab: PreviewTab,
    pub selected_relation: usize,
    pub create_form: CreateForm,
    pub delete_confirm: DeleteConfirm,
    pub status_picker: StatusPicker,
    pub link_editor: LinkEditor,
    pub provenance_editor: ProvenanceEditor,
    pub view_mode: ViewMode,
    pub graph_nodes: Vec<GraphNode>,
    pub graph_selected: usize,
    /// Top row of the graph viewport and its visible height, mirroring
    /// `doc_list_offset`/`doc_list_height` so the graph table scrolls with the
    /// same scrolloff padding via [`clamp_viewport_offset`]. `graph_list_height`
    /// is render-fed each frame by `draw_graph`.
    pub graph_offset: usize,
    pub graph_list_height: usize,
    pub editor_request: Option<PathBuf>,
    pub open_request: Option<OpenRequest>,
    pub open_message: Option<String>,
    pub filter_focused: FilterField,
    pub filter_status: Option<Status>,
    pub filter_tag: Option<String>,
    pub available_tags: Vec<String>,
    /// The union of every configured type's lifecycle states, in first-seen
    /// order. Drives the status filter cycle so custom DAGs are reachable.
    pub available_statuses: Vec<String>,
    pub type_icons: HashMap<String, String>,
    pub type_plurals: HashMap<String, String>,
    /// Declared part stems in template order, per type whose template is a
    /// directory (RFC-074), keyed by type name. Refreshed in `apply_config`
    /// from the real config -- never from `settings_buffer`, which can hold
    /// unsaved edits -- so `build_doc_tree`'s bundle rows (STORY-294) always
    /// reflect what is on disk, not a pending settings edit.
    pub bundle_part_order: HashMap<String, Vec<String>>,
    pub expanded_parents: HashSet<PathBuf>,
    pub wrap_mode: bool,
    pub doc_tree: Vec<DocListNode>,
    pub show_warnings: bool,
    pub warnings_selected: usize,
    pub validation_errors: Vec<String>,
    pub validation_warnings: Vec<String>,
    pub status_bar_warnings: Vec<String>,
    pub gh_fetch_warnings: Vec<String>,
    pub fix_request: bool,
    pub config_reload_request: bool,
    pub fix_result: Option<String>,
    pub doc_list_offset: usize,
    pub doc_list_height: usize,
    pub fullscreen_height: usize,
    pub expanded_body_cache: HashMap<PathBuf, String>,
    /// Documents whose cached body is out of date but still on screen (BUG-031).
    /// The preview falls back to an empty body on a cache miss, so invalidation
    /// marks a path here rather than dropping its entry; `request_expansion`
    /// re-dispatches and `ExpansionResult` overwrites in place.
    pub expansion_stale: HashSet<PathBuf>,
    pub expansion_in_flight: Option<PathBuf>,
    pub event_tx: crossbeam_channel::Sender<AppEvent>,
    pub expansion_cancel: Option<Arc<AtomicBool>>,
    pub disk_cache: DiskCache,
    pub terminal_image_protocol: crate::tui::infra::terminal_caps::TerminalImageProtocol,
    pub tool_availability: crate::tui::content::diagram::ToolAvailability,
    pub diagram_cache: crate::tui::content::diagram::DiagramCache,
    pub picker: ratatui_image::picker::Picker,
    pub image_states: HashMap<u64, ratatui_image::protocol::StatefulProtocol>,
    pub image_dimensions_cache: HashMap<PathBuf, (u32, u32)>,
    pub ascii_diagrams: bool,
    pub diagram_blocks_cache: Option<(
        PathBuf,
        u64,
        Vec<crate::tui::content::diagram::DiagramBlock>,
    )>,
    pub filtered_docs_cache: Option<Vec<PathBuf>>,
    pub git_branch: Option<String>,
    pub git_status_cache: GitStatusCache,
    pub gh_conflict_message: Option<String>,
    pub gh_push_in_flight: Arc<AtomicBool>,
    /// Mirror of the event loop's local `refresh_in_flight` atomic, refreshed
    /// each frame so the header sync face can reflect an in-flight poll.
    pub refresh_in_flight: bool,
    /// Every existing shared git clone's `unpushed` commit count, summed
    /// (BUG-032 AC7). Read-only from the render path -- `recompute_unpushed_count`
    /// is the only writer, called after a local git write, a `push`, or a poll
    /// that rebased a clone, never from `draw`.
    pub unpushed_count: usize,
    /// True while the manual `push` keybind's background push is running
    /// (BUG-032 AC7), so the header can show a loading spinner in its place.
    /// Distinct from `gh_push_in_flight`, which tracks the editor's
    /// push-on-save for `github-issues`.
    pub push_in_flight: Arc<AtomicBool>,
    /// Set by the `push` keybind; the run loop drains it and spawns the
    /// background push (BUG-032 AC7), mirroring `fix_request`/
    /// `config_reload_request`.
    pub push_request: bool,
    pub last_sync: Option<Instant>,
    pub gh_issue_map_stale: bool,
    pub status_bar_enabled: bool,
    pub status_bar_components: StatusBarComponents,
    /// Link-editor keywords (relationship names + inverses), derived from the
    /// config `[[relationships]]` registry at construction. The link editor
    /// cycles `rel_type_index` over this list.
    pub rel_types: Vec<String>,
    pub settings_category: usize,
    pub settings_entry: usize,
    pub settings_drill: Option<usize>,
    /// Field cursor within the current settings field-view (0-based). Reset to 0
    /// on category change. Unused by entry-list views (those track `settings_entry`).
    pub settings_field: usize,
    /// The in-memory edit buffer the settings view renders from, so future edits
    /// show immediately. Seeded from the session config; while clean it tracks
    /// config reloads (see `apply_config`).
    pub settings_buffer: Config,
    pub settings_dirty: bool,
    pub settings_editing: bool,
    pub settings_edit_input: String,
    pub settings_edit_error: Option<String>,
    pub settings_footer_error: Option<String>,
    /// The save/discard/cancel prompt shown when quitting Settings with unsaved
    /// buffer edits (AC10).
    pub settings_quit_prompt: SettingsQuitPrompt,
    /// A pending dependency-scaffold offer raised by `settings_cycle_enum` when a
    /// just-cycled enum value (numbering = sqids/reserved, store = github-issues)
    /// auto-inserts its required config section. When the section carries a
    /// required-but-empty field (only the sqids salt), the offer prompts a jump to
    /// fill it; any non-accept key dismisses it (the buffer-state flag persists).
    pub settings_scaffold_offer: Option<ScaffoldResult>,
    /// The confirm prompt for removing a settings collection entry from the
    /// buffer. Removal is buffer-only and happens only on confirm (no disk).
    pub settings_delete_confirm: SettingsDeleteConfirm,
    /// The confirm prompt raised before a save that orphans existing documents by
    /// altering a load-bearing `[[types]]` field (`dir`/`prefix`/`store`) on a type
    /// with docs on disk (RFC-023 slice 6). When active, the save is paused: nothing
    /// is written until the user confirms.
    pub settings_impact_confirm: SettingsImpactConfirm,
    /// The spec-path key prompt for seeding a new certification override. The key
    /// is entered before the override is inserted into the buffer.
    pub override_key_prompt: OverrideKeyPrompt,
    /// The two-pane Selected/Available picker, active while a `statusbar` zone
    /// row is being reordered (RFC-023 slice 7) or an edge's `from`/`to` target
    /// set is being chosen (STORY-260 AC3). `Some` routes keys to the picker
    /// instead of the field list; commit writes the chosen members back into
    /// `settings_buffer`.
    pub settings_set_picker: Option<SetPicker>,
    /// The enum variant-picker overlay, active while an enum field (numbering,
    /// store, or reserved format) is being edited via `Enter`. `Some` routes keys
    /// to the picker; selecting writes the chosen variant back into
    /// `settings_buffer` (RFC-023 / STORY-144).
    pub settings_variant_picker: Option<SettingsVariantPicker>,
    /// Free-running render-loop counter, set each frame before `terminal.draw`.
    /// Drives spinner animation phase; shared with the header sync/push face.
    pub frame_idx: u64,
}
```

`App` owns every piece of mutable state the TUI needs: the document store, selection indices, overlay/modal structs, caches, and view mode. It is constructed once at startup with `App::new`, which initializes the search index and builds the initial document tree.

Key navigation fields:

- `selected_type` and `selected_doc` track the current position in the type list and document tree respectively.
- `doc_list_offset` and `doc_list_height` manage virtual scrolling for the document list panel.
- `scroll_offset` controls the vertical scroll position in both the preview pane and fullscreen view.
- `expanded_parents: HashSet<PathBuf>` tracks which parent documents have been expanded in the tree.

**src/tui/state/app.rs** @ `3131a15` (SCROLL_PADDING)
```rust
pub const SCROLL_PADDING: usize = 2;
```

Viewport adjustment uses a constant `SCROLL_PADDING` of 2 lines. When the selected item approaches the top or bottom edge of the visible area, the viewport shifts to maintain at least 2 lines of context between the cursor and the viewport boundary.

## ViewMode and Mode Cycling

**src/tui/state/app.rs** @ `3131a15` (ViewMode)
```rust
pub enum ViewMode {
    Types,
    Filters,
    #[cfg(feature = "metrics")]
    Metrics,
    Graph,
    Settings,
}
```

The `ViewMode` enum defines the available screen layouts: `Types`, `Filters`, `Metrics`, `Graph`, and (when the `agent` feature is enabled) `Agents`. The backtick key cycles through modes in that order via `cycle_mode`, which calls `ViewMode::next()`. The `Graph` and `Filters` views are covered in [[SPEC-020|SPEC-020-tui-graph-view]] and [[SPEC-021|SPEC-021-tui-filters-view]] respectively.

Mode transitions carry side effects. When entering `Graph` mode, `rebuild_graph` is called to construct the dependency tree. When entering `Filters` mode, the available tag set is computed from the store and `selected_doc` resets to 0. When leaving `Filters` mode, active filters are cleared.

## Key Dispatch Priority Chain

**src/tui/views/keys.rs** @ `3131a15` (handle_key)
```rust
pub fn handle_key(
        &mut self,
        code: KeyCode,
        modifiers: KeyModifiers,
        root: &Path,
        config: &Config,
    ) {
        self.open_message = None;
        if self.gh_conflict_message.is_some() {
            if code == KeyCode::Esc {
                self.gh_conflict_message = None;
            }
            return;
        }
        if self.show_help {
            // Help is modal. When its content overflows the viewport (per the
            // render-fed `help_max_scroll`), j/k (and arrows) scroll within it;
            // any other key dismisses. When it fits, any key dismisses.
            if self.help_max_scroll > 0 {
                match code {
                    KeyCode::Char('j') | KeyCode::Down => {
                        self.help_scroll = (self.help_scroll + 1).min(self.help_max_scroll);
                    }
                    KeyCode::Char('k') | KeyCode::Up => {
                        self.help_scroll = self.help_scroll.saturating_sub(1);
                    }
                    _ => self.show_help = false,
                }
            } else {
                self.show_help = false;
            }
            return;
        }
        if self.show_warnings {
            return self.handle_warnings_key(code);
        }
        if self.create_form.active {
            return self.handle_create_form_key(code, root, config);
        }
        if self.delete_confirm.active {
            return self.handle_delete_confirm_key(code, root, config);
        }
        if self.override_key_prompt.active {
            return self.handle_override_key_prompt_key(code);
        }
        if self.settings_delete_confirm.active {
            return self.handle_settings_delete_confirm_key(code);
        }
        if self.settings_impact_confirm.active {
            return self.handle_settings_impact_key(code, root);
        }
        if self.status_picker.active {
            return self.handle_status_picker_key(code, root, config);
        }
        if self.link_editor.active {
            return self.handle_link_editor_key(code, root, config);
        }
        if self.provenance_editor.active {
            return self.handle_provenance_editor_key(code, root, config);
        }
        if self.search_mode {
            return self.handle_search_key(code, modifiers);
        }
        if self.fullscreen_doc {
            return self.handle_fullscreen_key(code, modifiers);
        }
        self.handle_normal_key(code, modifiers, root, config);
    }
```

`handle_key` is the single entry point for all keyboard input. It implements a strict priority chain using early returns: each modal state is checked in order, and the first active modal consumes the event. The priority order is:

1. Help overlay (any key dismisses it)
2. Warnings panel
3. Create form
4. Delete confirmation
5. Status picker
6. Link editor
7. Agent dialog (feature-gated)
8. Search mode
9. Fullscreen document view
10. Normal mode (dispatched further by `ViewMode`)

Within normal mode, `handle_normal_key` dispatches to mode-specific handlers for `Filters`, `Graph`, and `Agents`. The `Types` and `Metrics` modes fall through to a shared match block that handles type switching (`h`/`l`), document navigation (`j`/`k`), tree expansion (space), and overlay triggers.

## Document Tree Construction

**src/tui/state/app.rs** @ `3131a15` (DocListNode)
```rust
pub struct DocListNode {
    /// The row's own file path: the document's path for `Doc`, the part's
    /// file path for `Part`, and a synthetic (non-existent) path for
    /// `MissingPart` -- stable and unique for row identity, but never read
    /// from disk. Use [`DocListNode::doc_path`] to resolve to the document
    /// this row belongs to, for anything keyed off "the selected document"
    /// (status, relations, delete, etc.) rather than the row itself.
    pub path: PathBuf,
    pub id: String,
    pub title: String,
    pub doc_type: DocType,
    pub status: Status,
    pub depth: usize,
    pub is_parent: bool,
    pub is_virtual: bool,
    pub has_duplicate_id: bool,
    pub kind: DocRowKind,
}
```

**src/tui/state/app.rs** @ `3131a15` (build_doc_tree)
```rust
pub fn build_doc_tree(&mut self) {
        let docs = self.store.list(&Filter {
            doc_type: Some(self.current_type().clone()),
            ..Default::default()
        });

        let mut sorted: Vec<&DocMeta> = docs.into_iter().collect();
        sorted.sort_by(|a, b| DocMeta::sort_by_date(a, b));

        // Count occurrences of each ID (excluding children) to detect duplicates
        let mut id_counts: HashMap<String, usize> = HashMap::new();
        for doc in &sorted {
            if self.store.parent_of(&doc.path).is_none() {
                *id_counts.entry(doc.id.clone()).or_insert(0) += 1;
            }
        }

        let declared_parts = self
            .bundle_part_order
            .get(self.current_type().as_str())
            .cloned()
            .unwrap_or_default();

        let mut tree = Vec::new();

        for doc in &sorted {
            if self.store.parent_of(&doc.path).is_some() {
                continue;
            }

            let children = self.store.children_of(&doc.path);
            let part_rows = crate::engine::template::part_rows(&declared_parts, &doc.parts);
            let is_parent = !children.is_empty() || !part_rows.is_empty();
            let has_duplicate_id = id_counts.get(&doc.id).copied().unwrap_or(0) > 1;

            tree.push(DocListNode {
                path: doc.path.clone(),
                id: doc.id.clone(),
                title: doc.title.clone(),
                doc_type: doc.doc_type.clone(),
                status: doc.status.clone(),
                depth: 0,
                is_parent,
                is_virtual: doc.virtual_doc,
                has_duplicate_id,
                kind: DocRowKind::Doc,
            });

            if !is_parent || !self.is_expanded(&doc.path) {
                continue;
            }

            let mut child_docs: Vec<&DocMeta> = children
                .iter()
                .filter_map(|cp| self.store.get(cp))
                .collect();
            child_docs.sort_by(|a, b| DocMeta::sort_by_date(a, b));

            for child in child_docs {
                tree.push(DocListNode {
                    path: child.path.clone(),
                    id: child.id.clone(),
                    title: child.title.clone(),
                    doc_type: child.doc_type.clone(),
                    status: child.status.clone(),
                    depth: 1,
                    is_parent: false,
                    is_virtual: child.virtual_doc,
                    has_duplicate_id: false,
                    kind: DocRowKind::Doc,
                });
            }

            // STORY-294 AC1: one depth-1 row per part, in `show --parts`
            // order, after the child docs.
            for row in part_rows {
                let (kind, title, row_path) = match row {
                    crate::engine::template::PartRow::Present(part) => (
                        DocRowKind::Part {
                            parent: doc.path.clone(),
                            name: part.name.clone(),
                        },
                        part.name,
                        part.path,
                    ),
                    crate::engine::template::PartRow::Missing(name) => {
                        // No file backs a missing part; a synthetic path
                        // under the bundle's own folder keeps the row's
                        // identity unique and stable without ever being
                        // read from disk.
                        let synthetic_path = doc
                            .path
                            .parent()
                            .map(|dir| dir.join(format!("{name}.md")))
                            .unwrap_or_else(|| doc.path.clone());
                        (
                            DocRowKind::MissingPart {
                                parent: doc.path.clone(),
                                name: name.clone(),
                            },
                            name,
                            synthetic_path,
                        )
                    }
                };
                tree.push(DocListNode {
                    path: row_path,
                    id: String::new(),
                    title,
                    doc_type: doc.doc_type.clone(),
                    status: doc.status.clone(),
                    depth: 1,
                    is_parent: false,
                    is_virtual: false,
                    has_duplicate_id: false,
                    kind,
                });
            }
        }

        self.doc_tree = tree;
    }
```

The document list is a flat `Vec<DocListNode>` built by `build_doc_tree`. Each node carries a `depth` (0 for top-level, 1 for children), an `is_parent` flag, and an `is_virtual` flag for synthesized folder parents.

Construction filters the store for the currently selected `DocType`, sorts by date, then iterates top-level documents. Documents that have a parent (determined by `store.parent_of`) are skipped at the top level. For each top-level document, `store.children_of` determines whether it is a parent. If the parent is in the `expanded_parents` set, its children are appended at depth 1.

The space key toggles expansion. On a collapsed parent, it inserts children. On an expanded parent, it collapses and calls `clamp_selected_doc` to ensure the selection index remains within bounds. On a child node, space navigates up to the parent and collapses it.

## Flat Navigation Model

In Types mode, navigation follows a flat two-axis model. `h`/`l` (or arrow keys) switch the selected document type, which rebuilds the document tree and resets `selected_doc` to 0. `j`/`k` move through the flattened document tree. There is no panel focus concept; both axes are always active.

## Scroll Management

**src/tui/state/app.rs** @ `3131a15` (adjust_viewport)
```rust
pub fn adjust_viewport(&mut self, doc_count: usize) {
        self.doc_list_offset = clamp_viewport_offset(
            self.selected_doc,
            self.doc_list_offset,
            self.doc_list_height,
            doc_count,
        );
    }
```

`adjust_viewport` keeps the selected document visible within the scrollable list panel. It enforces `SCROLL_PADDING` lines of context at both edges. `half_page_down` and `half_page_up` jump by `doc_list_height / 2` items and then call `adjust_viewport` to reconcile the offset.

Fullscreen mode uses a separate `scroll_offset` (u16) with `j`/`k` for line-by-line scrolling, `g`/`G` for top/bottom, and `Ctrl-d`/`Ctrl-u` for half-page jumps based on `fullscreen_height`.

---

## Relations

**Related to**

- 🟢 [[STORY-009|STORY-009-flat-navigation-model]] Flat Navigation Model
- 🟢 [[STORY-012|STORY-012-mode-system-and-view-switching]] Mode System and View Switching
- 🟢 [[STORY-015|STORY-015-graph-mode]] Graph Mode
- 🟢 [[STORY-042|STORY-042-tui-expandable-tree-nodes]] TUI expandable tree nodes
- 🟢 [[STORY-048|STORY-048-scroll-padding-and-half-page-navigation]] Scroll padding and half-page navigation

<details><summary>Graph</summary>

```mermaid
graph LR
  SPEC_015["SPEC-015 TUI State and Navigation"]
  STORY_009["STORY-009 Flat Navigation Model"]
  STORY_012["STORY-012 Mode System and View Switching"]
  STORY_015["STORY-015 Graph Mode"]
  STORY_042["STORY-042 TUI expandable tree nodes"]
  STORY_048["STORY-048 Scroll padding and half-page navigation"]
  SPEC_015 -->|related-to| STORY_009
  SPEC_015 -->|related-to| STORY_012
  SPEC_015 -->|related-to| STORY_042
  SPEC_015 -->|related-to| STORY_048
  SPEC_015 -->|related-to| STORY_015
  style SPEC_015 stroke-width:3px
```

</details>

<sub>Source: [docs/specs/SPEC-015-tui-state-and-navigation.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/specs/SPEC-015-tui-state-and-navigation.md) · mirror, do not edit here</sub>
