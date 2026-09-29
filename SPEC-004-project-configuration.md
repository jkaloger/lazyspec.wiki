# SPEC-004 — Project Configuration

🟡 `draft` · [[spec|Specs]] · 2026-03-25 · jkaloger · edited 2026-09-07
[[#engine|Tag-engine]] [[#config|Tag-config]]

## Summary

All project configuration lives in a single `.lazyspec.toml` file at the repository root. Every field is optional. When the file is absent or a field is omitted, the system applies built-in defaults that reproduce the original hardcoded behavior. The configuration surface covers document type definitions, validation rules, numbering strategies, naming patterns, filesystem paths, and UI preferences.

## Config Loading

**src/engine/config.rs** @ `ad44f28` (Config)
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

The `Config::load` method checks for `.lazyspec.toml` at the project root via the injected `FileSystem` trait. If the file exists, its contents are passed to `Config::parse`; otherwise `Config::default()` produces the full default configuration. There is no config merging: the file either exists and is parsed in full, or defaults apply wholesale.

**src/engine/config.rs** @ `ad44f28` (RawConfig)
```rust
struct RawConfig {
    /// The document types this project declares, one per `[[types]]` block. At
    /// least one type is required.
    types: Option<Vec<TypeDef>>,
    /// The relationship vocabulary, one per `[[relationships]]` block. Each
    /// declares a name and optional inverse; the block is required.
    relationships: Option<Vec<RelationshipDef>>,
    // The retired `[[rules]]` table, read as opaque values and never as a
    // shape: nothing in the load path understands a rule any more, and the one
    // command that still does -- `fix --config` -- reads the source text
    // itself. The field survives its type only so a config still declaring the
    // table is refused by name rather than silently ignored (STORY-259,
    // ADR-011). It is absent from the schema for the same reason: `[[rules]]`
    // is not part of the config language the schema documents.
    #[schemars(skip)]
    rules: Option<Vec<toml::Value>>,
    /// The document DAG's edge kinds, one per `[[edges]]` block: source type,
    /// permitted target types, the relationship realizing the edge, and the
    /// severity of its absence.
    // `via` is optional on the raw shape only so its absence can be reported
    // against the edge by name; the schema documents the field as required.
    #[schemars(with = "Option<Vec<EdgeDef>>")]
    edges: Option<Vec<RawEdgeDef>>,
    /// The `[templates]` block: where Markdown document templates live.
    templates: Option<Templates>,
    /// The `[naming]` block: the filename pattern new documents are created
    /// under (e.g. `{type}-{n:03}-{title}.md`).
    naming: Option<Naming>,
    /// The `[tui]` block: terminal UI preferences (status bar, multiline
    /// rendering, graph columns, ASCII diagrams, status colours).
    tui: Option<UiConfig>,
    /// The `[numbering]` block: `sqids` and `reserved` sub-tables backing the
    /// `sqids`/`reserved` numbering strategies used by types.
    numbering: Option<RawNumbering>,
    /// The maximum number of distinct `@ref` code-reference targets a document
    /// may embed before `validate` warns that it should be split. Defaults to 15.
    #[serde(default)]
    ref_count_ceiling: Option<usize>,
    /// The `[certification]` block: whether document bodies are normalized on
    /// write, with optional per-document overrides.
    #[serde(default)]
    certification: Option<CertificationConfig>,
    /// The `[github]` block: repo coordinates and cache TTL. Required when any
    /// type uses a GitHub-backed store.
    github: Option<GithubConfig>,
    /// The `[agents]` block: the interactive agent run-mode shell command.
    #[serde(default)]
    agents: Option<AgentsConfig>,
    /// The `[skills]` block: the router skill entry name that `skills install`
    /// uses (default `lazy`).
    #[serde(default)]
    skills: Option<SkillsConfig>,
    /// The `[web]` block: overrides for the GitHub repo coordinates (owner,
    /// repo, branch) the read-only web view deep-links against.
    #[serde(default)]
    web: Option<WebConfig>,
    /// The `[git-ref]` block: the remote the git-ref store targets (default
    /// `origin`).
    #[serde(rename = "git-ref", default)]
    git_ref: Option<GitRefConfig>,
    /// The `[governs]` block: the files that must be governed, the severity of
    /// an ungoverned one, and the code root globs resolve against.
    #[serde(default)]
    governs: Option<GovernsConfig>,
    /// The `[staleness]` block: the age thresholds the staleness bands step at.
    #[serde(default)]
    staleness: Option<StalenessConfig>,
    /// External commands bound to lazyspec events, one per `[[hooks]]` block:
    /// `validate` hooks add findings, `pre-transition` hooks can block a status
    /// change or return body updates saved with it.
    #[serde(default)]
    hooks: Option<Vec<HookDef>>,
    /// `extends`: point this config at another directory's `.lazyspec.toml`
    /// instead of declaring `[[types]]`/`[[relationships]]` locally -- the
    /// whole config, since STORY-284's exclusivity rule forbids any sibling
    /// key. [`extends::probe`] reads this out of the raw TOML text before
    /// `RawConfig` deserializes, so this field is never read here; it exists
    /// only so `config schema` documents the key.
    #[allow(dead_code)]
    #[serde(default)]
    extends: Option<String>,
}
```

Parsing uses a `RawConfig` intermediate struct. TOML is deserialized into `RawConfig` first, then the `parse` method resolves fallbacks field-by-field. This two-phase approach lets individual sections default independently: a file that only sets `[[rules]]` still gets default types, naming, and templates.

## Type Definitions

**src/engine/config.rs** @ `ad44f28` (TypeDef)
```rust
pub struct TypeDef {
    /// The type's canonical singular name, used as its identifier in commands,
    /// relationships, and edges (e.g. `rfc`, `story`).
    pub name: String,
    /// The plural label shown in the TUI and used for grouping (e.g. `rfcs`).
    pub plural: String,
    /// The directory this type's documents live in, relative to the project
    /// root (e.g. `docs/rfcs`). Directories derive entirely from each type's
    /// own `dir`; there is no separate `[directories]` table.
    pub dir: String,
    /// The uppercase ID prefix for this type's document IDs (e.g. `RFC` yields
    /// `RFC-001`).
    pub prefix: String,
    /// An optional glyph shown beside this type in the TUI (e.g. `●`).
    pub icon: Option<String>,
    /// How new document numbers are assigned for this type: `incremental`
    /// (default), `sqids`, or `reserved`. See the `[numbering]` sections for
    /// the `sqids`/`reserved` configuration each strategy requires.
    #[serde(default)]
    pub numbering: NumberingStrategy,
    /// When true, documents of this type are authored as `PREFIX-n-slug/index.md`
    /// inside their own subdirectory rather than as a flat `.md` file.
    #[serde(default)]
    pub subdirectory: bool,
    /// The storage backend for this type's documents: `filesystem` (default),
    /// `github-issues`, `github-milestones`, `github-projects`, `git-ref`,
    /// `clickup-tasks`, or `git`.
    #[serde(default)]
    pub store: StoreBackend,
    /// The clone URL of the repository holding this type's documents. Required
    /// when `store = "git"`, rejected on every other store; `dir` is then
    /// relative to the clone root (RFC-072 "The git store").
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub remote: Option<String>,
    /// The branch checked out in the `git` store's clone. Absent means the
    /// remote's default branch. Only valid beside `remote`.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub branch: Option<String>,
    /// When true, this type holds at most one document (e.g. a project
    /// convention), so `create` and numbering treat it as a singleton.
    #[serde(default)]
    pub singleton: bool,
    /// The name of another declared type that contains this one, if any. This
    /// type's documents live under that type's `dir` and share its store
    /// backend, and that type must be a `singleton`; `validate` reports
    /// `ParentTypeNotSingleton` and `ParentTypeViolation` otherwise. Containment
    /// only: it constrains no relationship, since linking is governed by
    /// `[[edges]]` alone.
    #[serde(default)]
    pub parent_type: Option<String>,
    /// The ordered list of agent action skill names offered for this type. An
    /// absent or empty list turns agent mode off for the type.
    #[serde(default)]
    pub agents: Vec<String>,
    /// A short statement of what documents of this type are for, surfaced to
    /// authors and agents as authoring guidance.
    #[serde(default)]
    pub intent: Option<String>,
    /// The authorship ceiling for this type -- how much of a document's body an
    /// AI may write: `human`, `assisted` (default), or `generated`.
    #[serde(default)]
    pub authorship: Authorship,
    /// What drives this type's staleness band: `age` (default), banding by the
    /// `[staleness]` thresholds, or `drift`, going stale on any change under a
    /// document's `governs` globs since its review anchor.
    #[serde(default)]
    pub staleness: StalenessDriver,
    /// The valid statuses (`states`) and permitted transitions (`edges`) for
    /// this type. `update --status` is gated by these edges; a lifecycle with
    /// states but no edges is unconstrained.
    #[serde(default)]
    pub lifecycle: Lifecycle,
    /// Declared custom frontmatter attributes for this type, each with a name,
    /// kind, requiredness, and (for `enum` kinds) permitted values.
    #[serde(default)]
    pub attributes: Vec<AttrDef>,
    /// Overrides the default `lazyspec:{name}` GitHub label used to identify
    /// this type's issues, for `github-issues`-backed types. Unused by other
    /// stores.
    #[serde(default, rename = "github_label")]
    pub label_override: Option<String>,
    /// A GitHub label naming this type as a classification signal, distinct
    /// from `label_override`'s identity label. Drives discovery/matching and,
    /// when set, replaces the `lazyspec:{name}` identity label as the sole
    /// label attached on create (see `github_create_labels`).
    #[serde(default)]
    pub github_issue_tag: Option<String>,
    /// A GitHub native issue type naming this type as a classification signal.
    /// Drives discovery and classification, and is pushed on create; when set,
    /// it replaces the `lazyspec:{name}` identity label (see
    /// `github_create_labels`).
    #[serde(default)]
    pub github_issue_type: Option<String>,
    /// The id of a `github-projects`-backed document (e.g. `PROJECT-7`) whose
    /// board's `Status` single-select field is the authority for this type's
    /// lifecycle. That field's options become the type's `lifecycle` states,
    /// persisted at fetch, and each document's status is its own `Status` cell on
    /// that board -- so fetch adds a document of the type that is not yet an item
    /// of the board to it, leaving the new item's cell empty. Only the nominated
    /// board is authoritative: any other board a document belongs to still
    /// contributes plain `PROJECT-n.<field>` attributes and does not affect
    /// lifecycle. Unused by other stores.
    #[serde(default)]
    pub status_authority: Option<String>,
    /// The ClickUp List id this type binds to, for `clickup-tasks`-backed types.
    /// Each such type materializes exactly one bound List's tasks. Unused by
    /// other stores.
    #[serde(default)]
    pub clickup_list_id: Option<String>,
    /// The ClickUp custom task type (`custom_item_id`) stamped on this type's
    /// tasks, for `clickup-tasks`-backed types. A numeric id only -- name->id
    /// resolution is deferred. Setting it on any other store is a config error.
    /// Unused by other stores.
    #[serde(default)]
    pub clickup_task_type: Option<i64>,
    /// Maps a lazyspec name to the ClickUp custom-field uuid that holds it, for
    /// anything with no native ClickUp field (RFC-056 §Field mapping). The
    /// reserved key [`CLICKUP_RELATIONS_FIELD`] names the *text* field carrying
    /// the serialized relations block; every other key names a non-native
    /// attribute. Read via [`TypeDef::clickup_field_id`] (name -> uuid, the write
    /// direction) and [`TypeDef::clickup_field_name`] (uuid -> name, the decode
    /// direction). Unused by other stores.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub clickup_custom_field_map: Option<HashMap<String, String>>,
}
```

Each document type is a `TypeDef` with required fields `name`, `plural`, `dir`, and `prefix`, plus optional `icon`, `numbering` (defaulting to `Incremental`), and `subdirectory` (defaulting to `false`). The `subdirectory` flag controls whether the type stores documents as directories containing an `index.md` rather than flat files.

When `[[types]]` is present in the TOML, those definitions replace the defaults entirely. When absent, the parser checks for a legacy `[directories]` section and synthesizes types from it via `types_from_directories`. If neither is present, `default_types` provides five built-in types: rfc, story, iteration, adr, and spec. The spec type is the only default with `subdirectory = true`.

> [unresolved: src/engine/config.rs#default_types]

The legacy path (`types_from_directories`) only produces four types (rfc, story, iteration, adr) since the old `Directories` struct has no spec field. This means projects relying on the legacy `[directories]` section do not get the spec type.

## Numbering Strategies

**src/engine/config.rs** @ `ad44f28` (NumberingStrategy)
```rust
pub enum NumberingStrategy {
    #[default]
    Incremental,
    Sqids,
    Reserved,
}
```

The `NumberingStrategy` enum has three variants: `Incremental` (the default), `Sqids`, and `Reserved`. Each type definition carries its own numbering strategy, set per-type in the TOML.

### Sqids

**src/engine/config.rs** @ `ad44f28` (SqidsConfig)
```rust
pub struct SqidsConfig {
    pub salt: String,
    #[serde(default = "default_sqids_min_length")]
    pub min_length: u8,
}
```

When any type uses `Sqids` numbering, a `[numbering.sqids]` section must be present with a non-empty `salt`. The `min_length` field defaults to 3 and must fall between 1 and 10 inclusive. Validation at parse time rejects configurations that reference sqids numbering without the required section or with out-of-range values.

### Reserved

**src/engine/config.rs** @ `ad44f28` (ReservedConfig)
```rust
pub struct ReservedConfig {
    #[serde(default = "default_reserved_remote")]
    pub remote: String,
    pub format: ReservedFormat,
    #[serde(default = "default_reserved_max_retries")]
    pub max_retries: u8,
}
```

The `Reserved` strategy coordinates number allocation across distributed contributors via git refs. Its configuration requires a `[numbering.reserved]` section with a `format` field (either `incremental` or `sqids`) and optional `remote` (defaults to `"origin"`) and `max_retries` (defaults to 5). When `format` is `sqids`, the parser additionally validates that a `[numbering.sqids]` section with a valid salt is present. An empty `remote` string is rejected at parse time.

## Validation Rules

> [unresolved: src/engine/config.rs#ValidationRule]

Two rule shapes exist, discriminated by a `shape` tag in the TOML. A `parent-child` rule requires documents of one type to link to documents of another type via a named relation. A `relation-existence` rule requires documents of a given type to have at least one relation of any kind. Both shapes carry a `severity` field that is either `error` or `warning`.

> [unresolved: src/engine/config.rs#default_rules]

When no `[[rules]]` section is present, three default rules apply: stories should implement rfcs (warning), iterations must implement stories (error), and adrs must have at least one relation (error). Providing any `[[rules]]` section replaces the defaults entirely.

## Naming and Filesystem

The `Naming` struct holds a single `pattern` string. The default is `{type}-{n:03}-{title}.md`, which produces filenames like `RFC-001-my-title.md`. The `FilesystemConfig` struct groups a `Directories` mapping (derived from type definitions when not explicitly set) and a `Templates` struct pointing at the template directory (defaulting to `.lazyspec/templates`).

## UI Configuration

**src/engine/config.rs** @ `ad44f28` (UiConfig)
```rust
pub struct UiConfig {
    #[serde(default)]
    pub ascii_diagrams: bool,
    #[serde(default)]
    pub statusbar: StatusBarConfig,
    #[serde(default)]
    pub multiline: MultiLineConfig,
    #[serde(default)]
    pub graph: GraphConfig,
    /// The `[tui.table]` block: the doc-table columns for the types view. Column
    /// ids are the built-ins `status` / `tags` / `provenance` / `related` plus any
    /// declared attribute name. Carries a serde default so a config without the
    /// block still loads with today's visual column set.
    #[serde(default)]
    pub table: TableConfig,
    /// The `[tui.status_colors]` table: per-status colour overrides mapping a
    /// status name to a raw colour string (named ANSI colour or `#rrggbb` hex).
    /// Parsing into a concrete colour happens TUI-side, not in the engine.
    #[serde(default)]
    pub status_colors: BTreeMap<String, String>,
    /// The `[tui] viewer` command spawned by `show --open` (and the TUI open
    /// keybind) to view a document that has no web URL -- git-ref/clickup docs
    /// and filesystem docs whose repo coords don't resolve. Absent -> opening
    /// such a document errors rather than guessing a viewer.
    #[serde(default)]
    pub viewer: Option<String>,
}
```

The `[tui]` section contains a single boolean, `ascii_diagrams`, which defaults to `false`. When enabled, the TUI renders diagrams using ASCII characters instead of Unicode box-drawing glyphs.

---

<sub>Source: [docs/specs/SPEC-004-project-configuration.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/specs/SPEC-004-project-configuration.md) · mirror, do not edit here</sub>
