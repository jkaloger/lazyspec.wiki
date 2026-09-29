# STORY-032 — Mode-Aware Help Overlay

🟡 `draft` · [[story|Stories]] · 2026-03-06 · jkaloger · edited 2026-03-27
[[#tui|Tag-tui]] [[#ux|Tag-ux]]

> **Implements** [[RFC-011|RFC-011-tui-ux-refinements]] TUI UX Refinements 🟢

## Context

The TUI has a help overlay triggered by `?`, but nothing on screen tells users it exists. New users have no way to discover keybindings without prior knowledge. The overlay is also static -- it shows the same keybindings regardless of which mode is active, including keys that don't apply in the current context.

## Acceptance Criteria

### AC1: Persistent help hint

- **Given** the TUI is running in any mode
  **When** the screen renders
  **Then** a dim `? help` label appears in the bottom-left corner

### AC2: Help hint does not interfere with content

- **Given** the TUI is running with a small terminal size
  **When** the screen renders
  **Then** the help hint does not overlap or push other content out of view

### AC3: Mode-specific keybindings in overlay

- **Given** the user is in Types mode and presses `?`
  **When** the help overlay renders
  **Then** it shows keybindings relevant to Types mode (navigation, actions, mode switching)

### AC4: Graph mode includes visual legend

- **Given** the user is in Graph mode and presses `?`
  **When** the help overlay renders
  **Then** it includes the icon legend (RFC, ADR, Story, Iteration symbols) and edge type legend in addition to Graph-specific keybindings

### AC5: Help overlay reflects current mode name

- **Given** the user is in any mode and presses `?`
  **When** the help overlay renders
  **Then** the overlay title or header includes the current mode name

### AC6: Dismiss behaviour unchanged

- **Given** the help overlay is open
  **When** the user presses `?` or `Esc`
  **Then** the overlay closes

## Scope

### In Scope

- Persistent `? help` label in bottom-left corner (DarkGray styling)
- Refactoring `draw_help_overlay` to accept `&App` for mode awareness
- Mode-specific keybinding sections for each ViewMode
- Graph icon and edge legend within the Graph mode help
- Mode name in overlay header

### Out of Scope

- Interactive help (clickable keybindings, tutorials)
- Context-sensitive help beyond mode level (e.g. different help during search)
- Customisable keybindings

---

## Relations

**Implements**

- 🟢 [[RFC-011|RFC-011-tui-ux-refinements]] TUI UX Refinements

**Related to**

- 🟣 [[RFC-073|RFC-073-tui-rethink-one-list-many-scopes-a-command-palette]] TUI rethink: one list, many scopes, a command palette

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_011["RFC-011 TUI UX Refinements"]
  RFC_073["RFC-073 TUI rethink: one list, many scopes, a command palette"]
  STORY_032["STORY-032 Mode-Aware Help Overlay"]
  STORY_032 -->|implements| RFC_011
  RFC_073 -->|related-to| STORY_032
  style STORY_032 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-032-mode-aware-help-overlay.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/stories/STORY-032-mode-aware-help-overlay.md) · mirror, do not edit here</sub>
