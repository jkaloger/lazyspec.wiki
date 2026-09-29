# RFC-022 — TUI Status Bar

🟢 `accepted` · [[rfc|RFCs]] · 2026-03-15 · jkaloger · edited 2026-06-18
[[#tui|Tag-tui]] [[#ux|Tag-ux]] [[#status-bar|Tag-status-bar]]

> **Related to** [[RFC-011|RFC-011-tui-ux-refinements]] TUI UX Refinements 🟢
>
> **Related to** [[RFC-018|RFC-018-tui-interaction-enhancements]] TUI Interaction Enhancements 🟢

## Problem

The TUI has no persistent status information. Users can't see at a glance how many documents exist, whether validation is passing, or which filters are active. The only contextual information is the mode strip in the title bar (`[1]Types [2]Filters ...`) and whatever happens to be visible in the current view.

This means users have to:
- Run `lazyspec validate` separately to check project health
- Count documents manually or switch to Metrics mode
- Remember which type they're looking at when the type list scrolls off-screen

Terminal tools like neovim (via lualine/lightline), lazygit, and btop all solve this with a status bar that provides ambient awareness without demanding attention.

## Intent

Add a composable status bar to the bottom of the TUI, inspired by neovim's lualine. The bar is divided into sections (left, center, right) with configurable components. It occupies a single terminal row and updates reactively as state changes.

The status bar should feel like part of the TUI's existing visual language, not a bolt-on. It replaces the current `? help` hint from [[RFC-011|RFC-011-tui-ux-refinements]] by absorbing it into the right section.

## Design

### Layout

The status bar sits in the last row of the terminal, below all other content. It's a single-row widget with three alignment zones:

```
┌────────────────────────────────────────────────────────────────┐
│  ● Types  │  12 docs  3 ⚠  0 ✗       lazyspec v0.4      ? help │
│  [left]                  [center]                      [right] │
└────────────────────────────────────────────────────────────────┘
```

Each zone is a list of **components**. Components are small functions that read `App` state and return a `Span` (or nothing, if the component has nothing to show).

### Built-in Components

| Component | Zone | Output | Source |
|-----------|------|--------|--------|
| `mode` | left | Current `ViewMode` name with icon | `app.view_mode` |
| `type_filter` | left | Active type name when in Types mode | `app.selected_type` |
| `doc_count` | left | Count of visible documents | `app.doc_tree.len()` |
| `warnings` | center | Warning count from validation | `app.store.validate()` |
| `errors` | center | Error count from validation | `app.store.validate()` |
| `version` | center | `lazyspec v{VERSION}` | compile-time const |
| `help_hint` | right | `? help` | static |
| `search` | right | Active search query when searching | `app.search_query` |
| `git_branch` | right | Current git branch name | `git rev-parse` at startup |

Components that produce empty output are silently omitted (no blank separators).

### Rendering

> [unresolved: src/tui/ui.rs#draw]

The `draw` function currently splits the terminal into mode-specific areas. The status bar adds one constraint: reserve the bottom row before layout calculation.

```rust
@draft StatusBar {
    left: Vec<StatusComponent>,
    center: Vec<StatusComponent>,
    right: Vec<StatusComponent>,
}

@draft StatusComponent {
    // Each component is a function: &App -> Option<Span>
    // Returns None when the component has nothing to display
}
```

The bar renders by:
1. Evaluating each component in each zone
2. Filtering out `None` results
3. Joining spans with a separator (` │ ` for adjacent components in the same zone)
4. Left-aligning the left zone, centering the center zone, right-aligning the right zone
5. Drawing as a single `Paragraph` widget with styled background

### Styling

The status bar uses a distinct background color to visually separate it from content. Default: `Color::DarkGray` background, `Color::White` foreground. Individual components can override foreground color (e.g. warnings in yellow, errors in red).

### Configuration

The status bar is configurable via `.lazyspec.toml`:

```toml
[tui.statusbar]
enabled = true                              # default: true
left = ["mode", "type_filter", "doc_count"] # default
center = ["warnings", "errors"]             # default
right = ["version", "help_hint"]            # default
```

Omitting the `[tui.statusbar]` section entirely uses the defaults above. Setting `enabled = false` hides the bar and reclaims the row for content.

Invalid component names in config are silently ignored with a validation warning (consistent with how lazyspec handles other config issues).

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

### Git Branch

The git branch is read once at startup via `git rev-parse --abbrev-ref HEAD`. This is a blocking call but only runs once. If the command fails (not a git repo, git not installed), the `git_branch` component produces `None` and is omitted.

The branch is not refreshed during the session. This matches lazygit's behavior and avoids spawning processes on every render tick.

### Interaction with Existing UI

The `? help` hint currently renders in the bottom-left corner ([[RFC-011|RFC-011-tui-ux-refinements]]). With the status bar, the hint moves into the `help_hint` component in the right zone. The standalone hint rendering is removed.

The mode strip in the title bar remains unchanged. The status bar's `mode` component shows the current mode name with its icon, providing redundant-but-useful context, especially when the title bar is partially obscured by overlays.

Fullscreen mode (`Enter` on a document) hides the status bar to maximize preview space. Modal overlays render on top of the status bar.

## Stories

1. **Status bar widget and default components** -- `StatusBar` struct, built-in components (`mode`, `doc_count`, `warnings`, `errors`, `version`, `help_hint`), rendering in `draw()`, bottom-row layout reservation. Absorb `? help` hint.

2. **Git branch and search components** -- `git_branch` component (read at startup), `search` component (shows active query), `type_filter` component.

3. **Status bar configuration** -- `[tui.statusbar]` section in `.lazyspec.toml`, component ordering, `enabled` toggle. Config parsing and validation.

---

## Relations

**Implemented by** — 0/3 complete

- 🟢 [[STORY-105|STORY-105-status-bar-widget-and-default-components]] Status bar widget and default components
- 🟢 [[STORY-106|STORY-106-git-branch-search-and-type-filter-components]] Git branch, search, and type filter components
- 🟢 [[STORY-107|STORY-107-status-bar-configuration]] Status bar configuration

**Related to**

- 🟢 [[RFC-011|RFC-011-tui-ux-refinements]] TUI UX Refinements
- 🟢 [[RFC-018|RFC-018-tui-interaction-enhancements]] TUI Interaction Enhancements
- 🟣 [[RFC-073|RFC-073-tui-rethink-one-list-many-scopes-a-command-palette]] TUI rethink: one list, many scopes, a command palette

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_011["RFC-011 TUI UX Refinements"]
  RFC_018["RFC-018 TUI Interaction Enhancements"]
  RFC_022["RFC-022 TUI Status Bar"]
  RFC_073["RFC-073 TUI rethink: one list, many scopes, a command palette"]
  STORY_105["STORY-105 Status bar widget and default components"]
  STORY_106["STORY-106 Git branch, search, and type filter components"]
  STORY_107["STORY-107 Status bar configuration"]
  RFC_022 -->|related-to| RFC_011
  RFC_022 -->|related-to| RFC_018
  RFC_073 -->|related-to| RFC_022
  STORY_105 -->|implements| RFC_022
  STORY_106 -->|implements| RFC_022
  STORY_107 -->|implements| RFC_022
  style RFC_022 stroke-width:3px
```

</details>

<sub>Source: [docs/rfcs/RFC-022-tui-status-bar.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/rfcs/RFC-022-tui-status-bar.md) · mirror, do not edit here</sub>
