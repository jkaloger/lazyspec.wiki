# STORY-173 — Convention hook via hooks.json

🟢 `complete` · [[story|Stories]] · 2026-06-29 · jkaloger · edited 2026-06-29

> **Implements** [[RFC-051|RFC-051-package-skills-and-convention-hook-as-a-claude-code-plugin]] Package skills and convention hook as a Claude Code plugin 🟢
>
> **Blocks** [[STORY-174|STORY-174-plugin-install-documentation]] Plugin install documentation 🟢
>
> **Blocks** [[STORY-175|STORY-175-end-to-end-plugin-validation]] End-to-end plugin validation 🟢

## Story

As a lazyspec user, I want the project convention injected into my agent context automatically on every prompt, so that I no longer hand-edit `.claude/settings.json` to wire a `UserPromptSubmit` hook.

This story adds the convention hook to the plugin. Depends on S1 (the manifest that makes `hooks/hooks.json` auto-discoverable).

## Scope

- `hooks/hooks.json` at repo root. Top-level shape: `{ "hooks": { "UserPromptSubmit": [ { "hooks": [ { "type": "command", "command": "..." } ] } ] } }`. Matcher omitted (matches all).
- Command: `lazyspec convention --preamble 2>/dev/null || true`. On success, preamble flows to stdout and is injected into model context. With no `.lazyspec.toml`, `convention --preamble` exits 1 with a "no config" message; `2>/dev/null` suppresses stderr, `|| true` forces exit 0, stdout empty — a clean noop.
- Command runs under `/bin/sh -c` (Claude Code shell-form hooks), where `|| true` is portable. No `${CLAUDE_PLUGIN_ROOT}` — invokes the on-PATH binary, not a bundled script.

## Out of scope

- Hardening the CLI to exit 0 + empty output when no config (deferred alternative to the shell guard).
- Lease-coordination hooks in `hooks/claude-code-settings.json` (different filename, not auto-loaded, coexists).

## Acceptance criteria

- In a project WITH `.lazyspec.toml`: submitting a prompt injects the `convention --preamble` output into context.
- In a project WITHOUT `.lazyspec.toml`: prompt submit produces no error, no blocked prompt, no injected text — silent noop.
- `hooks/claude-code-settings.json` is unaffected; both files coexist.

## Notes

Per-prompt token cost in any `.lazyspec.toml` project is accepted — that is the point of the hook (current repo behavior).

---

## Relations

**Blocked by**

- 🟢 [[STORY-172|STORY-172-plugin-shell-manifest-and-same-repo-marketplace]] Plugin shell: manifest and same-repo marketplace

**Blocks**

- 🟢 [[STORY-174|STORY-174-plugin-install-documentation]] Plugin install documentation
- 🟢 [[STORY-175|STORY-175-end-to-end-plugin-validation]] End-to-end plugin validation

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-233|ITERATION-233-convention-hook-add-hooks-json-userpromptsubmit]] Convention hook: add hooks.json UserPromptSubmit

**Implements**

- 🟢 [[RFC-051|RFC-051-package-skills-and-convention-hook-as-a-claude-code-plugin]] Package skills and convention hook as a Claude Code plugin

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_233["ITERATION-233 Convention hook: add hooks.json UserPromptSubmit"]
  RFC_051["RFC-051 Package skills and convention hook as a Claude Code plugin"]
  STORY_172["STORY-172 Plugin shell: manifest and same-repo marketplace"]
  STORY_173["STORY-173 Convention hook via hooks.json"]
  STORY_174["STORY-174 Plugin install documentation"]
  STORY_175["STORY-175 End-to-end plugin validation"]
  STORY_173 -->|implements| RFC_051
  STORY_173 -->|blocks| STORY_174
  STORY_173 -->|blocks| STORY_175
  ITERATION_233 -->|implements| STORY_173
  STORY_172 -->|blocks| STORY_173
  style STORY_173 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-173-convention-hook-via-hooks-json.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/stories/STORY-173-convention-hook-via-hooks-json.md) · mirror, do not edit here</sub>
