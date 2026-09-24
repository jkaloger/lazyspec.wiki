# STORY-242 — TUI comment thread pane

⚫ `rejected` · [[story|Stories]] · 2026-07-21 · jack · edited 2026-07-22

> **Implements** [[RFC-060|RFC-060-comment-layer-documents-as-a-blackboard-for-agent-orchestration]] ~~Comment layer: attributed append-only annotations on documents~~ ⚫

## Story

As a TUI user, I want a thread/chat-like pane per document, so that I can read and post comments in context without leaving the terminal.

The TUI surface of the comment layer. Attribute-driven: it renders whatever attributes each comment carries, authored or adapter-sourced, with no hard-coded slot for `kind` or `confidence`.

## Scope

- A comment pane bound to the selected document: nested reply bubbles, author + timestamp headers, attribute chips per node.
- Collapse-resolved threads; jump-to-anchor (navigate to the `anchor` section slug).
- Inline reply: post a comment / reply from the pane.
- Renders from the same engine fold the CLI uses (TUI depends on engine, not CLI — convention principle 3).

Out of scope: web view (sibling story); any engine/CLI change (those shipped in earlier stories).

## Acceptance Criteria

- **Given** a document with a threaded discussion, **when** I open its comment pane, **then** replies render nested under their parents with author + relative time and attribute chips.
- **Given** a comment with an adapter-sourced `reactions` attribute, **then** its chip renders alongside authored chips — no hard-coded column; unknown attributes still display.
- **Given** a resolved thread, **when** collapse-resolved is active, **then** it collapses; expanding shows the full history.
- **Given** a comment with an `anchor`, **when** I jump-to-anchor, **then** the document view scrolls to that section slug.
- **Given** the pane, **when** I post a reply inline, **then** it appends via the engine and appears in the pane.

## Notes

Ships together with the web-view story (per CLAUDE.md: TUI, web, CLI move together). Both render the same folded tree; this story is the TUI half.

---

## Relations

**Implements**

- ⚫ [[RFC-060|RFC-060-comment-layer-documents-as-a-blackboard-for-agent-orchestration]] ~~Comment layer: attributed append-only annotations on documents~~

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_060["RFC-060 Comment layer: attributed append-only annotations on documents"]
  STORY_242["STORY-242 TUI comment thread pane"]
  STORY_242 -->|implements| RFC_060
  style STORY_242 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-242-tui-comment-thread-pane.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/stories/STORY-242-tui-comment-thread-pane.md) · mirror, do not edit here</sub>
