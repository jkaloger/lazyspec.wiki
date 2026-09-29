# RFC-047 — TUI multi-document selection and agent dispatch

🟡 `draft` · [[rfc|RFCs]] · 2026-06-18 · jkaloger · edited 2026-06-19

> **Related to** [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]] Pluggable agent runtime and user-authored prompt templates 🟢

## Problem

[[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]] makes the TUI agent dialog template-driven, but every action operates on exactly one document: the cursor selection (`selected_doc: usize` in > [unresolved: src/tui/state/app.rs#App).] A user who wants to act on several documents at once -- mark iterations 1-5 and run one agent that drives all five to a shared goal -- has no way to express the set. The render scope (`document`, `child_types`, `context`) is singular, the dialog resolves templates for one type, and `AgentContext` carries one `doc_path`.

The TUI has no multi-selection primitive at all. List navigation moves a single cursor; there is no notion of a marked set. This is a gap below the agent feature: selection is a general TUI capability that other operations (bulk status change, bulk linking) would also consume, but none exists today.

This is not orchestration. The rejected daemon line ([[RFC-036|RFC-036-agent-orchestration-daemon]], [[RFC-041|RFC-041-agent-orchestration-daemon-revised]]) proposed a long-lived scheduler leasing work across many agents. This RFC proposes the opposite: a user marks a set by hand and hands it to a single foreground or background agent, exactly as the single-document path does today, with one more document in scope.

## Intent

Add a general multi-selection primitive to the TUI, and make agent dispatch its first and only v1 consumer.

- A marked set lives in TUI state, keyed by document id. The user toggles membership with `space`; marked documents render with a marker. The existing cursor is unchanged.
- Dispatching an agent over a marked set is single-launch: one agent, the whole set in scope. There is no fan-out (no per-document spawn) and so no orchestration lifecycle to manage.
- A multi-document run renders against a `documents` list rather than a singular `document`. A template declares which world it belongs to.
- Headless and interactive both extend to the set the same way they handle one document in [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]]: one background spawn, or one terminal handover, over the set.

The primitive is deliberately larger than its consumer. Marking documents is useful independent of agents; bulk non-agent operations are admitted later (dictum 6: the abstraction earns its place once a second consumer exists). v1 ships only the agent consumer.

## Design

### Selection primitive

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
``` gains a marked set alongside the existing cursor:

@draft MarkedSet {
ids: BTreeSet<String>,
}

Membership is keyed by **document id, not list index**. The list re-sorts and filters (search, type filter); an index identifies a different document after a re-sort, an id does not. `space` toggles the cursor document's id in the set. Marked documents render with a leading marker in the list. The set is cleared after an action dispatches and on `Esc`. The cursor (`selected_doc`) is untouched: marking and navigating are independent, so the user moves the cursor to each target and toggles it without losing the set.

This is engine-free TUI state (dictum 3: selection is a rendering/interaction concern, not an engine one). No new engine interface is required to track a set of ids the TUI already knows.

### Dispatch is single-launch, not fan-out

When the user opens the agent dialog with a non-empty marked set, a selected action spawns **one** agent over the whole set. It does not spawn one agent per document. Fan-out (N spawns, N records, N lifecycles to poll and reconcile) is the orchestration shape this project rejected ([[RFC-036|RFC-036-agent-orchestration-daemon]] / [[RFC-041|RFC-041-agent-orchestration-daemon-revised]]); single-launch keeps a multi-document run identical in lifecycle to a single-document run -- one `AgentRecord` for headless, none for interactive ([[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]]).

Because there is exactly one launch, no per-template `scope: each|all` selector is needed. The set is the unit of work.

### Render scope for a set

A multi-document run renders against a list, not a singular document:

- `documents`: the marked set, each entry exposing the same fields as [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]]'s `document` (`id`, `title`, `type`, `body`, `status`, `path`). A template iterates it: `{% for d in documents %}{{ d.id }} {{ d.title }}{% endfor %}`.

There is no singular `document` in a multi-document run. Per-document lineage `context` (the `resolve_chain` DAG variable [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]] adds) is out of scope for sets in v1: a per-document ancestor chain across an arbitrary set is heavy and has no single consumer yet. Templates reference per-document fields only.

### Template arity and dialog gating

Because the multi render scope exposes `documents` and no `document`, a single-document template (`{{ document.id }}`) rendered over a set hits minijinja strict-undefined and errors, and vice versa. The arity is a property of the template, so it is declared in frontmatter. [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]]'s `AgentPrompt` gains an optional flag:

@draft AgentPrompt {
multi: bool,
}

`multi` defaults to `false` (the single-document template of [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]]). A `multi: true` template renders against `documents`.

The dialog gates on the marked set so every offered action is runnable:

- Marked set empty: offer the single-document (`multi: false`) templates, exactly as [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]] does for the cursor document.
- Marked set non-empty: offer only `multi: true` templates, rendered against the set.

A template is never offered in a mode it cannot render, so a selection cannot produce a strict-undefined error.

### Type gating across a heterogeneous set

[[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]] gates templates per type (the `agents` list on `TypeDef`). A marked set may span types (iterations and a story). The resolved action set is the **intersection**: a `multi: true` template is offered only if every marked document's type lists it. A template valid for iterations but not stories disappears the moment a story joins the set. Intersection is the safe rule -- every offered action is one the project sanctioned for every document it will touch. Union would offer actions a document's type never opted into.

### Headless vs interactive over a set

[[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]]'s `AgentContext` carries a single `doc_path`. A multi-document run carries the set:

@draft AgentContext {
doc_paths: Vec<PathBuf>,
}

The single-document path is the one-element case. The headless multi run is one `ClaudeP` spawn with the rendered `documents` prompt; it records one `AgentRecord` and returns immediately ([[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]]'s responsive background flow, unchanged in lifecycle).

The interactive multi run is one terminal handover -- a single handover cannot fan out to N concurrent sessions. The engine exports `$LAZYSPEC_DOC_PATHS` (the set's paths, newline-separated) instead of [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]]'s singular `$LAZYSPEC_DOC_PATH`, alongside `$LAZYSPEC_PROMPT`. The configured `[agents] interactive` command references it. The suspend/run/restore sequence is unchanged (it is indifferent to how many paths the command sees).

### Custom prompt over a set

[[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]]'s freeform Custom entry extends to the set: the typed text is the prompt, the marked set's paths are the document context, and it spawns one headless agent (no template, runtime-default tools). It mirrors the single-document Custom entry with `documents` in place of `document`.

## Interfaces

- @draft MarkedSet -- the TUI marked set, keyed by document id; toggled by `space`, cleared on dispatch/`Esc`.
- **src/tui/state/app.rs** @ `ad44f28` (App)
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
``` -- gains the marked set alongside `selected_doc`.
- @draft AgentPrompt -- [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]]'s template model gains `multi: bool` (default `false`).
- @draft AgentContext -- [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]]'s spawn input generalises `doc_path: PathBuf` to `doc_paths: Vec<PathBuf>`.
- > [unresolved: src/tui/agent.rs#AgentSpawner] -- dispatches a single spawn over the marked set; renders the `documents` scope.

## Stories

1. **Marked-set selection primitive.** Add the marked set (by id) to TUI state. `space` toggles the cursor document. Render a marker on marked rows. Clear on dispatch and `Esc`. No agent behaviour yet -- this slice is the visible, independently shippable primitive.

2. **Multi render scope + template arity + dialog gating.** Add `documents` to the render context. Add `multi: bool` (default `false`) to `AgentPrompt` frontmatter. Gate the dialog: single-document templates when the set is empty, `multi: true` templates (intersection across the marked types) when it is non-empty. No template is offered in a mode it cannot render.

3. **Headless multi dispatch.** Generalise `AgentContext` to `doc_paths: Vec<PathBuf>`. Dispatch a selected `multi: true` template as one headless spawn over the set, rendering `documents`, recording one `AgentRecord`. Extend Custom prompt to the set.

4. **Interactive multi dispatch.** Export `$LAZYSPEC_DOC_PATHS` (newline-separated) for an interactive multi run. Dispatch a `multi: true` interactive template through the existing suspend/run/restore handover over the set.

## Out of scope

- Fan-out / per-document spawn. Dispatch is single-launch; one agent over the set. The orchestration lifecycle (per-document records, polling, reconciliation) is the rejected daemon line ([[RFC-036|RFC-036-agent-orchestration-daemon]] / [[RFC-041|RFC-041-agent-orchestration-daemon-revised]]).
- Bulk non-agent operations (status change, linking, deletion) over the marked set. The selection primitive admits them; no second consumer ships here (dictum 6).
- Range / visual select (`V`-style motion to mark a span). v1 is toggle-only; range select layers on the same set later.
- Per-document lineage `context` for a set. The singular path keeps [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]]'s `context`; sets expose per-document fields only.
- Any daemon, lease, or worktree machinery.

---

## Relations

**Related to**

- ⚫ [[ADR-018|ADR-018-multi-document-agent-dispatch-is-single-launch-over-a-documents-render-scope-not-fan-out]] ~~Multi-document agent dispatch is single-launch over a documents render scope, not fan-out~~
- 🟢 [[RFC-046|RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates]] Pluggable agent runtime and user-authored prompt templates
- 🟣 [[RFC-073|RFC-073-tui-rethink-one-list-many-scopes-a-command-palette]] TUI rethink: one list, many scopes, a command palette

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_018["ADR-018 Multi-document agent dispatch is single-launch over a documents render scope, not fan-out"]
  RFC_046["RFC-046 Pluggable agent runtime and user-authored prompt templates"]
  RFC_047["RFC-047 TUI multi-document selection and agent dispatch"]
  RFC_073["RFC-073 TUI rethink: one list, many scopes, a command palette"]
  RFC_047 -->|related-to| RFC_046
  ADR_018 -->|related-to| RFC_047
  RFC_073 -->|related-to| RFC_047
  style RFC_047 stroke-width:3px
```

</details>

<sub>Source: [docs/rfcs/RFC-047-tui-multi-document-selection-and-agent-dispatch.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/rfcs/RFC-047-tui-multi-document-selection-and-agent-dispatch.md) · mirror, do not edit here</sub>
