# STORY-011 — Simplified Border Highlighting

🟢 `accepted` · [[story|Stories]] · 2026-03-05 · jkaloger · edited 2026-03-27

> **Implements** [[RFC-005|RFC-005-tui-flat-navigation-model]] TUI Flat Navigation Model 🟢

## Context

With the panel focus model removed, border styling shifts from tracking which panel is active to tracking which surface the user is interacting with. The Types panel is never navigable, so it always gets a passive border. The doc list and relations panel trade focus via the Tab key, and their borders reflect this.

## Acceptance Criteria

### AC1: Types panel has a static border

- **Given** the dashboard is displayed
  **When** the Types panel renders
  **Then** it always uses a plain border with dark gray colour, regardless of any selection state

### AC2: Document list has an active border by default

- **Given** the Preview tab is active
  **When** the document list renders
  **Then** it uses a double border with cyan colour

### AC3: Document list border dims when Relations tab is active

- **Given** the Relations tab is active
  **When** the document list renders
  **Then** it uses a plain border with dark gray colour

### AC4: Relations panel gets an active border when focused

- **Given** the Relations tab is active
  **When** the relations panel renders
  **Then** it uses a cyan border

### AC5: Help overlay reflects new keybindings

- **Given** the help overlay is open
  **When** the user reads the keybinding list
  **Then** `h/l` is described as "Switch type" (not "Switch panels")

## Scope

### In Scope

- Types panel: always plain border, dark gray
- Doc list: cyan/double when Preview tab active, plain/gray when Relations tab active
- Relations panel: cyan border when active, gray when inactive
- Updating help overlay text

### Out of Scope

- Layout changes (panel sizes, positions)
- Navigation model changes ([[STORY-009|STORY-009-flat-navigation-model]])
- Relation navigation styling ([[STORY-010|STORY-010-read-only-relations-tab]])

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-005|ITERATION-005-flat-navigation-and-read-only-relations]] Flat Navigation and Read-Only Relations

**Implements**

- 🟢 [[RFC-005|RFC-005-tui-flat-navigation-model]] TUI Flat Navigation Model

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_005["ITERATION-005 Flat Navigation and Read-Only Relations"]
  RFC_005["RFC-005 TUI Flat Navigation Model"]
  STORY_011["STORY-011 Simplified Border Highlighting"]
  STORY_011 -->|implements| RFC_005
  ITERATION_005 -->|implements| STORY_011
  style STORY_011 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-011-simplified-border-highlighting.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/stories/STORY-011-simplified-border-highlighting.md) · mirror, do not edit here</sub>
