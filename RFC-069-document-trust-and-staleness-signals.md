# RFC-069 — Document trust and staleness signals

🟢 `accepted` · [[rfc|RFCs]] · 2026-09-04 · Jack Kaloger · edited 2026-09-08

> **Blocks** [[RFC-070|RFC-070-packed-task-context]] Packed task context 🟢
>
> **Supersedes** [[RFC-064|RFC-064-context-engine-packed-assembly-citation-comments-and-trust-signals]] ~~Context engine: packed assembly, citation comments, and trust signals~~ ⚫

## Summary

Compute a coarse staleness band per document on demand: `fresh | aging | stale`, from a review anchor (`reviewed` sha or document date), age, and changes under the document's `governs` globs. Types name whether drift or age drives the band. Surface the facts in `show --json`, a `stale` validation finding, and a detail badge in the TUI. Supersedes the trust portion of [[RFC-064|RFC-064-context-engine-packed-assembly-citation-comments-and-trust-signals]] without its citation-edge dependency. Facts and a band, never a score.

## Motivation

1. Every document looks equally authoritative. A spec reviewed today and a spec describing code rewritten twice since render identically. Agents cannot tell which one is lying.
2. Age alone is wrong in both directions. An accepted RFC from a year ago is still a sound decision. A convention untouched for a week is misleading the moment its governed code changes.
3. [[RFC-064|RFC-064-context-engine-packed-assembly-citation-comments-and-trust-signals]] §3 needed per-citation validity, which needed [[RFC-060|RFC-060-comment-layer-documents-as-a-blackboard-for-agent-orchestration]]'s citation edges, which died. Pins from [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] supply a substrate with zero new authored data: drift is a `git diff --stat` over `governs`.
4. This is the one thing lazyspec knows that an agent cannot get from grep.

## Goals

- `engine::staleness::compute` returns band, driver, anchor, age and drift for any document, on demand, with no store-load cost.
- Types declare `staleness = "drift" | "age"`, default `age`. Drift types go stale on any change under `governs` since `reviewed`. Age types band by thresholds and report drift as a fact.
- `show --json` carries a `staleness` object; human `show` prints one line.
- `validate` emits a configurable `stale` finding.
- `update --status` stamps `reviewed` with `HEAD` on every local transition.
- The TUI shows the band on the selected document's detail surface, computed off the render path on selection. **Amended:** the web half of this goal is cancelled and not being built; see §Stories.

## Non-goals

- Per-citation validity, citation comments, blob hashes, or any [[RFC-064|RFC-064-context-engine-packed-assembly-citation-comments-and-trust-signals]] §2 recovery.
- Git analysis beyond diff stat, rename detection and commit time.
- Credibility scores, list columns, list filters, badges on list rows.
- Pack demotion ([[RFC-070|RFC-070-packed-task-context]] consumes the band).
- Caching. Two slow commands first. **Amended:** [[STORY-276|STORY-276-bound-the-cost-of-staleness-on-the-validation-path]] records the measured need, so caching is now in scope for this RFC's lineage rather than out of it; see Decision 2.
- MCP or export.
- Stamping on transitions that arrive from a status-authority board.

## Design

### Computation

```rust
@draft pub fn compute(governs_root: &Path, config: &Config, doc: &DocMeta, git: &dyn GitRefOps) -> Staleness;
```

The `governs_root` is the only thing the computation reads off the `Store`, and a bare path crosses the thread boundary to the TUI's staleness worker where a `Store` cannot.

Anchor: `reviewed` sha when present, else the document's `date`. Age: days since the anchor commit's time via the existing `GitRefOps::read_commit_timestamp`, or since `date`. Drift: `git diff --numstat --relative --no-renames <reviewed>..HEAD` when both `reviewed` and `governs` are set; otherwise empty.

**The globs are never handed to git.** No pathspec is passed at all: git names every changed file in the range, and the same `globset` matchers `Store::governing` compiles decide which of them are governed. A git pathspec is matched in git's own wildmatch dialect, which agrees with `globset` on `*` and `**` but disagrees on brace alternates (`src/{cli,tui}/**` matches nothing in git) and on git's leading-directory rule (a bare `src` is the whole subtree in git, one file named `src` in `globset`). Handing the globs to git would make `diff_stat` count a set `governing` does not consider governed. The invariant is load-bearing and `tests/integration/git_ref_test.rs` `diff_stat_counts_exactly_the_files_a_governs_glob_matches` exists to protect it.

Band by driver:

| Driver | fresh | aging | stale |
|---|---|---|---|
| `drift` | no drift | never | any drift |
| `age` | age < aging | aging <= age < stale | age >= stale |

A `drift` type with no `governs`, or no `reviewed`, has nothing to diff. It falls back to `age` and reports `driver: "age"`. Nothing on `DocMeta`, nothing at store load.

Callers of `compute`, and so the only things that pay the git cost: `show`, `why`, the `StaleRule` validation rule — which puts it on the `validate_full` path shared by `validate`, `status --json` and the TUI's validation refresh — and the TUI's background badge worker. Pack does not call it; [[RFC-070|RFC-070-packed-task-context]] is not built.

### Configuration

```toml
[staleness]
aging   = "90d"
stale   = "180d"
finding = "warning"   # off | warning | error; default warning

[[types]]
name = "spec"
staleness = "drift"   # default age
```

Off is a written value, not an omission: absence already means `warning`, so opting out needs a spelling of its own.

Spec, convention, dictum: `drift`. RFC, ADR: `age`.

### Stamping

`update --status` sets `reviewed: <HEAD sha>` on every transition it performs. The engine hook is `engine::ops::update::run_with_config`, which every local transition (CLI `update --status`, TUI status change, web status form, the /advance skill) already routes through. A local transition is a human looking at the document against current code; that is the review event. `pin <id>` ([[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]]) stamps without a transition.

Transitions that arrive from outside are not review events. A type with `status_authority` set takes its status from a project board; `fetch` syncs that status into the store without anyone opening the document. Those writes do not stamp. `update --status` on such a type moves the board card and also stamps, since a human ran it.

### Outputs

```json
"staleness": {
  "band": "stale",
  "driver": "drift",
  "anchor": "0123456",
  "age_days": 140,
  "drift": {"files": 12, "insertions": 310, "deletions": 85}
}
```

Human `show`: one line, `staleness: stale (drift, 12 files since 0123456, 140d)`.

`validate` emits `stale` for any document whose band is `stale`, at `[staleness].finding` severity. It is a `ValidationIssue::Stale { path, staleness }` variant and serialises through the object finding shape [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] lands (`rule`, `message`, fields). CLI, TUI validation panel and web validation view carry it with no further change.

TUI: band badge on the selected document's detail surface. The web view was to carry the same badge; that half is cancelled. Computed on selection in a background worker, the same pattern as the search worker from [[BUG-011|BUG-011-tui-search-blocks-ui-thread-per-keystroke]], so a cursor move never blocks the render loop on a git subprocess. The badge shows a placeholder until the result lands and is dropped if the selection moves on. Never computed for list rows. `why` ([[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]]) gains a `drifted: bool` per record here.

## Interfaces

```rust
@draft pub struct Staleness {
    pub band: Band,        // fresh | aging | stale
    pub driver: Driver,    // drift | age
    pub anchor: Anchor,    // Sha(String) | Date(NaiveDate)
    pub age_days: u64,
    pub drift: Drift,      // files, insertions, deletions
}

@draft pub struct Days(pub u64);     // parsed from and rendered back to "90d"

@draft pub struct StalenessConfig {
    pub aging: Days,
    pub stale: Days,
    pub finding: StalenessFinding,   // off | warning | error, default warning
}

// `finding.severity() -> Option<Severity>` is what the rule reads; `None` gates
// the computation out rather than filtering findings already computed.

@draft pub enum ValidationIssue {
    // existing variants, plus RFC-068 additions
    Stale { path: PathBuf, staleness: Staleness },
}

@draft trait GitRefOps {
    // existing methods (read_commit_timestamp supplies anchor time), plus RFC-068 additions
    fn diff_stat(&self, root: &Path, from: &str, to: &str, paths: &[String]) -> Result<Drift>;
}
```

```text
lazyspec show SPEC-001 --json | jq .staleness
lazyspec validate --json | jq '.warnings[] | select(.rule=="stale") | .path'
lazyspec update SPEC-001 --status accepted --json   # stamps reviewed
```

## Decisions (ADRs to emit)

1. **Anchor is one commit sha in frontmatter.** Rejected: date only (day granularity, means created not reviewed, does not move on re-confirmation), per-file blob hashes (frontmatter explodes for module globs, rewrites on every change), tree hash of matched set (boolean only, no diff or rename, lazyspec-defined hash).
2. **Compute on demand, not at store load.** Rejected: compute at `Store::load` (a git subprocess per document on every command), on-demand plus a cache keyed on `(reviewed, HEAD)` (principle 6, no measured need). **Amended:** the cache half of that rejection no longer holds. `StaleRule` put `compute` on the `validate_full` path, which `status --json` and the TUI's validation refresh also run, so once [[STORY-274|STORY-274-stamp-reviewed-when-i-move-a-document-s-status]] starts stamping `reviewed` the cost is roughly two git subprocesses per pinned document per invocation. [[STORY-276|STORY-276-bound-the-cost-of-staleness-on-the-validation-path]] carries the measured need and the `(reviewed, HEAD)` key.
3. **Driver is a type-level key naming behaviour.** `staleness = "drift" | "age"`. Rejected: per-doc frontmatter flag (author burden), derive from terminal lifecycle status (conflates done with evergreen), no distinction (wrong for RFCs or wrong for specs), the word "evergreen" (names the document, not the behaviour).
4. **Stamp in `engine::ops::update::run_with_config`, on every local transition.** One hook covers CLI, TUI, web and skills; `sync_all`, which is how a board status arrives, never routes through it and holds no `GitRefOps` to read a `HEAD` with. Rejected: stamp only into "accepted-class" statuses (lifecycles are per-type and configurable; nothing marks a status as accepted-class, so the engine would need a new list knob), stamp never (evergreen re-review becomes a separate chore), stamp in the /advance skill (skills are one caller of many; a TUI status change would not stamp), stamp on board-synced status (nobody looked at the document).
5. **Band, never score.** Three values a human can argue with. Rejected: weighted credibility number (false precision, invites gaming).
6. **Badge on detail only, computed off the render path.** Rejected: band on list rows cached at startup (git subprocess per row, layering regression into the TUI render path), synchronous compute on selection (blocks the event loop on every cursor move; [[BUG-011|BUG-011-tui-search-blocks-ui-thread-per-keystroke]] already moved search off it for the same reason), findings only with no badge (the one place a human inspects a document would not show it).

## Stories

1. **[[STORY-272|STORY-272-see-how-stale-a-document-is]], see how stale a document is.** `[staleness]` and per-type driver config, `compute`, `GitRefOps::diff_stat`, `show` JSON and human line, `drifted` on `why`.
2. **[[STORY-273|STORY-273-report-stale-documents-as-validation-findings]], report stale documents as validation findings.** The `stale` finding and the `finding` severity knob.
3. **[[STORY-274|STORY-274-stamp-reviewed-when-i-move-a-document-s-status]], stamp `reviewed` when I move a document's status.** Stamping in `run_with_config`.
4. **[[STORY-275|STORY-275-show-the-staleness-band-where-documents-are-inspected]], show the band where documents are inspected.** The TUI detail badge, computed in a background worker on selection. Its AC2, the web badge, is **cancelled**: the web half is not being built and that criterion is deliberately unmet.
5. **[[STORY-276|STORY-276-bound-the-cost-of-staleness-on-the-validation-path]], bound the cost of staleness on the validation path.** The cache Decision 2 deferred, now that the need is measured.

## Risks and tradeoffs

- **Drift is binary for `drift` types.** One-line typo fix under `governs` makes a spec stale. Accepted: that is the correct signal; `pin` clears it in one command and the diff stat shows how much actually moved.
- **Stamping on every local transition widens what `reviewed` means.** A draft-to-review transition claims review against code. Accepted: the alternative is an undefined status class or a new config list; any local transition is a human act on the document.
- **Board-driven types stamp less often.** A type whose status lives on a project board only stamps through `pin` or a local `update --status`. Accepted: a synced status is not evidence anyone read the document; unowned findings and the `stale` finding push those documents toward `pin`.
- **Git cost per document.** Pack over a deep chain runs one diff per record. Accepted until measured; caching is a named non-goal with a known key.
- **Falls back to age for unpinned drift types.** A spec with no `governs` never reports drift. Accepted: [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]]'s unowned findings push pins onto exactly those documents.
- **[[RFC-064|RFC-064-context-engine-packed-assembly-citation-comments-and-trust-signals]] lineage.** This RFC and [[RFC-070|RFC-070-packed-task-context]] together supersede [[RFC-064|RFC-064-context-engine-packed-assembly-citation-comments-and-trust-signals]]. Accepting both moves [[RFC-064|RFC-064-context-engine-packed-assembly-citation-comments-and-trust-signals]] to `superseded` (`lazyspec update RFC-064 --status superseded`) in the same change that accepts them. Its citation-edge section has no successor.

---

## Relations

**Blocked by**

- 🟢 [[RFC-068|RFC-068-module-pins-and-code-ownership-lookup]] Module pins and code ownership lookup

**Blocks**

- 🟢 [[RFC-070|RFC-070-packed-task-context]] Packed task context

**Implemented by** — 6/9 complete

- 🟢 [[STORY-272|STORY-272-see-how-stale-a-document-is]] See how stale a document is
- 🟢 [[STORY-273|STORY-273-report-stale-documents-as-validation-findings]] Report stale documents as validation findings
- 🟢 [[STORY-274|STORY-274-stamp-reviewed-when-i-move-a-document-s-status]] Stamp reviewed when I move a document's status
- 🟢 [[STORY-275|STORY-275-show-the-staleness-band-where-documents-are-inspected]] Show the staleness band where documents are inspected
- 🟢 [[STORY-276|STORY-276-bound-the-cost-of-staleness-on-the-validation-path]] Bound the cost of staleness on the validation path
- 🟢 [[STORY-277|STORY-277-tidy-the-residue-of-the-staleness-batch]] Tidy the residue of the staleness batch
- 🟡 [[STORY-278|STORY-278-decide-the-fate-of-the-staleness-age-short-circuit]] Decide the fate of the staleness age short-circuit
- 🟡 [[STORY-279|STORY-279-make-the-test-support-seams-cheap-to-use]] Make the test-support seams cheap to use
- 🟡 [[STORY-304|STORY-304-document-that-reviewed-is-not-approval]] Document that reviewed is not approval

**Related to**

- ⚪ [[BUG-021|BUG-021-pin-stamps-reviewed-even-when-every-ref-failed-to-pin]] pin stamps reviewed even when every ref failed to pin
- ⚪ [[BUG-024|BUG-024-state-which-repository-a-reviewed-sha-belongs-to]] State which repository a reviewed sha belongs to

**Supersedes**

- ⚫ [[RFC-064|RFC-064-context-engine-packed-assembly-citation-comments-and-trust-signals]] ~~Context engine: packed assembly, citation comments, and trust signals~~

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_021["BUG-021 pin stamps reviewed even when every ref failed to pin"]
  BUG_024["BUG-024 State which repository a reviewed sha belongs to"]
  RFC_064["RFC-064 Context engine: packed assembly, citation comments, and trust signals"]
  RFC_068["RFC-068 Module pins and code ownership lookup"]
  RFC_069["RFC-069 Document trust and staleness signals"]
  RFC_070["RFC-070 Packed task context"]
  STORY_272["STORY-272 See how stale a document is"]
  STORY_273["STORY-273 Report stale documents as validation findings"]
  STORY_274["STORY-274 Stamp reviewed when I move a document's status"]
  STORY_275["STORY-275 Show the staleness band where documents are inspected"]
  STORY_276["STORY-276 Bound the cost of staleness on the validation path"]
  STORY_277["STORY-277 Tidy the residue of the staleness batch"]
  STORY_278["STORY-278 Decide the fate of the staleness age short-circuit"]
  STORY_279["STORY-279 Make the test-support seams cheap to use"]
  STORY_304["STORY-304 Document that reviewed is not approval"]
  RFC_069 -->|blocks| RFC_070
  RFC_069 -->|supersedes| RFC_064
  BUG_021 -->|related-to| RFC_069
  BUG_024 -->|related-to| RFC_069
  RFC_068 -->|blocks| RFC_069
  STORY_272 -->|implements| RFC_069
  STORY_273 -->|implements| RFC_069
  STORY_274 -->|implements| RFC_069
  STORY_275 -->|implements| RFC_069
  STORY_276 -->|implements| RFC_069
  STORY_277 -->|implements| RFC_069
  STORY_278 -->|implements| RFC_069
  STORY_279 -->|implements| RFC_069
  STORY_304 -->|implements| RFC_069
  style RFC_069 stroke-width:3px
```

</details>

<sub>Source: [docs/rfcs/RFC-069-document-trust-and-staleness-signals.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/rfcs/RFC-069-document-trust-and-staleness-signals.md) · mirror, do not edit here</sub>
