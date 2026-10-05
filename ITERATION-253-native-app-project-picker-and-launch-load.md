# ITERATION-253 — Native app project picker and launch-load

⚫ `superseded` · [[iteration|Iterations]] · 2026-07-01 · unknown · edited 2026-09-20

> **Implements** [[STORY-186|STORY-186-native-app-project-selection-and-recents]] ~~Native app project selection and recents~~ ⚫

## Objective

On launch the app shows the native macOS folder picker, validates the chosen folder is a `.lazyspec/` project (re-prompting in plain language on failure), and loads it into `AppState` so the webview's `GET /` renders that project instead of a hardcoded path.

## Satisfies

[[STORY-186|STORY-186-native-app-project-selection-and-recents]]: "First launch, no remembered project — picker shown", "Pick a valid project", "Pick an invalid folder — plain-language rejection and re-prompt". Remaining ACs deferred — see Out of scope.

## Context

- Story + ACs: [[STORY-186|STORY-186-native-app-project-selection-and-recents]] (`implements` [[RFC-054|RFC-054-native-macos-desktop-app-bundling-the-read-only-web-view]]).
- Selection/validation design: [[RFC-054|RFC-054-native-macos-desktop-app-bundling-the-read-only-web-view]] §Design "Project selection and app config".
- Bridge this builds on (hardcoded path to remove): [[ITERATION-252|ITERATION-252-app-bridge-walking-skeleton-render-get-in-a-tauri-window-via-the-web-router]] — `app::run()` loads a fixed path via `Store::load` and drives `web::server::router` through the custom scheme.
- `AppState` construction to mirror per project: `src/main.rs:578-597` (`serve` call site — `store`, `config`, `coords`, `issue_map`, `repo_name`, `branch`); struct at `src/web/server.rs:23`.
- `Store::load(&root, &config)` is the load path consumed verbatim; project root name feeds `repo_name`.
- Picker: Tauri dialog API. Validation predicate: chosen folder contains a `.lazyspec/` directory.

## Principles / conventions

- Convention doc (layering): `app -> web -> engine`, never `app -> tui`/`cli` (principle 3). Picker + validation live in `app`; `Store::load`/`AppState` consumed from `web`/`engine` as-is.
- Rust ecosystem norms + feature gating under `#[cfg(feature = "app")]` (principle 5); no indirection before a second consumer (principle 6).

## Tasks

1. Add `app::project` under `#[cfg(feature = "app")]`: a `validate_project_root(path) -> Result` checking the folder contains a `.lazyspec/` root, and a picker driver that loops picker → validate until a valid folder is chosen or the user cancels.
2. On invalid selection, surface a plain-language message (native dialog; no stack trace, no path-jargon-only text) and re-open the picker; never proceed to a view. On cancel, exit cleanly.
3. Build `AppState` from the chosen root exactly as `src/main.rs:578-597` does — `Store::load` into `Arc<Store>`, re-derive `config`, `coords`, `issue_map`, `repo_name`, `branch`. Extract this into a reusable `app`-side helper (it is re-called on switch in [[ITERATION-254|ITERATION-254-native-app-recents-file-menu-and-project-switching]]).
4. In `app::run()`, replace the [[ITERATION-252|ITERATION-252-app-bridge-walking-skeleton-render-get-in-a-tauri-window-via-the-web-router]] hardcoded path: run the picker loop first, then hand the resulting `AppState` to the existing scheme/router bridge; open the window only after a valid project loads.

## Out of scope

- Recents persistence in the platform config dir; remembering/reopening the most recent project; stale-entry fallback → [[ITERATION-254|ITERATION-254-native-app-recents-file-menu-and-project-switching]] ([[STORY-186|STORY-186-native-app-project-selection-and-recents]] ACs "Remembered project reopens", "Remembered project is now missing/moved", "Recents persist across restarts").
- File menu (Open Project… / recents submenu) and in-session project switching → [[ITERATION-254|ITERATION-254-native-app-recents-file-menu-and-project-switching]] (ACs "Open a different project from the File menu", "Switch via recents submenu").
- Watcher re-point seam → [[ITERATION-254|ITERATION-254-native-app-recents-file-menu-and-project-switching]] / [[STORY-187|STORY-187-app-live-reload-via-a-web-reachable-file-watcher]] (AC "Switch re-points the watcher").
- Any change to `web::server::router`, routes, or templates — consumed as-is. No write path.

## Verification

- Launch with `--features app`, no folder argument → native picker appears before any window.
- Choose a folder with `.lazyspec/` → window renders that project's list; header repo chip shows its `repo_name`/`branch`.
- Choose a folder without `.lazyspec/` → plain-language rejection dialog, picker re-opens, no view shown.

---

## Relations

**Implements**

- ⚫ [[STORY-186|STORY-186-native-app-project-selection-and-recents]] ~~Native app project selection and recents~~

**Superseded by**

- 🟢 [[ADR-037|ADR-037-remove-web-view-tauri-app-and-agent-subsystem]] Remove web view, Tauri app, and agent subsystem

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_037["ADR-037 Remove web view, Tauri app, and agent subsystem"]
  ITERATION_253["ITERATION-253 Native app project picker and launch-load"]
  STORY_186["STORY-186 Native app project selection and recents"]
  ITERATION_253 -->|implements| STORY_186
  ADR_037 -->|supersedes| ITERATION_253
  style ITERATION_253 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-253-native-app-project-picker-and-launch-load.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/iterations/ITERATION-253-native-app-project-picker-and-launch-load.md) · mirror, do not edit here</sub>
