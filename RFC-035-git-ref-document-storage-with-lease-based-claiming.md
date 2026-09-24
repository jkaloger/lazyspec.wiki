# RFC-035 — Git Ref Task Coordination

🟢 `accepted` · [[rfc|RFCs]] · 2026-03-26 · jkaloger · edited 2026-05-12
[[#distributed|Tag-distributed]] [[#git|Tag-git]] [[#agents|Tag-agents]] [[#coordination|Tag-coordination]]

> **Related to** [[RFC-030|RFC-030-git-based-document-number-reservation]] Git-Based Document Number Reservation 🟢

## Problem

lazyspec has two categories of documents that need different treatment:

_Specs_ (RFCs, stories, ADRs) are design artifacts. Humans write and review them. They belong in the working tree, in git history, in PRs. They're the permanent record.

_Iterations_ are tasks. An agent picks up an iteration, does the work, marks it done. The code is the deliverable -- the iteration document is coordination overhead. But right now iterations live in the filesystem alongside specs, cluttering the working tree, git history, and PRs with documents that are only useful during active work.

Meanwhile, there's no coordination mechanism at all. Two agents assigned to update the same RFC will both edit it, producing a merge conflict that's only visible at merge time. An orchestrator spawning 10 agents has no way to assign work, track progress, or detect crashed agents.

The existing reservation system ([[RFC-030|RFC-030-git-based-document-number-reservation]]) prevents numbering collisions. This RFC addresses what happens after documents exist: who owns them, where tasks live, and how agents coordinate.

## Intent

The `store` field on each document type already supports `filesystem` (default) and `github-issues` ([[RFC-037|RFC-037-github-issues-document-store]]). This RFC adds two capabilities:

- `git-ref`: documents live in git custom refs (`refs/lazyspec/{type}/{id}`). Invisible to the working tree, `git log`, and PRs. Visible to `lazyspec` CLI and TUI. No external service dependency.
- **Lease-based coordination**: leases backed by git refs (`refs/lazyspec/leases/{type}/{id}`) that gate writes through `lazyspec` CLI and TUI, regardless of storage backend. Agent identity, heartbeat, crash recovery via lease expiry.

The typical configuration puts specs (RFCs, stories, ADRs) in `filesystem` and tasks (iterations) in `git-ref`, but any document type can use any backend.

Both backends share the same coordination primitives: leases backed by git refs, agent identity, crash recovery via lease expiry.

Claude Code hooks handle orchestration: boot coordination, heartbeat leases, claim/release on session boundaries.

## Design

### Storage Backends

The `store` field on each type selects the persistence backend:

```toml
[[types]]
name = "rfc"
prefix = "RFC"
dir = "docs/rfcs"
store = "filesystem"      # default

[[types]]
name = "iteration"
prefix = "ITERATION"
dir = "docs/iterations"
store = "git-ref"
```

**src/engine/config.rs** @ `f7cf354` (TypeDef)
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

@draft StoreBackend {
    Filesystem,     // default: working tree files (existing)
    GithubIssues,   // GitHub Issues API (existing, [[RFC-037|RFC-037-github-issues-document-store]])
    GitRef,         // git custom refs (this RFC)
}

The backend controls _where_ the document lives. Everything else -- frontmatter schema, relationships, validation rules, status tracking -- is the same regardless of backend. An iteration stored in `git-ref` has the same fields, the same `implements` link to a story, and the same validation as one stored in `filesystem`.

| | `filesystem` | `git-ref` |
|---|---|---|
| Storage | Working tree (`docs/rfcs/`, etc.) | `refs/lazyspec/{type}/{id}` |
| Cache | N/A | `.lazyspec/cache/{type}/` (same path as `github-issues`) |
| In working tree | Yes | No |
| In `git log` / PRs | Yes | No |
| In TUI | Yes | Yes |
| In `lazyspec show/list/context` | Yes | Yes |
| Has frontmatter & relationships | Yes | Yes |
| Write protection | Lease-gated | Lease-gated |
| Lifetime | Permanent in git history | Permanent in refs |

### Lease-Gated Writes

Leases live in `refs/lazyspec/leases/{type}/{id}`. Each lease ref points at a commit containing `lease.json`:

```json
{
  "agent": "agent-7",
  "acquired": "2026-03-26T10:00:00Z",
  "expires": "2026-03-26T11:00:00Z"
}
```

Lease refs use commits (not bare blobs) because hosted git platforms reject non-commit refs.

> [!NOTE]
> This is distinct from the optimistic locking in `GithubIssuesStore`, which uses GitHub's `updated_at` timestamps to detect concurrent edits. Leases coordinate between lazyspec clients; optimistic locks coordinate between lazyspec and direct GitHub edits. Both mechanisms can be active simultaneously for `github-issues` documents (see [[RFC-037|RFC-037-github-issues-document-store]] § Interaction with [[RFC-035|RFC-035-git-ref-document-storage-with-lease-based-claiming]] Coordination).

When coordination is configured, the lease is a hard gate. `lazyspec create`, `lazyspec update`, and `lazyspec delete` refuse to write without a held lease, regardless of storage backend:

```
$ lazyspec update RFC-042 --set-status accepted
Error: RFC-042 is not claimed. Run `lazyspec claim RFC-042` first.
```

> [!NOTE]
> For `filesystem` documents, direct file edits (`vim docs/rfcs/RFC-042.md`) bypass the gate because git can't enforce ref-based leases on working tree files. `lazyspec validate` detects unclaimed modifications and warns. The gate covers all writes through `lazyspec` CLI and TUI.

#### Lease Operations

All operations use `GitRefOps` for ref manipulation. Creating a lease commit means writing `lease.json` as a blob, building a single-entry tree, creating a commit (parented on the previous lease commit if extending), and updating the ref. All operations fetch from remote before acting to ensure they operate on the latest state.

| Operation | Mechanism |
|-----------|-----------|
| Acquire | Fetch from remote. `create_ref_commit` with `lease.json`, push to `refs/lazyspec/leases/{type}/{id}`. Uses CAS (all-zeros SHA) to fail if ref already exists on remote. |
| Release | Fetch from remote. `delete_remote_ref` on `refs/lazyspec/leases/{type}/{id}`. Verifies caller is the holder. |
| Admin release | Fetch from remote. Delete lease ref, bypassing expiry. Requires `--expected-holder` matching current holder. For orchestrators. |
| Heartbeat | Fetch from remote. New lease commit with updated expiry, parented on current. `update_ref` with CAS (old SHA), then push. |
| Force-acquire | Fetch from remote. Check `now > lease.expires + grace_period` using commit timestamps for expiry reference. If expired, atomic ref swap via `push --force-with-lease`. |
| Query | Fetch from remote. `lazyspec leases` lists all held leases via `list_refs` on `refs/lazyspec/leases/*`. |

#### Heartbeat and Lease Management

The CLI is stateless. Heartbeat is caller-driven:

- _Claude Code hooks_: a `post-tool-use` hook runs `lazyspec heartbeat` after each tool invocation, extending the lease while the agent is active. Session start hook claims, session end hook releases.
- _Orchestrators_: run `lazyspec heartbeat <doc> --agent-id <id>` on a timer.
- _TUI_: heartbeats held leases on its poll interval.
- _Humans_: don't use the iteration workflow. For spec edits, set a long lease (`60m`+).

Default lease duration is 60 minutes. Grace period for force-acquire is 2 minutes (absorbs NTP drift).

### Git-Ref Backend

Documents with `store = "git-ref"` are stored as commit chains under `refs/lazyspec/{type}/{id}`:

```
refs/lazyspec/iteration/042   → commit chain containing ITERATION-042.md
refs/lazyspec/iteration/043   → commit chain containing ITERATION-043.md
```

Each ref points at a commit whose tree contains the document markdown. Updates create new commits parented on the previous, giving per-document history. `GitRefOps::update_ref` uses the three-argument CAS form (`git update-ref <ref> <new> <old>`) to prevent concurrent overwrites.

Git-ref documents are invisible to:
- `git log` (commits are in custom refs, not branch history)
- `git diff` / PRs (not in the working tree)
- IDE file trees

Git-ref documents are visible to:
- `lazyspec list iteration` (reads from refs)
- `lazyspec show ITERATION-042` (reads from refs, resolves `@ref` directives)
- `lazyspec context ITERATION-042` (shows full chain across backends)
- The TUI (displays alongside filesystem documents)

### Local Shadow Cache

Git-ref documents live in refs, not in the working tree. Reading a ref requires multiple git CLI calls (`resolve_ref`, `read_ref_blob`) on every access. For CLI commands that scan all documents (`list`, `search`, `status`, `validate`), this adds up. The TUI re-reads on every poll cycle.

A local shadow cache materializes git-ref documents into `.lazyspec/cache/{type}/{id}.md`, giving the engine a fast filesystem read path identical to how it reads `filesystem`-backend documents. The cache is gitignored and read-only.

#### Cache structure

```
.lazyspec/
  cache/
    iteration/
      ITERATION-042.md
      ITERATION-043.md
  cache.lock
```

`cache.lock` is a JSON file mapping each cached document to the ref SHA it was materialized from:

```json
{
  "iteration/042": "a1b2c3d4...",
  "iteration/043": "e5f6g7h8..."
}
```

#### Sync: explicit fetch

`lazyspec fetch` updates local refs from the remote _and_ rematerializes the cache in one operation:

1. `GitRefOps::fetch_refs(root, remote, "refs/lazyspec/*")`
2. For each ref whose SHA differs from `cache.lock`: read the blob from the ref's commit tree, write it to `.lazyspec/cache/{type}/{id}.md`, update `cache.lock`
3. Remove cache files for refs that no longer exist on the remote

Between fetches, reads hit the cache directory. The cache may be stale relative to the remote, which is the same trade-off git makes with branches. `lazyspec setup` runs an initial fetch-and-materialize for new clones.

#### Read path

The unified document engine reads `git-ref` types from `.lazyspec/cache/{type}/`, the same cache path used by `github-issues` types. `Store::load_with_fs` already dispatches on `StoreBackend` to select the read directory:

```rust
// existing pattern in store.rs
let full_path = match type_def.store {
    StoreBackend::Filesystem => root.join(&type_def.dir),
    StoreBackend::GithubIssues => root.join(".lazyspec/cache").join(&type_def.name),
    StoreBackend::GitRef => root.join(".lazyspec/cache").join(&type_def.name),
};
```

From the engine's perspective, cached git-ref documents are just another directory of markdown files. If the cache directory is empty (no fetch yet), the engine falls back to reading refs directly via `GitRefOps`, so the system works without a cache, just slower.

#### Write path

The cache is read-only. All mutations go through `lazyspec create`, `lazyspec update`, or `lazyspec delete`:

1. The CLI creates a new blob, tree, and commit on the ref via `GitRefOps::create_ref_commit`
2. `GitRefOps::update_ref` with CAS (old SHA from `cache.lock`) prevents concurrent overwrites
3. The CLI rematerializes the affected cache file and updates `cache.lock`
4. `GitRefOps::push_ref` pushes the ref to the remote

Because the cache is never edited directly, there is no risk of orphaned edits being silently overwritten on the next fetch. Agents and humans interact with git-ref documents exclusively through the CLI or TUI.

#### Init and .gitignore

`lazyspec init` adds `.lazyspec/cache/` to `.gitignore` when any type uses `store = "git-ref"`. The cache directory is created on first fetch.

### Relationships Across Backends

Documents link to each other using the same relationship system, regardless of where each lives:

```yaml
---
title: "Auth refactor implementation"
type: iteration
status: in-progress
related:
- implements: docs/stories/STORY-075-auth-refactor.md
---
```

The `implements` target is a filesystem path (the story is a `filesystem` document). The engine resolves relationships across backends transparently. `lazyspec context` follows the chain:

```
$ lazyspec context ITERATION-042
RFC-030 (Git-Based Document Number Reservation)
  └── STORY-075 (Auth refactor)           ← filesystem
        └── ITERATION-042 (Implementation) ← git-ref, in-progress, held by agent-7
```

`lazyspec show ITERATION-042 -e` expands `@ref` directives in the body, pulling content from source code files as it does today.

### Unified Document Engine

The read side (`Store::load_with_fs`) already dispatches on `StoreBackend` to select the directory. Adding `GitRef` extends the match arm to read from `.lazyspec/cache/{type}/`, identical to `GithubIssues`. No new read-path abstraction is needed.

The write side uses `dispatch_for_type`, which currently takes `&mut FilesystemStore` and `Option<&mut GithubIssuesStore<G>>` as separate arguments. Adding a third `Option<&mut GitRefStore<R>>` parameter is workable but signals that the dispatch mechanism should evolve. The pragmatic path: add the third parameter for now, note it as tech debt. A future refactor could replace the positional arguments with a store registry, but that's not justified until there's a fourth backend.

> [unresolved: src/engine/store_dispatch.rs#dispatch_for_type]

`lazyspec list`, `lazyspec search`, `lazyspec show`, `lazyspec validate`, `lazyspec context`, and `lazyspec status` all operate across backends. The TUI's document tree merges all sources.

`lazyspec validate` runs the same rules across backends: "iterations need stories" checks that an iteration has an `implements` link to a story, regardless of where each lives.

### Agent Identity

Priority chain:

1. `$LAZYSPEC_AGENT_ID` (explicit, for orchestrators)
2. `$CLAUDE_SESSION_ID` (auto-detected in Claude Code)
3. `git config user.name` (fallback)

### Claude Code Hooks

Claude Code hooks automate the coordination lifecycle:

```json
// .claude/settings.json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "[ -n \"$ASSIGNED_TASK\" ] && lazyspec claim \"$ASSIGNED_TASK\" --agent-id \"$CLAUDE_SESSION_ID\" --json || true"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "[ -n \"$ASSIGNED_TASK\" ] && lazyspec heartbeat \"$ASSIGNED_TASK\" --agent-id \"$CLAUDE_SESSION_ID\" --min-interval 15m --json || true"
          }
        ]
      }
    ],
    "SessionEnd": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "[ -n \"$ASSIGNED_TASK\" ] && lazyspec release \"$ASSIGNED_TASK\" --agent-id \"$CLAUDE_SESSION_ID\" --json || true"
          }
        ]
      }
    ]
  }
}
```

The orchestrator sets `$ASSIGNED_TASK` when spawning the agent. The hooks handle claim, heartbeat, and release without the agent needing to know about coordination. The `[ -n "$ASSIGNED_TASK" ]` guard makes the snippet a no-op when the env var is unset (safe to install unconditionally); `|| true` swallows non-zero exits so a session never fails to end on a coordination error. `--min-interval 15m` matches the default `lease_duration / 4` (lease default 60m) -- tune if `lease_duration` changes.

See README § Claude Code Hooks and [`hooks/claude-code-settings.json`](../../hooks/claude-code-settings.json) for the canonical snippet.

### Git Ref Operations Trait

All git ref operations shell out to the `git` CLI behind a trait, following the same pattern as `GhIssueReader`/`GhIssueWriter` in `gh.rs`. A `GitRefOps` trait defines the I/O boundary; `GitCli` is the real implementation, tests inject a mock.

```rust
pub trait GitRefOps {
    fn resolve_ref(&self, root: &Path, refname: &str) -> Result<Option<String>>;
    fn list_refs(&self, root: &Path, pattern: &str) -> Result<Vec<(String, String)>>;
    fn read_ref_blob(&self, root: &Path, sha: &str, path: &str) -> Result<String>;
    fn create_ref_commit(&self, root: &Path, refname: &str, files: &[(&str, &str)]) -> Result<String>;
    fn update_ref(&self, root: &Path, refname: &str, new_sha: &str, old_sha: &str) -> Result<()>;
    fn delete_ref(&self, root: &Path, refname: &str) -> Result<()>;
    fn fetch_refs(&self, root: &Path, remote: &str, pattern: &str) -> Result<()>;
    fn push_ref(&self, root: &Path, remote: &str, refname: &str) -> Result<()>;
    fn push_ref_with_lease(&self, root: &Path, remote: &str, refname: &str, expected_old: Option<&str>) -> Result<()>;
    fn delete_remote_ref(&self, root: &Path, remote: &str, refname: &str) -> Result<()>;
    fn read_commit_timestamp(&self, root: &Path, sha: &str) -> Result<DateTime<Utc>>;
}
```

The `create_ref_commit` implementation pipes content through `git hash-object -w --stdin`, builds a tree with `git mktree`, creates a commit with `git commit-tree`, and points the ref with `git update-ref`. This is the same sequence the reservation module uses for ref-based number claims.

**src/engine/reservation.rs** @ `f7cf354` (reserve_next)
```rust
pub fn reserve_next(
    repo_root: &Path,
    remote: &str,
    prefix: &str,
    max_retries: u8,
    docs_dir: &Path,
    on_progress: impl Fn(ReservationProgress),
) -> Result<u32> {
    on_progress(ReservationProgress::QueryingRemote);
    let remote_existing = ls_remote(repo_root, remote, prefix)?;
    let remote_max = remote_existing.iter().copied().max().unwrap_or(0);
    let local_max = template::next_number(docs_dir, prefix).saturating_sub(1);
    let base = remote_max.max(local_max);
    let mut candidate = base + 1;

    for attempt in 0..max_retries {
        create_local_ref(repo_root, prefix, candidate)?;

        on_progress(ReservationProgress::PushAttempt {
            attempt: attempt + 1,
            max: max_retries,
            candidate,
        });
        match push_ref(repo_root, remote, prefix, candidate) {
            Ok(true) => {
                on_progress(ReservationProgress::Reserved { number: candidate });
                return Ok(candidate);
            }
            Ok(false) => {
                on_progress(ReservationProgress::PushRejected { candidate });
                cleanup_local_ref(repo_root, prefix, candidate)?;
                candidate += 1;
            }
            Err(e) => {
                let _ = cleanup_local_ref(repo_root, prefix, candidate);
                return Err(e.context(format!(
                    "Push failed on attempt {} of {}",
                    attempt + 1,
                    max_retries
                )));
            }
        }
    }

    bail!(
        "Failed to reserve a document number for prefix '{}' after {} attempts \
         (tried numbers {} through {})",
        prefix,
        max_retries,
        base + 1,
        base + max_retries as u32
    )
}
```
**src/engine/gh.rs** @ `f7cf354` (GhIssueReader)
```rust
pub trait GhIssueReader {
    fn issue_list(
        &self,
        repo: &str,
        labels: &[String],
        json_fields: &[String],
        limit: Option<u64>,
    ) -> Result<Vec<GhIssue>>;

    fn issue_view(&self, repo: &str, number: u64) -> Result<GhIssue>;

    /// Read-only fetch of an issue's comment thread (`GET
    /// repos/{repo}/issues/{number}/comments`). Lives on the reader only:
    /// comments are never authored, edited, or round-tripped back to GitHub.
    fn issue_comments(&self, repo: &str, number: u64) -> Result<Vec<GhComment>>;
}
```

This lives in a new `engine/git_ref.rs` module alongside `gh.rs`, following the same structure: data types, trait definition, `GitCli` implementation, `MockGitRefClient` in a `test_support` submodule.

The existing reservation module can be migrated to use `GitRefOps` in a follow-up, giving the trait a second concrete consumer.

### Distributed Safety Properties

The distributed lease protocol relies on the following safety properties:

- **Linearization point at the remote**: Every lease mutation (`acquire`, `heartbeat`, `release`, `force_acquire`) writes to the remote ref with explicit CAS via `git push --force-with-lease=ref:<expected_old>` before the local ref advances. The local `git update-ref <ref> <new> <old>` is a follow-up cache update, not the linearization point. Operations push first, then update local on success; local never advances past what the remote accepted.
- **Fetch-before-check (glob, with prune)**: `acquire`, `heartbeat`, `release`, `force_acquire` all fetch `refs/lazyspec/leases/{type}/*` with `--prune` before reading local state. Single-ref fetches leave stale local refs surviving when their remote counterparts have been deleted; glob fetch with prune clears them. The fetch is best-effort: a missing remote ref is benign (treated as "no lease"), other errors propagate.
- **Clock skew tolerance**: The `grace_period` (default 2m) absorbs NTP drift between honest agents. Force-acquire computes expiry from the commit's committer timestamp; that timestamp is client-written and baked into the commit SHA, so it cannot be rewritten server-side. To bound adversarial or pathological skew, `force_acquire` also rejects leases whose commit timestamp is more than `max_clock_skew` (default 5m) ahead of the caller's local clock. Operationally, agents must be reasonably NTP-synchronized: split-brain is reachable iff `|Δ_clocks| > duration + grace_period`.
- **Network partition behavior**: Lease mutations require the remote (fetch failures and push failures both abort the operation). The implementation does not silently fall back to local-only writes — a heartbeat under partition returns `Err` rather than advancing local state; an acquire under partition fails before producing any commit. The read-only `query()` is the one exception: a failed fetch is logged and the cached local view is returned. The agent layer is expected to handle these errors (retry with backoff, surface to the daemon, etc.) rather than the engine guessing a partition-tolerance policy.
- **Initial ref creation**: `acquire` pushes with `--force-with-lease=ref:0000000000000000000000000000000000000000`, requiring the remote ref to be absent. Two agents racing both see "ref does not exist" locally; only one push lands first and creates the ref, the other's CAS expectation (`expected_old = zero`) no longer matches and the push is rejected with a clear stale-info error.

### Fetch Refspecs

Custom refs aren't fetched by default. The `.git/config` needs:

```
[remote "origin"]
    fetch = +refs/lazyspec/*:refs/lazyspec/*
```

`lazyspec init` adds this when any type uses `store = "git-ref"`. `lazyspec setup` adds it for new clones. `lazyspec validate` warns if it's missing.

### Init and Setup

- `lazyspec init`: creates `.lazyspec.toml` with store config, adds refspec when needed, updates `.gitignore` for `git-ref` type dirs. Interactive wizard with flag overrides.
- `lazyspec setup`: for new clones. Reads existing `.lazyspec.toml`, adds refspec, runs initial fetch of ref-stored documents.

Shallow clones are detected and warned against (`git rev-parse --is-shallow-repository`).

### Configuration

@draft CoordinationConfig {
    remote: String,           // default "origin"
    lease_duration: String,   // default "60m"
    grace_period: String,     // default "2m"
    max_push_retries: u8,     // default 5
    max_clock_skew: String,   // default "5m" - bound on committer-date trust during force_acquire
}

```toml
[[types]]
name = "rfc"
prefix = "RFC"
dir = "docs/rfcs"
store = "filesystem"

[[types]]
name = "story"
prefix = "STORY"
dir = "docs/stories"
store = "filesystem"

[[types]]
name = "iteration"
prefix = "ITERATION"
dir = "docs/iterations"
store = "git-ref"

[[types]]
name = "adr"
prefix = "ADR"
dir = "docs/adrs"
store = "filesystem"

[coordination]
remote = "origin"
lease_duration = "60m"
grace_period = "2m"
max_push_retries = 5
max_clock_skew = "5m"
```

### Graceful Degradation

If the remote is unreachable:
- _Claim, release, heartbeat_: fail. Coordination requires a remote.
- _Git-ref create/update_: local ref commit succeeds. Push fails but document is readable locally.
- _Git-ref read_: works from the shadow cache (as fresh as the last successful fetch). Falls back to locally fetched refs if cache is cold.
- _Filesystem reads_: always work.
- _Filesystem writes (via lazyspec)_: fail if lease check requires remote.

### Future Backends

The `store` field is an enum that can grow. `github-issues` was added in [[RFC-037|RFC-037-github-issues-document-store]]. Potential future backends:

- `sqlite`: local database for fast queries, bulk operations, and offline-first workflows. No remote coordination, but useful for large projects where filesystem scanning is slow.

Each backend implements `DocumentStore` (create, update, delete) and uses `.lazyspec/cache/{type}/` for non-filesystem reads. The document model, relationships, and validation are backend-agnostic.

## Stories

1. `GitRefOps` trait and lease engine -- `GitRefOps` trait in `engine/git_ref.rs` (data types, trait, `GitCli` impl, `MockGitRefClient`). Lease CRUD on `refs/lazyspec/leases/{type}/{id}` using commit objects via `GitRefOps`. Acquire, release, admin-release, heartbeat, force-acquire with grace period, query. Agent identity resolution. `lazyspec claim/release/leases/heartbeat` CLI subcommands with `--json`. Lease-gate enforcement on writes via lazyspec (all backends).

2. Git-ref storage backend -- `StoreBackend::GitRef` variant. `GitRefStore<R: GitRefOps>` implementing `DocumentStore` (create/update/delete via commit-chain CRUD on `refs/lazyspec/{type}/{id}`). Shadow cache in `.lazyspec/cache/{type}/`. `Store::load_with_fs` dispatch for `GitRef`. `dispatch_for_type` extended with third parameter. `lazyspec fetch` materializes cache. Extend `list/show/search/validate/context/status` to operate across all three backends.

3. Init, setup, and config -- `store = "git-ref"` on `TypeDef`. `[coordination]` config section. `lazyspec init` wizard with store selection. `lazyspec setup` for new clones. Fetch refspec management. `.gitignore` for `.lazyspec/cache/` when git-ref types configured. Shallow clone detection. Shared remote validation with `[numbering.reserved]`.

4. TUI integration -- display git-ref documents alongside filesystem documents. Lease status indicators. Claim/release from TUI. Heartbeat on poll. Context chain display across backends (RFC -> Story -> Iteration). Status filtering.

5. Claude Code hooks -- hook definitions for session-start (claim), post-tool-use (heartbeat), session-end (release). Documentation for orchestrator integration. `$ASSIGNED_TASK` convention.

---

## Relations

**Implemented by** — 0/3 complete

- 🟢 [[STORY-108|STORY-108-gitrefops-trait-and-lease-engine]] GitRefOps trait and lease engine
- 🟢 [[STORY-109|STORY-109-git-ref-storage-backend]] Git-ref storage backend
- 🟢 [[STORY-120|STORY-120-claude-code-lease-hooks-and-heartbeat-throttle]] Claude Code lease hooks and heartbeat throttle

**Related to**

- ⚫ [[AUDIT-014|AUDIT-014-manual-testing-git-ref-storage-and-lease-engine-stories-108-109]] ~~Manual testing: git-ref storage and lease engine (Stories 108/109)~~
- 🟢 [[AUDIT-015|AUDIT-015-git-ref-store-manual-test-plan]] git-ref-store-manual-test-plan
- 🟡 [[AUDIT-016|AUDIT-016-distributed-lease-protocol-safety-review]] Distributed lease protocol safety review
- ⚪ [[BUG-028|BUG-028-git-ref-store-races-itself-on-concurrent-writes-and-wedges-the-remote-after-one-missed-push]] git-ref store races itself on concurrent writes and wedges the remote after one missed push
- 🟢 [[ITERATION-156|ITERATION-156-distributed-lease-protocol-hardening]] distributed-lease-protocol-hardening
- 🟢 [[RFC-030|RFC-030-git-based-document-number-reservation]] Git-Based Document Number Reservation
- ⚫ [[RFC-036|RFC-036-agent-orchestration-daemon]] ~~Agent Orchestration Daemon~~
- 🟢 [[RFC-037|RFC-037-github-issues-document-store]] GitHub Issues Document Store
- ⚫ [[RFC-041|RFC-041-agent-orchestration-daemon-revised]] ~~Agent Orchestration Daemon (revised)~~
- 🟡 [[RFC-059|RFC-059-backlog-queue-ownership-prioritization-and-a-computed-work-queue]] Backlog queue: ownership, prioritization, and a computed work queue
- 🟢 [[RFC-062|RFC-062-interactive-config-wizard-project-bootstrap-and-type-authoring]] Interactive config wizard: project bootstrap and type authoring

<details><summary>Graph</summary>

```mermaid
graph LR
  AUDIT_014["AUDIT-014 Manual testing: git-ref storage and lease engine (Stories 108/109)"]
  AUDIT_015["AUDIT-015 git-ref-store-manual-test-plan"]
  AUDIT_016["AUDIT-016 Distributed lease protocol safety review"]
  BUG_028["BUG-028 git-ref store races itself on concurrent writes and wedges the remote after one missed push"]
  ITERATION_156["ITERATION-156 distributed-lease-protocol-hardening"]
  RFC_030["RFC-030 Git-Based Document Number Reservation"]
  RFC_035["RFC-035 Git Ref Task Coordination"]
  RFC_036["RFC-036 Agent Orchestration Daemon"]
  RFC_037["RFC-037 GitHub Issues Document Store"]
  RFC_041["RFC-041 Agent Orchestration Daemon (revised)"]
  RFC_059["RFC-059 Backlog queue: ownership, prioritization, and a computed work queue"]
  RFC_062["RFC-062 Interactive config wizard: project bootstrap and type authoring"]
  STORY_108["STORY-108 GitRefOps trait and lease engine"]
  STORY_109["STORY-109 Git-ref storage backend"]
  STORY_120["STORY-120 Claude Code lease hooks and heartbeat throttle"]
  RFC_035 -->|related-to| RFC_030
  AUDIT_014 -->|related-to| RFC_035
  AUDIT_015 -->|related-to| RFC_035
  AUDIT_016 -->|related-to| RFC_035
  BUG_028 -->|related-to| RFC_035
  ITERATION_156 -->|related-to| RFC_035
  RFC_036 -->|related-to| RFC_035
  RFC_037 -->|related-to| RFC_035
  RFC_041 -->|related-to| RFC_035
  RFC_059 -->|related-to| RFC_035
  RFC_062 -->|related-to| RFC_035
  STORY_108 -->|implements| RFC_035
  STORY_109 -->|implements| RFC_035
  STORY_120 -->|implements| RFC_035
  style RFC_035 stroke-width:3px
```

</details>

<sub>Source: [docs/rfcs/RFC-035-git-ref-document-storage-with-lease-based-claiming.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/rfcs/RFC-035-git-ref-document-storage-with-lease-based-claiming.md) · mirror, do not edit here</sub>
