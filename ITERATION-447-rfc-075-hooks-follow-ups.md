# ITERATION-447 — RFC-075 hooks follow-ups

🟢 `complete` · [[iteration|Iterations]] · 2026-09-29 · Jack Kaloger · edited 2026-09-29

> **Implements** [[STORY-296|STORY-296-run-hooks-on-status-changes]] Run hooks on status changes 🟢
>
> **Related to** [[STORY-295|STORY-295-check-document-bodies-with-validate-hooks]] Check document bodies with validate hooks 🟢

## Context

[[RFC-075|RFC-075-user-defined-hooks-external-commands-on-lazyspec-events]] chunk review leftovers. Past fix budget. Each small, independent.

## Tasks

- T1: one `engine::user_state_dir()`. `hooks/trust.rs`, `cache.rs`, `credentials.rs` each do HOME fallback + `.lazyspec`. Only hooks honour `LAZYSPEC_STATE_DIR`. All three use it.
- T2: `validate_ignore` docs dropped from hook input (`hooks.rs`), untested, undocumented. Decide: drop filter, or test + README line.
- T3: `hooks.rs` `ReplyFinding` field copy of `HookFinding`. Derive `Deserialize` on `HookFinding`, delete copy.
- T4: `cli::hook::blocked_exit` returns `(String, i32)`, code always 1. Return `Option<String>`; one `exit_if_blocked` for both `main.rs` sites.
- T5: renames. `save_together` param `status` → `status_update`. `Cleared.warnings` / `TransitionOutcome.warnings` hold errors on blocked path → `findings`. `StaleFindingsRequest` carries hook work → `BackgroundFindingsRequest`.
- T6: README `[[hooks]]` key list lacks `context_types`. Add beside `from`/`to`.
- T7: README pre-transition: git-backed stores commit each update, status, rollback separately. All-or-nothing = content, not commit. Document.
- T8: `cli/hook.rs` duplicate `use` lines; `run_hook` `too_many_arguments` → args struct.
- T9: `cli_init_template_test.rs` one test asserts copy + JSON + exec bit + trust + hint. Split per behaviour.
- T10: `hooks.rs` protocol test sleeps 1s, spawns `sh`. Timeout covered in `subprocess.rs`; drop it, keep round-trip only.
- T11: `ships_hooks` (init) keys on `.lazyspec/hooks` prefix only. Hooks with `run` elsewhere get no trust hint. Key on `[[hooks]]` non-empty.
- T12: `ops::update::run` (config-less, public) skips gate + hooks. Test-only use → `pub(crate)` / `cfg(test)`, so no public bypass.
- T13: [[RFC-075|RFC-075-user-defined-hooks-external-commands-on-lazyspec-events]] "Web view" bullet stale ([[STORY-290|STORY-290-remove-web-app-agent-source-and-cargo-features]] removed web view). Drop.

## Acceptance

- AC1: every task done or explicitly declined with reason.
- AC2: gate green.

---

## Relations

**Implements**

- 🟢 [[STORY-296|STORY-296-run-hooks-on-status-changes]] Run hooks on status changes

**Related to**

- 🟢 [[STORY-295|STORY-295-check-document-bodies-with-validate-hooks]] Check document bodies with validate hooks

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_447["ITERATION-447 RFC-075 hooks follow-ups"]
  STORY_295["STORY-295 Check document bodies with validate hooks"]
  STORY_296["STORY-296 Run hooks on status changes"]
  ITERATION_447 -->|implements| STORY_296
  ITERATION_447 -->|related-to| STORY_295
  style ITERATION_447 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-447-rfc-075-hooks-follow-ups.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/iterations/ITERATION-447-rfc-075-hooks-follow-ups.md) · mirror, do not edit here</sub>
