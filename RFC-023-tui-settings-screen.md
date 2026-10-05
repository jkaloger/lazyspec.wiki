# RFC-023 — TUI Settings Screen

🟢 `accepted` · [[rfc|RFCs]] · 2026-03-15 · jkaloger · edited 2026-06-21
[[#tui|Tag-tui]] [[#config|Tag-config]] [[#settings|Tag-settings]]

> **Related to** [[RFC-013|RFC-013-custom-document-types]] Custom document types 🟢
>
> **Related to** [[RFC-018|RFC-018-tui-interaction-enhancements]] TUI Interaction Enhancements 🟢

## Problem

Configuring lazyspec requires editing `.lazyspec.toml` by hand. Users need to know the config schema, find the file, open it in an editor, and get the TOML syntax right. There's no way to discover what's configurable without reading docs or source code.

This is friction that compounds. New users don't know config exists. Experienced users context-switch out of the TUI to tweak settings. Typos in TOML cause silent misbehavior (unknown keys are ignored).

## Intent

Add a settings view to the TUI that surfaces the current configuration and allows editing it in-place. The settings screen is a new view mode (accessible alongside Types, Filters, Metrics, Graph) that reads from and writes back to `.lazyspec.toml`.

The goal is discoverability first, editing second. Even a read-only settings view would be valuable, showing users what's configurable and what the current values are.

## Design

### View Mode

Settings becomes a new `ViewMode` variant, accessible via a number key (likely `5` or `0`). It follows the same flat navigation pattern as other modes.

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

The settings screen has two panels:

```
┌─ Categories ────────┐ ┌─ Settings ──────────────────────────────┐
│  General             │ │  naming.pattern: "{type}-{n:03}-{title}"│
│  Document Types      │ │  ref_count_ceiling: 15                  │
│  Relationships       │ │  templates.dir: ".lazyspec/templates"   │
│  Validation Rules    │ │                                         │
│  Numbering           │ │                                         │
│  GitHub              │ │                                         │
│  Coordination        │ │                                         │
│  Certification       │ │                                         │
│  Agents              │ │                                         │
│▸ Interface           │ │  ── Interface ──                        │
│                      │ │  ascii_diagrams: false                  │
│                      │ │  statusbar.enabled: true                │
│                      │ │  multiline.max_expanded_height: 5       │
└──────────────────────┘ └─────────────────────────────────────────┘
```

Left panel: categories derived from config structure. Right panel: settings within the selected category, rendered as a two-column table (field, value) with a header row and a selection cursor, matching the table rendering used by the document list (`> [unresolved: src/tui/views/panels.rs#draw_doc_list`)] and the agents screen. The settings right panel is the only data view that diverged into a `Paragraph`; this aligns it.

### Interaction model

Editing operates **directly on the focused field** rather than via an `$EDITOR` handoff. Scalar edits (text, numeric, nullable, duration, list) happen inline in the right panel; enum selection opens a variant-picker overlay (the one overlay case, since cycling hides the available variants). This contrasts with document mutations, which either open an overlay (`CreateForm`, `StatusPicker`, `LinkEditor`) or suspend the TUI to run `$EDITOR`.

**`Enter` is the single entry point for field interaction.** `j`/`k` move between fields; `Enter` on the focused field acts by editor type:
- text / numeric / nullable / duration / list -> begins an inline edit (`Esc` cancels, `Enter` confirms the value into the buffer)
- bool -> flips the value
- enum -> opens the variant picker (`j`/`k` to choose, `Enter` selects, `Esc` cancels)
- status-bar zone -> opens the zone-ordering editor
- read-only -> no-op

There is no separate `Space` binding; every field is reached the same way, so the user never has to know which key a given field type wants.

**Commit is atomic via a dirty buffer.** Confirmed edits accumulate in an in-memory `Config` buffer, not the file. A `dirty` indicator marks unsaved changes. `w` (or `Ctrl-S`) validates the *whole* buffer (including cross-field constraints) and, if valid, writes `.lazyspec.toml` once. `q`/`Esc` out of the view with unsaved changes prompts save/discard. The file never holds an invalid intermediate state, and a multi-field edit (e.g. switching a type to `sqids` numbering and supplying its salt) saves as one unit.

**Edits apply live after a successful save.** Today `Config` is loaded once at startup and threaded by clone through the TUI; the file watcher watches the document type dirs, *not* `.lazyspec.toml` (`> [unresolved: src/tui/infra/event_loop.rs`).] So a config write does not currently propagate. The settings screen must make the session `Config` reloadable: on save it re-loads `Config`, rebuilds the `Store`, and re-establishes the watcher over the (possibly changed) type dirs, then redraws. `.lazyspec.toml` itself is also watched so an external change (e.g. `git pull`) reloads when the buffer is clean, or warns with keep/discard when the buffer is dirty. Config is not a lease-managed document; the lease system ([[RFC-018|RFC-018-tui-interaction-enhancements]]) applies to documents, not the config file.

### Categories

Categories map directly to `.lazyspec.toml` sections. The full config surface lives in `src/engine/config.rs#Config`:

| Category | Config Section | Fields |
|----------|---------------|--------|
| General | top-level | `naming.pattern`, `ref_count_ceiling`, `templates.dir` |
| Document Types | `[[types]]` | `name`, `plural`, `dir`, `prefix`, `icon`, `numbering`, `subdirectory`, `store`, `singleton`, `parent_type`, `agents` |
| Relationships | `[[relationships]]` | `name`, `inverse` |
| Validation Rules | `[[rules]]` | `parent-child` / `relation-existence` variants |
| Numbering | `[numbering.sqids]`, `[numbering.reserved]` | `salt`, `min_length` / `remote`, `format`, `max_retries` |
| GitHub | `[github]` | `repo`, `cache_ttl` |
| Coordination | `[coordination]` | `remote`, `lease_duration`, `grace_period`, `max_push_retries`, `max_clock_skew` |
| Certification | `[certification]` | `normalize`, `overrides` (per-spec map) |
| Agents | `[agents]` | `interactive` |
| Interface | `[tui]` | `ascii_diagrams`, `statusbar` (`enabled`, `left`, `center`, `right`), `multiline` (`max_expanded_height`) |

**src/engine/config.rs** @ `3131a15` (Config)
```rust
pub struct Config {
    #[serde(flatten)]
    pub documents: DocumentConfig,
    #[serde(flatten)]
    pub filesystem: FilesystemConfig,
    // Serialized so `to_toml` writes `[[relationships]]` into the config it emits,
    // but deserialized via `RawConfig` in `Config::parse`, not the derive.
    #[serde(skip_deserializing)]
    pub relationships: Vec<RelationshipDef>,
    #[serde(rename = "tui")]
    pub ui: UiConfig,
    // Serialized so `to_toml` writes `[[edges]]` into the config it emits, but
    // deserialized via `RawConfig` in `Config::parse`, not the derive. An empty
    // set is skipped: a bare `edges = []` key would be hoisted above the tables
    // and collide with any `[[edges]]` header the user later appends.
    #[serde(skip_deserializing, skip_serializing_if = "Vec::is_empty")]
    pub edges: Vec<EdgeDef>,
    #[serde(skip)]
    pub ref_count_ceiling: usize,
    #[serde(default)]
    pub certification: CertificationConfig,
    #[serde(default)]
    pub agents: AgentsConfig,
    #[serde(default)]
    pub skills: SkillsConfig,
    /// The optional `[web]` repo-coordinate overrides (RFC-052). `None` when the
    /// table is absent.
    #[serde(skip)]
    pub web: Option<WebConfig>,
    /// The `[git-ref]` table: the remote the git-ref store fetches from (and,
    /// later, pushes to). Defaults to `origin`. Serialized into `config --json`
    /// but parsed via `RawConfig`.
    #[serde(rename = "git-ref", default, skip_deserializing)]
    pub git_ref: GitRefConfig,
    /// The `[governs]` table: which files must be owned by a document, how
    /// loudly to report the ones that are not, and the code root globs resolve
    /// against. Serialized into `config --json` but parsed via `RawConfig`.
    #[serde(default, skip_deserializing)]
    pub governs: GovernsConfig,
    /// The `[staleness]` table: the age thresholds the `fresh`/`aging`/`stale`
    /// bands step at. Serialized into `config --json` but parsed via `RawConfig`.
    #[serde(default, skip_deserializing)]
    pub staleness: StalenessConfig,
    /// The `[[hooks]]` table (RFC-075): external commands bound to lazyspec
    /// events. Serialized into `config --json` but parsed via `RawConfig`.
    #[serde(default, skip_deserializing, skip_serializing_if = "Vec::is_empty")]
    pub hooks: Vec<HookDef>,
    /// The extended location this config resolved from, when its
    /// `.lazyspec.toml` declared only `extends` (STORY-284). `None` for a
    /// config that declares its own `[[types]]`. Skipped on both directions:
    /// `to_toml` never writes it (it is derived, not declared) and `config
    /// --json` reports it separately so it is never double-reported.
    #[serde(skip)]
    pub extends: Option<Extends>,
}
```

Each category renders the section's current values, falling back to the engine defaults where a section is absent (`[github]`, `[coordination]`, `[numbering.*]`, and `[agents]` are all optional). Optional sections that are unset render as `(unset)` rather than fabricating a section the user never wrote.

### Editing

Each field renders as an editable form element. The editor depends on the field type, which the settings screen derives from the `Config` struct:

| Field Type | Example | Editor |
|-----------|---------|--------|
| `String` | `naming.pattern`, `dir` | Inline text input |
| `bool` | `ascii_diagrams`, `certification.normalize` | Toggle (`Enter` flips) |
| `u8` / `usize` (bounded) | `sqids.min_length` (1-10), `ref_count_ceiling` | Numeric input, rejects out-of-range |
| `Option<String>` | `github.repo`, `parent_type`, `agents.interactive`, `inverse` | Nullable text input (empty = unset) |
| duration string | `lease_duration` (`60m`), `grace_period` (`2m`) | Text input, validated as a duration on save |
| `Vec<String>` | `agents`, `statusbar.left` | Comma-separated text input |
| `enum` | `numbering`, `store`, `format`, `severity`, rule `shape` | `Enter` opens a variant-picker overlay |

Enum variant sets are taken from the config enums: `numbering` is `incremental`/`sqids`/`reserved`, `store` is `filesystem`/`github-issues`/`git-ref`, reserved `format` is `incremental`/`sqids`, rule `severity` is `error`/`warning`, rule `shape` is `parent-child`/`relation-existence`.

Field-level editors reject malformed input as it is typed (numeric out of range, unparseable duration). The interaction mirrors the field-cycle and text-entry already in `CreateForm`.

**src/tui/state/forms.rs** @ `3131a15` (CreateForm)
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

### Collection sections (Types, Relationships, Rules, Overrides)

`[[types]]`, `[[relationships]]`, and `[[rules]]` are arrays of structs; `[certification.overrides]` is a keyed map (spec path to `{ normalize }`). All four render as an entry list within their category.

Navigation is **drill-in**: `j`/`k` move between entries, `Enter` on an entry replaces the right panel with that entry's field list (a breadcrumb such as `Document Types > rfc`), and `Esc` returns to the entry list. This keeps an 11-field `[[types]]` entry readable by editing one entry at a time.

Adding and removing entries:
- `n` inserts a default-seeded entry (a `[[types]]` entry from the `starter_types` shape, a rule defaulting to `parent-child`) and immediately drills into it so the user fills the fields
- `d` deletes the selected entry (with confirmation, following the delete pattern from [[RFC-004|RFC-004-tui-document-deletion]])

`[[relationships]]` is editable like any other collection, but `d` on the last entry is refused: a config with no `[[relationships]]` is a hard load error ([[ADR-011|ADR-011-strict-config-load-with-no-engine-baked-defaults]]), so the buffer guards against producing one.

### Dependency auto-scaffolding

Some edits create a dependency on another section. When a type's `numbering` is set to `sqids` (via the variant picker) and the buffer has no `[numbering.sqids]`, the buffer auto-inserts a default `[numbering.sqids]` (empty `salt`, `min_length = 3`), marks the required-but-empty `salt`, and offers to jump focus to it. The same applies to `numbering = "reserved"` (inserts `[numbering.reserved]`) and `store = "github-issues"` (inserts `[github]`). Save-time validation still enforces the constraint (a `sqids` salt must be non-empty), so auto-scaffolding guides the user without weakening validation.

### Validation and write-back

Save runs two layers of validation against the buffer before any write:

1. Field-level: already enforced as values are entered (range, parseability, enum membership).
2. Config-level cross-field constraints, mirroring `Config::parse`, surfaced as a footer error that blocks the save and jumps focus to the offending field:
   - A type with `numbering = "sqids"` requires `[numbering.sqids]` with a non-empty `salt` and `min_length` in `[1, 10]`.
   - A type with `numbering = "reserved"` requires `[numbering.reserved]`; if its `format = "sqids"`, the sqids salt is also required.
   - A type with `store = "github-issues"` requires a `[github]` section.
   - `[[relationships]]` must be non-empty.
   - Rule `child` / `parent` / `type` should name a declared `[[types]]` entry.

A valid buffer is written with `toml_edit` (preserving the file's existing formatting and comments) rather than serializing the `Config` struct. If `.lazyspec.toml` doesn't exist, the first save creates it, seeding `[[types]]` and `[[relationships]]` so the result is loadable.

Some type-field changes have consequences for documents already on disk. When a save changes a type's `dir`, `prefix`, or `store` and that type has existing documents, the save pauses and lists the affected documents (e.g. "12 docs in `docs/rfcs` will no longer be found; files are not moved"), requiring explicit confirmation. The settings screen edits config only; it does not move, rename, or renumber documents. After a confirmed write, validation runs and any new document warnings/errors show inline.

**src/engine/config.rs** @ `3131a15` (Config)
```rust
pub struct Config {
    #[serde(flatten)]
    pub documents: DocumentConfig,
    #[serde(flatten)]
    pub filesystem: FilesystemConfig,
    // Serialized so `to_toml` writes `[[relationships]]` into the config it emits,
    // but deserialized via `RawConfig` in `Config::parse`, not the derive.
    #[serde(skip_deserializing)]
    pub relationships: Vec<RelationshipDef>,
    #[serde(rename = "tui")]
    pub ui: UiConfig,
    // Serialized so `to_toml` writes `[[edges]]` into the config it emits, but
    // deserialized via `RawConfig` in `Config::parse`, not the derive. An empty
    // set is skipped: a bare `edges = []` key would be hoisted above the tables
    // and collide with any `[[edges]]` header the user later appends.
    #[serde(skip_deserializing, skip_serializing_if = "Vec::is_empty")]
    pub edges: Vec<EdgeDef>,
    #[serde(skip)]
    pub ref_count_ceiling: usize,
    #[serde(default)]
    pub certification: CertificationConfig,
    #[serde(default)]
    pub agents: AgentsConfig,
    #[serde(default)]
    pub skills: SkillsConfig,
    /// The optional `[web]` repo-coordinate overrides (RFC-052). `None` when the
    /// table is absent.
    #[serde(skip)]
    pub web: Option<WebConfig>,
    /// The `[git-ref]` table: the remote the git-ref store fetches from (and,
    /// later, pushes to). Defaults to `origin`. Serialized into `config --json`
    /// but parsed via `RawConfig`.
    #[serde(rename = "git-ref", default, skip_deserializing)]
    pub git_ref: GitRefConfig,
    /// The `[governs]` table: which files must be owned by a document, how
    /// loudly to report the ones that are not, and the code root globs resolve
    /// against. Serialized into `config --json` but parsed via `RawConfig`.
    #[serde(default, skip_deserializing)]
    pub governs: GovernsConfig,
    /// The `[staleness]` table: the age thresholds the `fresh`/`aging`/`stale`
    /// bands step at. Serialized into `config --json` but parsed via `RawConfig`.
    #[serde(default, skip_deserializing)]
    pub staleness: StalenessConfig,
    /// The `[[hooks]]` table (RFC-075): external commands bound to lazyspec
    /// events. Serialized into `config --json` but parsed via `RawConfig`.
    #[serde(default, skip_deserializing, skip_serializing_if = "Vec::is_empty")]
    pub hooks: Vec<HookDef>,
    /// The extended location this config resolved from, when its
    /// `.lazyspec.toml` declared only `extends` (STORY-284). `None` for a
    /// config that declares its own `[[types]]`. Skipped on both directions:
    /// `to_toml` never writes it (it is derived, not declared) and `config
    /// --json` reports it separately so it is never double-reported.
    #[serde(skip)]
    pub extends: Option<Extends>,
}
```

## Stories

1. **Settings view mode and read-only display** -- New `ViewMode::Settings`, category navigation across all ten categories, drill-in into collection entries, read-only rendering of every config field including optional sections (shown as `(unset)`). No editing yet. Wired to a number key.

2. **Reloadable session config** -- Make the TUI `Config` reloadable rather than a startup constant: a save (initially a no-op re-load) re-loads `Config`, rebuilds the `Store`, and re-establishes the watcher over the type dirs; `.lazyspec.toml` is added to the watch set. This is the foundation any write depends on.

3. **Inline scalar editing with atomic save** -- Field editors for text, bool, numeric (bounded), nullable, duration, list, and enum. Dirty buffer, `w`/`Ctrl-S` whole-config validation, `toml_edit` write-back, save/discard prompt on exit, live reload after save.

4. **Dependency auto-scaffolding** -- On enum edits that create a section dependency (`numbering` -> sqids/reserved, `store` -> github-issues), insert the dependent section with defaults, mark required-but-empty fields, offer to jump focus. Save-time validation enforces the constraint.

5. **Collection management** -- Drill-in add/delete for `[[types]]`, `[[relationships]]`, `[[rules]]`, and `[certification.overrides]`: `n` seeds a default entry and drills in, `d` deletes with confirmation, the last `[[relationships]]` entry is protected.

6. **Document-impact guard** -- Detect saves that change a type's `dir`/`prefix`/`store` for a type with existing documents, list the affected documents, and require confirmation before writing.

7. **Interface settings integration** -- Once [[RFC-022|RFC-022-tui-status-bar]] lands, the Interface category controls `[tui.statusbar]` component ordering (`left`/`center`/`right`) alongside `ascii_diagrams` and `[tui.multiline]`.

8. **Consistent settings rendering and interaction** (amendment, after Stories 1-7 shipped) -- Re-render the right panel as a two-column table (field, value) with a header row and a `TableState` selection cursor, matching `draw_doc_list`/`draw_agents_screen`. Unify field interaction on `Enter`: drop the `Space` binding and route `Enter` by editor type (inline edit for scalars, flip for bool, variant-picker overlay for enum, zone editor for status-bar zones, no-op for read-only). Inline edit-error and dependency-scaffold prompts move from text lines spliced into a `Paragraph` to table-compatible rendering.

---

## Relations

**Implemented by** — 0/8 complete

- 🟢 [[STORY-137|STORY-137-settings-view-mode-and-read-only-config-display]] Settings view mode and read-only config display
- 🟢 [[STORY-138|STORY-138-reloadable-session-config-and-config-file-watching]] Reloadable session config and config-file watching
- 🟢 [[STORY-139|STORY-139-inline-scalar-config-editing-with-atomic-save]] Inline scalar config editing with atomic save
- 🟢 [[STORY-140|STORY-140-config-dependency-auto-scaffolding]] Config dependency auto-scaffolding
- 🟢 [[STORY-141|STORY-141-settings-collection-management]] Settings collection management
- 🟢 [[STORY-142|STORY-142-document-impact-guard-on-type-field-changes]] Document-impact guard on type field changes
- 🟢 [[STORY-143|STORY-143-settings-interface-category-and-status-bar-ordering]] Settings Interface category and status bar ordering
- 🟢 [[STORY-144|STORY-144-consistent-settings-rendering-and-interaction]] Consistent settings rendering and interaction

**Related to**

- 🟢 [[RFC-013|RFC-013-custom-document-types]] Custom document types
- 🟢 [[RFC-018|RFC-018-tui-interaction-enhancements]] TUI Interaction Enhancements
- 🟢 [[RFC-058|RFC-058-toml-config-schema-for-llm-reference-and-lsp-autocomplete]] TOML config schema for LLM reference and LSP autocomplete

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_013["RFC-013 Custom document types"]
  RFC_018["RFC-018 TUI Interaction Enhancements"]
  RFC_023["RFC-023 TUI Settings Screen"]
  RFC_058["RFC-058 TOML config schema for LLM reference and LSP autocomplete"]
  STORY_137["STORY-137 Settings view mode and read-only config display"]
  STORY_138["STORY-138 Reloadable session config and config-file watching"]
  STORY_139["STORY-139 Inline scalar config editing with atomic save"]
  STORY_140["STORY-140 Config dependency auto-scaffolding"]
  STORY_141["STORY-141 Settings collection management"]
  STORY_142["STORY-142 Document-impact guard on type field changes"]
  STORY_143["STORY-143 Settings Interface category and status bar ordering"]
  STORY_144["STORY-144 Consistent settings rendering and interaction"]
  RFC_023 -->|related-to| RFC_013
  RFC_023 -->|related-to| RFC_018
  RFC_058 -->|related-to| RFC_023
  STORY_137 -->|implements| RFC_023
  STORY_138 -->|implements| RFC_023
  STORY_139 -->|implements| RFC_023
  STORY_140 -->|implements| RFC_023
  STORY_141 -->|implements| RFC_023
  STORY_142 -->|implements| RFC_023
  STORY_143 -->|implements| RFC_023
  STORY_144 -->|implements| RFC_023
  style RFC_023 stroke-width:3px
```

</details>

<sub>Source: [docs/rfcs/RFC-023-tui-settings-screen.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/rfcs/RFC-023-tui-settings-screen.md) · mirror, do not edit here</sub>
