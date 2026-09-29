# SPEC-018 — Git Status Integration

🟡 `draft` · [[spec|Specs]] · 2026-03-25 · jkaloger · edited 2026-09-07
[[#tui|Tag-tui]] [[#git|Tag-git]]

> **Related to** [[STORY-077|STORY-077-git-status-gutter-in-main-document-list]] Git status gutter in main document list 🟢
>
> **Related to** [[STORY-078|STORY-078-git-status-gutter-in-search-and-filtered-views]] Git status gutter in search and filtered views 🟢

## Summary

The TUI displays a single-character gutter column at the left edge of every document list, showing the git working-tree status of each file. Green indicates a new or untracked file; yellow indicates a modified, renamed, or deleted file. The gutter appears in the main document tree, filtered views, and the search overlay. The feature is backed by a synchronous cache that shells out to `git status --porcelain` and uses a stale/refresh invalidation model to avoid redundant subprocess calls.

## Status Classification

**src/engine/git_status.rs** @ `ad44f28` (GitFileStatus)
```rust
pub enum GitFileStatus {
    New,
    Modified,
}
```

The `GitFileStatus` enum has two variants: `New` and `Modified`. There is no `Deleted` variant because deleted files do not appear in the document store and therefore have no row to annotate.

**src/engine/git_status.rs** @ `ad44f28` (parse_porcelain_line)
```rust
pub fn parse_porcelain_line(line: &str) -> Option<(PathBuf, GitFileStatus)> {
    if line.len() < 4 {
        return None;
    }

    let x = line.as_bytes()[0];
    let y = line.as_bytes()[1];
    let raw_path = &line[3..];

    let (status, path) = match (x, y) {
        (b'?', b'?') | (b'A', b' ') | (b'A', b'M') => (GitFileStatus::New, raw_path.to_string()),
        (b'R', b' ') | (b'R', b'M') => {
            let dest = raw_path
                .rsplit_once(" -> ")
                .map(|(_, d)| d.to_string())
                .unwrap_or_else(|| raw_path.to_string());
            (GitFileStatus::Modified, dest)
        }
        _ => (GitFileStatus::Modified, raw_path.to_string()),
    };

    Some((PathBuf::from(path), status))
}
```

`parse_porcelain_line` maps the two-character status codes from `git status --porcelain` output to a `GitFileStatus` and a `PathBuf`. Lines shorter than 4 bytes are rejected (the format is `XY <path>`). The classification rules are:

- `??`, `A `, `AM` map to `GitFileStatus::New` (untracked or staged-new files).
- `R `, `RM` map to `GitFileStatus::Modified`, using the destination path extracted from the `old -> new` rename format.
- All other codes (including `M `, ` M`, `MM`, `D `) fall through to `GitFileStatus::Modified`.

Renamed files use `rsplit_once(" -> ")` to extract the destination path. If the separator is missing, the entire raw path is used.

## Querying Git Status

**src/engine/git_status.rs** @ `ad44f28` (query_git_status)
```rust
pub fn query_git_status(repo_root: &Path) -> Option<HashMap<PathBuf, GitFileStatus>> {
    let output = Command::new("git")
        .args(["status", "--porcelain"])
        .current_dir(repo_root)
        .output()
        .ok()?;

    if !output.status.success() {
        return None;
    }

    let stdout = String::from_utf8_lossy(&output.stdout);
    let mut map = HashMap::new();

    for line in stdout.lines() {
        if let Some((path, status)) = parse_porcelain_line(line) {
            map.insert(path, status);
        }
    }

    Some(map)
}
```

`query_git_status` spawns `git status --porcelain` with `current_dir` set to the repository root. If the command fails (non-zero exit or spawn error), it returns `None`. On success, it iterates each line of stdout through `parse_porcelain_line` and collects the results into a `HashMap<PathBuf, GitFileStatus>`. Paths in this map are relative to the repository root, matching the porcelain output format.

## Cache

**src/engine/git_status.rs** @ `ad44f28` (GitStatusCache)
```rust
pub struct GitStatusCache {
    statuses: Option<HashMap<PathBuf, GitFileStatus>>,
    stale: bool,
    repo_root: PathBuf,
}
```

`GitStatusCache` holds an `Option<HashMap<PathBuf, GitFileStatus>>`, a `stale` flag, and the `repo_root` path. The `Option` is `None` when the cache was constructed outside a git repository (the `query_git_status` call in `new` returned `None`).

The cache follows an invalidate-then-refresh lifecycle. `invalidate()` sets the `stale` flag to `true`. `refresh()` checks the flag and, only if stale, re-runs `query_git_status` and clears the flag. If the cache is not stale, `refresh()` is a no-op.

`get()` performs a lookup against the stored map. It returns `None` both when the file has no git changes and when the cache itself is `None` (non-git-repo case).

## Cache Wiring

**src/tui/state/app.rs** @ `ad44f28` (App)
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

The `App` struct owns a `git_status_cache: GitStatusCache` field, constructed with `GitStatusCache::new(store.root())` during `App::new`.

**src/tui/infra/event_loop.rs** @ `ad44f28` (handle_app_event)
```rust
fn handle_app_event(app: &mut App, event: AppEvent, root: &Path, config: &Config) -> bool {
    let mut needs_validation = false;
    match event {
        AppEvent::Terminal(key) => {
            app.handle_key(key.code, key.modifiers, root, config);
        }
        AppEvent::FileChange(event) => match event.kind {
            EventKind::Create(_) | EventKind::Modify(_) | EventKind::Remove(_) => {
                let mut has_non_md = false;
                let config_path = root.join(".lazyspec.toml");
                // STORY-284 AC12: under `extends`, the shared project's
                // `.lazyspec.toml` also requests a reload -- `Config::load`
                // re-resolves `extends` on that reload, so new extended types
                // land.
                let extended_config_path = config
                    .extends
                    .as_ref()
                    .map(|e| Extends::config_path(&e.root));
                for path in &event.paths {
                    // BUG-031: `atomic_write` renames from an extensionless
                    // `.tmpXXXXXX` beside its target, so one document write
                    // delivers three events that look like "some unknown
                    // non-md file changed". Acting on them cleared every
                    // cached body and wiped the on-disk expansion cache.
                    if is_atomic_write_temp(path) {
                        continue;
                    }
                    if path.extension().and_then(|e| e.to_str()) == Some("md") {
                        // A doc under the extended root is outside `root`, so
                        // `strip_prefix` fails; STORY-283 made external doc
                        // paths absolute in `meta.path`, so fall back to the
                        // absolute path as the cache/store key.
                        let key = path.strip_prefix(root).unwrap_or(path);
                        let _ = app.store.reload_file(root, key, &*app.fs);
                        // The concatenated preview lives under the index's own
                        // path (STORY-291 AC6/AC8); a part's own path also
                        // caches its standalone preview now that a part row
                        // can be selected on its own (STORY-294 AC3) -- both
                        // need invalidating on a change to either file.
                        let cache_key = app.store.bundle_root(key);
                        app.invalidate_expansion(&cache_key);
                        if cache_key != key {
                            app.invalidate_expansion(key);
                        }
                    } else {
                        has_non_md = true;
                        // The root `.lazyspec.toml` (or the extended project's,
                        // under `extends`) changed externally (e.g. a `git
                        // pull`). Request a full session reload; the `run`
                        // loop drains this flag and calls `reload_session`.
                        // `handle_app_event` only holds `&Config` and no
                        // `&mut watcher`, so it cannot reload directly.
                        if path == &config_path || Some(path) == extended_config_path.as_ref() {
                            app.config_reload_request = true;
                        }
                    }
                }
                if has_non_md {
                    app.invalidate_all_expansions();
                }
                needs_validation = true;
                app.git_status_cache.invalidate();
            }
            _ => {}
        },
        AppEvent::ExpansionResult {
            path,
            body,
            body_hash,
        } => {
            if app.expansion_in_flight.as_ref() == Some(&path) {
                app.expansion_in_flight = None;
            }
            app.disk_cache.write(&path, body_hash, &body);
            app.expanded_body_cache.insert(path, body);
        }
        AppEvent::DiagramRendered { source_hash, entry } => {
            app.diagram_cache.insert(source_hash, entry);
        }
        AppEvent::CacheRefresh { warnings } => {
            let root = app.store.root().to_path_buf();
            if let Ok(refreshed) = Store::load(&root, config) {
                app.store = refreshed;
            }
            app.last_sync = Some(Instant::now());
            app.gh_fetch_warnings = warnings;
            app.filtered_docs_cache = None;
            app.refresh_validation(config);
            // The poll rebases every `git`/`git-ref` clone it fetches (BUG-032
            // AC5), which changes how far ahead of the remote each is.
            app.recompute_unpushed_count(config);
        }
        AppEvent::GhPushResult(result) => {
            // Owned and cleared by the `github-issues` spawn itself before it
            // sends this event -- never cleared here, so a `git`/`git-ref`/
            // `clickup` thread's error (the other three senders) cannot flip
            // a still-running `github-issues` push's flag false out from
            // under it.
            match result {
                Ok(()) => {
                    let root = app.store.root().to_path_buf();
                    if let Ok(refreshed) = Store::load(&root, config) {
                        app.store = refreshed;
                    }
                    app.filtered_docs_cache = None;
                    app.refresh_validation(config);
                    app.invalidate_all_expansions();
                }
                Err(msg) => {
                    app.gh_conflict_message = Some(msg);
                }
            }
        }
        AppEvent::GitCommitted => {
            // A `git`-store external-edit commit landed (BUG-032 AC2): only
            // the clone's unpushed count changed.
            app.recompute_unpushed_count(config);
        }
        AppEvent::PushResult(results) => {
            app.push_in_flight.store(false, Ordering::Relaxed);
            let root = app.store.root().to_path_buf();
            if let Ok(refreshed) = Store::load(&root, config) {
                app.store = refreshed;
            }
            app.filtered_docs_cache = None;
            app.refresh_validation(config);
            app.recompute_unpushed_count(config);
            let errors: Vec<String> = results
                .iter()
                .filter_map(crate::engine::ops::push::describe_error)
                .collect();
            if !errors.is_empty() {
                app.gh_conflict_message = Some(errors.join("\n\n"));
            }
        }
        AppEvent::SearchResults {
            generation,
            results,
        } => {
            app.apply_search_results(generation, results);
        }
        AppEvent::StalenessComputed {
            generation,
            staleness,
        } => {
            app.apply_staleness(generation, staleness);
        }
        AppEvent::BackgroundFindingsComputed {
            generation,
            result,
            hook_findings,
        } => {
            app.apply_background_findings(generation, result, hook_findings, config);
        }
        AppEvent::CreateStarted => {}
        AppEvent::CreateProgress { message, state } => {
            if app.create_form.active && app.create_form.loading {
                app.create_form.status_message = Some(message);
                app.create_form.state = state;
            }
        }
        AppEvent::CreateComplete { result } => {
            if !app.create_form.active {
                return needs_validation;
            }
            match result {
                Ok(create_result) => {
                    let _ = app.store.reload_file(root, &create_result.path, &*app.fs);
                    app.filtered_docs_cache = None;
                    if let Some(type_idx) = app
                        .doc_types
                        .iter()
                        .position(|t| *t == create_result.doc_type)
                    {
                        app.selected_type = type_idx;
                        app.build_doc_tree();
                        if let Some(doc_idx) = app
                            .doc_tree
                            .iter()
                            .position(|n| n.path == create_result.path)
                        {
                            app.selected_doc = doc_idx;
                        }
                    }
                    app.refresh_validation(config);
                    app.git_status_cache.invalidate();
                    app.gh_issue_map_stale = true;
                    // The reserved-numbering create path commits into a shared
                    // git clone in the background thread above (BUG-032 AC2).
                    app.recompute_unpushed_count(config);
                    // Hold the success face over the updated list for a beat so a
                    // create that finishes instantly still renders it before the
                    // overlay is torn down; the run loop dismisses on this deadline.
                    app.create_form.loading = false;
                    app.create_form.state = crate::spinners::SpinnerState::Success;
                    app.create_form.dismiss_at =
                        Some(std::time::Instant::now() + std::time::Duration::from_millis(600));
                }
                Err(msg) => {
                    app.create_form.loading = false;
                    app.create_form.state = crate::spinners::SpinnerState::Error;
                    app.create_form.error = Some(msg);
                    app.create_form.status_message = None;
                }
            }
        }
    }
    needs_validation
}
```

Cache invalidation happens in the event loop. When a `FileChange` event completes processing (after store reload and validation refresh), `git_status_cache.invalidate()` is called. The same invalidation occurs after a successful `CreateComplete` event. This means the cache becomes stale after any document is created or modified on disk.

**src/tui/views.rs** @ `ad44f28` (draw)
```rust
pub fn draw(f: &mut Frame, app: &mut App, config: &Config) {
    app.git_status_cache.refresh();
    let palette = StatusPalette::new(
        config.ui.status_colors.clone(),
        StatusColors::load(app.store.root()).unwrap_or_default(),
    );
    if app.fullscreen_doc {
        render_fullscreen_document(f, app, &palette);
        if app.show_warnings {
            draw_warnings_panel(f, app);
        }
        if app.show_help {
            draw_help_overlay(f, app);
        }
        return;
    }
    if app.create_form.active {
        if app.status_bar_enabled {
            let areas = Layout::default()
                .direction(Direction::Vertical)
                .constraints([Constraint::Min(0), Constraint::Length(1)])
                .split(f.area());
            draw_create_form(f, app);
            draw_status_bar(f, app, areas[1], &app.status_bar_components);
        } else {
            draw_create_form(f, app);
        }
        if app.show_warnings {
            draw_warnings_panel(f, app);
        }
        if app.show_help {
            draw_help_overlay(f, app);
        }
        return;
    }
    if app.search_mode {
        if app.status_bar_enabled {
            let areas = Layout::default()
                .direction(Direction::Vertical)
                .constraints([Constraint::Min(0), Constraint::Length(1)])
                .split(f.area());
            draw_search_overlay(f, app, &palette);
            draw_status_bar(f, app, areas[1], &app.status_bar_components);
        } else {
            draw_search_overlay(f, app, &palette);
        }
        if app.show_warnings {
            draw_warnings_panel(f, app);
        }
        if app.show_help {
            draw_help_overlay(f, app);
        }
        return;
    }

    let outer = if app.status_bar_enabled {
        Layout::default()
            .direction(Direction::Vertical)
            .constraints([
                Constraint::Length(1),
                Constraint::Min(0),
                Constraint::Length(1),
            ])
            .split(f.area())
    } else {
        Layout::default()
            .direction(Direction::Vertical)
            .constraints([Constraint::Length(1), Constraint::Min(0)])
            .split(f.area())
    };

    let title = Line::from(vec![Span::styled(
        "  lazyspec",
        Style::default()
            .fg(Color::Cyan)
            .add_modifier(Modifier::BOLD),
    )]);
    f.render_widget(Paragraph::new(title), outer[0]);

    let mut right_spans: Vec<Span> = Vec::new();
    if crate::tui::has_pollable_types(config) {
        let state = sync_spinner_state(
            app.refresh_in_flight,
            app.gh_push_in_flight.load(Ordering::Relaxed),
            app.last_sync.map(|t| t.elapsed()),
            SYNC_SUCCESS_WINDOW,
        );
        let frame = crate::spinners::spinner("face").compact(state, app.frame_idx);
        right_spans.push(Span::styled(
            frame.lines[0].clone(),
            colors::frame_style(frame.colour),
        ));
        right_spans.push(Span::raw(" "));
        if let Some(last_sync) = app.last_sync {
            let cache_ttl = config
                .documents
                .github
                .as_ref()
                .map(|g| g.cache_ttl)
                .unwrap_or(60);
            let elapsed = last_sync.elapsed().as_secs();
            let (text, color) = sync_indicator_text(elapsed, cache_ttl);
            right_spans.push(Span::styled(text, Style::default().fg(color)));
            right_spans.push(Span::raw("  "));
        }
    }
    // Independent of `has_pollable_types`: `has_pollable_types` excludes
    // `git`/`git-ref` (see `tui::has_pollable_types`), so a project with no
    // *other* pollable type never schedules a poll at all -- `next_poll`
    // stays `None` for the life of the session, regardless of whether this
    // badge shows. `unpushed_count` is still read off local clones with no
    // network, so it -- and the push spinner -- must show here regardless of
    // whether the poll countdown does.
    //
    // Gated on the count/spinner themselves, not on a `git` type existing:
    // `unpushed_count` also covers a URL-`extends` clone with no `git` type
    // configured at all, so a project extending a shared remote still sees
    // its unpushed commits and its push spinner.
    let push_in_flight = app.push_in_flight.load(Ordering::Relaxed);
    if push_badge_visible(app.unpushed_count, push_in_flight) {
        if push_in_flight {
            let frame = crate::spinners::spinner("face")
                .compact(crate::spinners::SpinnerState::Loading, app.frame_idx);
            right_spans.push(Span::styled(
                frame.lines[0].clone(),
                colors::frame_style(frame.colour),
            ));
            right_spans.push(Span::raw(" "));
        } else if let Some(text) = unpushed_indicator_text(app.unpushed_count) {
            right_spans.push(Span::styled(text, Style::default().fg(Color::Yellow)));
        }
    }
    right_spans.push(Span::styled(
        format!("[{}] ` to cycle ", app.view_mode.name()),
        Style::default().fg(Color::DarkGray),
    ));

    let mode_indicator = Line::from(right_spans);
    f.render_widget(
        Paragraph::new(mode_indicator).alignment(Alignment::Right),
        outer[0],
    );

    match app.view_mode {
        ViewMode::Types => {
            let main = Layout::default()
                .direction(Direction::Horizontal)
                .constraints([Constraint::Percentage(20), Constraint::Percentage(80)])
                .split(outer[1]);

            let is_singleton = config
                .type_by_name(app.current_type().as_str())
                .map(|td| td.singleton)
                .unwrap_or(false);

            draw_type_panel(f, app, main[0]);

            if is_singleton {
                draw_preview(f, app, main[1], &palette);
            } else {
                let right = Layout::default()
                    .direction(Direction::Vertical)
                    .constraints([Constraint::Percentage(40), Constraint::Percentage(60)])
                    .split(main[1]);

                draw_doc_list(f, app, right[0], config, &palette);
                draw_preview(f, app, right[1], &palette);
            }
        }
        ViewMode::Filters => render_filter_panel(f, app, outer[1], config, &palette),
        #[cfg(feature = "metrics")]
        ViewMode::Metrics => draw_metrics_skeleton(f, outer[1]),
        ViewMode::Graph => draw_graph(f, app, outer[1], config, &palette),
        ViewMode::Settings => draw_settings(f, app, outer[1], &app.settings_buffer),
    }

    if app.status_bar_enabled {
        draw_status_bar(f, app, outer[2], &app.status_bar_components);
    }

    if app.delete_confirm.active {
        draw_delete_confirm(f, app);
    }

    if app.settings_quit_prompt.active {
        draw_settings_quit_prompt(f);
    }

    if app.settings_delete_confirm.active {
        draw_settings_delete_confirm(f, app);
    }

    if app.settings_impact_confirm.active {
        draw_settings_impact_confirm(f, app);
    }

    if app.override_key_prompt.active {
        draw_override_key_prompt(f, app);
    }

    if app.settings_set_picker.is_some() {
        draw_settings_set_picker(f, app);
    }

    if app.settings_variant_picker.is_some() {
        draw_settings_variant_picker(f, app);
    }

    if app.status_picker.active {
        draw_status_picker(f, app, &palette);
    }

    if app.link_editor.active {
        draw_link_editor(f, app);
    }

    if app.provenance_editor.active {
        draw_provenance_editor(f, app);
    }

    if app.gh_conflict_message.is_some() {
        draw_gh_conflict(f, app);
    }

    if app.show_warnings {
        draw_warnings_panel(f, app);
    }

    draw_open_message(f, app);

    if app.show_help {
        draw_help_overlay(f, app);
    }
}
```

The `draw` function calls `git_status_cache.refresh()` at the top of every render cycle. This ensures that if the cache was invalidated by a file change event, the next frame re-queries git before any view reads the cache. If the cache is not stale, the refresh is a no-op, so steady-state rendering does not spawn subprocesses.

## Gutter Rendering -- Document Tree

**src/tui/views/panels.rs** @ `ad44f28` (doc_table_widths)
```rust
fn doc_table_widths(area_width: u16, columns: &[String]) -> Vec<Constraint> {
    let inner = area_width.saturating_sub(2);
    let spacing = (3 + columns.len()) as u16;
    let essentials = GUTTER_COLS + TREE_COLS + ID_COLS + spacing;
    let mut remaining = inner
        .saturating_sub(essentials)
        .saturating_sub(TITLE_MIN_COLS);

    let mut widths = vec![
        Constraint::Length(GUTTER_COLS),
        Constraint::Length(TREE_COLS),
        Constraint::Length(ID_COLS),
        Constraint::Min(TITLE_MIN_COLS),
    ];
    for col in columns {
        let (desired, is_min) = doc_column_width_spec(col);
        if remaining >= desired {
            remaining -= desired;
            widths.push(if is_min {
                Constraint::Min(desired)
            } else {
                Constraint::Length(desired)
            });
        } else {
            widths.push(Constraint::Length(0));
        }
    }
    widths
}
```

The document table layout includes a 1-character gutter column as the first element (`Constraint::Length(1)`), followed by the tree-indent, ID, title, status, and tags columns.

**src/tui/views/panels.rs** @ `ad44f28` (doc_row_for_node)
```rust
fn doc_row_for_node(
    app: &App,
    node: &DocListNode,
    index: usize,
    dim: bool,
    config: &Config,
    area_width: u16,
    colors: &StatusPalette,
) -> Row<'static> {
    let tree_text = if node.depth > 0 {
        let leading = "   ".repeat(node.depth - 1);
        let is_last = match app.doc_tree.get(index + 1) {
            Some(next) => next.depth < node.depth,
            None => true,
        };
        let connector = if is_last { " └─ " } else { " ├─ " };
        format!("{}{}", leading, connector)
    } else if node.is_parent {
        let indicator = if app.is_expanded(&node.path) {
            "▼ "
        } else {
            "▶ "
        };
        format!("  {}", indicator)
    } else {
        "  ".to_string()
    };
    let tree_cell = Cell::new(Span::styled(
        tree_text,
        Style::default().fg(Color::DarkGray),
    ));

    let gutter_cell = git_gutter_cell(app, &node.path);

    // A part row does not go through the doc-cell machinery below, which
    // reads off `app.store.get(&node.path)` and would find nothing for a
    // part (or, worse, something unrelated for a missing row's synthetic
    // path).
    if let DocRowKind::Part { name, .. } | DocRowKind::MissingPart { name, .. } = &node.kind {
        let missing = matches!(node.kind, DocRowKind::MissingPart { .. });
        let mut cells = vec![gutter_cell, tree_cell];
        cells.extend(bundle_part_row_cells(
            name,
            missing,
            &config.ui.table.columns,
        ));
        return Row::new(cells).style(bundle_part_row_style());
    }

    let doc = app.store.get(&node.path);
    let tags = doc.map(|doc| doc.tags.clone()).unwrap_or_default();
    let provenance = doc.map(|doc| doc.provenance.clone()).unwrap_or_default();
    let attributes = doc.map(|doc| doc.attributes.clone()).unwrap_or_default();
    let assignee = doc.and_then(|doc| doc.assignee.clone());
    let related: Vec<String> = doc
        .map(|doc| doc.related.iter().map(|r| r.target.clone()).collect())
        .unwrap_or_default();

    let display_id = if node.has_duplicate_id {
        format!("! {}", node.id)
    } else {
        node.id.clone()
    };

    let (is_gh, is_stale) = check_doc_stale(&node.path, node.doc_type.as_str(), config);

    let columns = &config.ui.table.columns;
    let widths = DocCellWidths::from_area_width(area_width, columns);
    let content_lines = row_content_lines(&node.title, &tags, &provenance, widths, columns);
    let expanded = app.wrap_mode && index == app.selected_doc;

    let mut cells = vec![gutter_cell, tree_cell];
    if expanded {
        cells.extend(doc_row_cells_expanded(
            &display_id,
            &node.title,
            &node.status,
            &tags,
            &provenance,
            &related,
            assignee.as_deref(),
            &attributes,
            node.is_virtual,
            dim,
            is_gh,
            is_stale,
            widths,
            node.doc_type.as_str(),
            colors,
            columns,
        ));
    } else {
        cells.extend(doc_row_cells(
            &display_id,
            &node.title,
            &node.status,
            &tags,
            &provenance,
            &related,
            assignee.as_deref(),
            &attributes,
            node.is_virtual,
            dim,
            is_gh,
            is_stale,
            node.doc_type.as_str(),
            colors,
            columns,
        ));
    }

    let style = if dim {
        Style::default().fg(Color::DarkGray)
    } else {
        Style::default()
    };

    let row = Row::new(cells).style(style);
    if expanded {
        let max = config.ui.multiline.max_expanded_height.max(1) as u16;
        let height = (content_lines as u16).min(max).max(1);
        row.height(height)
    } else {
        row
    }
}
```

Each row looks up `node.path` in `git_status_cache.get()`. `GitFileStatus::New` produces a green `┃` cell, `GitFileStatus::Modified` a yellow `┃` cell, and `None` a blank space. The gutter cell is prepended to the row before the tree-indent cell.

## Gutter Rendering -- Search Overlay

**src/tui/views/overlays.rs** @ `ad44f28` (draw_search_overlay)
```rust
pub fn draw_search_overlay(f: &mut Frame, app: &App, colors: &StatusPalette) {
    let area = f.area();

    let layout = Layout::default()
        .direction(Direction::Vertical)
        .constraints([Constraint::Length(3), Constraint::Min(0)])
        .split(area);

    let input = Paragraph::new(Line::from(vec![
        Span::styled(" / ", Style::default().fg(Color::Cyan)),
        Span::raw(&app.search_query),
        Span::styled("_", Style::default().add_modifier(Modifier::SLOW_BLINK)),
    ]))
    .block(
        Block::default()
            .borders(Borders::ALL)
            .border_type(BorderType::Rounded)
            .title(" Search ")
            .border_style(Style::default().fg(Color::Cyan)),
    );
    f.render_widget(input, layout[0]);

    // Only the visible window of results becomes ListItems: building per-char
    // spans (and running the matcher) for all 450+ rows every frame is the
    // render-side half of BUG-011. One IndexMatcher parses the query pattern
    // once per frame instead of once per row.
    let window = layout[1].height.saturating_sub(2) as usize;
    let start = window_start(app.search_selected, app.search_results.len(), window);
    let end = (start + window).min(app.search_results.len());
    let mut index_matcher = crate::engine::store::IndexMatcher::new(&app.search_query);

    let items: Vec<ListItem> = app.search_results[start..end]
        .iter()
        .map(|path| {
            let doc = app.store.get(path);
            let (title, status_str, status_clr) = match doc {
                Some(d) => (
                    d.title.as_str(),
                    format!("{}", d.status),
                    status_color(colors, d.doc_type.as_str(), &d.status),
                ),
                None => ("?", "?".to_string(), Color::White),
            };
            let gutter_span = match app.git_status_cache.get(path) {
                Some(GitFileStatus::New) => Span::styled("┃", Style::default().fg(Color::Green)),
                Some(GitFileStatus::Modified) => {
                    Span::styled("┃", Style::default().fg(Color::Yellow))
                }
                None => Span::raw(" "),
            };

            // Highlight the title characters the query fuzzy-matched, using the
            // engine matcher's indices so the on-screen feedback matches the
            // ranking (STORY-130). A body-only match yields no title indices, so
            // the row simply renders unhighlighted.
            let matched: std::collections::HashSet<usize> = index_matcher
                .indices(title)
                .into_iter()
                .map(|i| i as usize)
                .collect();
            let highlight = Style::default()
                .fg(Color::Yellow)
                .add_modifier(Modifier::BOLD);

            let mut spans = vec![gutter_span, Span::raw("  ")];
            let title_width = title.chars().count();
            for (i, ch) in title.chars().enumerate() {
                if matched.contains(&i) {
                    spans.push(Span::styled(ch.to_string(), highlight));
                } else {
                    spans.push(Span::raw(ch.to_string()));
                }
            }
            // Left-align to width 40 like the previous `{:<40}` (no truncation).
            if title_width < 40 {
                spans.push(Span::raw(" ".repeat(40 - title_width)));
            }
            spans.push(Span::raw(" "));
            spans.push(Span::styled(status_str, Style::default().fg(status_clr)));
            ListItem::new(Line::from(spans))
        })
        .collect();

    // The results title always carries the shared face (same spinner machinery
    // as the create form): the loading face while a search is in flight on the
    // worker, the happy idle face otherwise.
    let state = if app.search_pending {
        crate::spinners::SpinnerState::Loading
    } else {
        crate::spinners::SpinnerState::Idle
    };
    let frame = crate::spinners::spinner("face").compact(state, app.frame_idx);
    let style = super::colors::frame_style(frame.colour);
    let results_title = Line::from(vec![
        Span::raw(" Results "),
        Span::styled(frame.lines.join(""), style),
        Span::raw(" "),
    ]);

    let list = List::new(items)
        .block(
            Block::default()
                .borders(Borders::ALL)
                .border_type(BorderType::Rounded)
                .title(results_title)
                .border_style(Style::default().fg(Color::DarkGray)),
        )
        .highlight_style(Style::default().add_modifier(Modifier::REVERSED));
    // Items are a window slice, so the selection must be window-relative.
    let mut state = ListState::default().with_selected(Some(app.search_selected - start));
    f.render_stateful_widget(list, layout[1], &mut state);
}
```

The search overlay renders each result as a `ListItem` containing a `Line` of spans. The first span is the gutter, derived from the same `git_status_cache.get(path)` lookup with identical color rules: green `┃` for `New`, yellow `┃` for `Modified`, space for `None`. This is a leading span in the `Line`, not a table column, because the search overlay uses a `List` widget rather than a `Table`.

## Gutter Rendering -- Filtered Views

The filtered document list in `draw_filters_mode` reuses the same `doc_table_widths` layout and the same gutter-cell construction as the main document tree. Each row calls `git_status_cache.get(&doc.path)` and prepends the gutter cell identically. No additional git commands are issued; all views read from the single shared cache.

## Non-Git-Repository Behavior

When the TUI opens a project that is not inside a git repository, `query_git_status` returns `None`, so `GitStatusCache.statuses` is `None`. Every `get()` call returns `None`, and every gutter cell renders as a blank space. No errors are raised.

---

## Relations

**Related to**

- 🟢 [[STORY-077|STORY-077-git-status-gutter-in-main-document-list]] Git status gutter in main document list
- 🟢 [[STORY-078|STORY-078-git-status-gutter-in-search-and-filtered-views]] Git status gutter in search and filtered views

<details><summary>Graph</summary>

```mermaid
graph LR
  SPEC_018["SPEC-018 Git Status Integration"]
  STORY_077["STORY-077 Git status gutter in main document list"]
  STORY_078["STORY-078 Git status gutter in search and filtered views"]
  SPEC_018 -->|related-to| STORY_077
  SPEC_018 -->|related-to| STORY_078
  style SPEC_018 stroke-width:3px
```

</details>

<sub>Source: [docs/specs/SPEC-018-git-status-integration.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/specs/SPEC-018-git-status-integration.md) · mirror, do not edit here</sub>
