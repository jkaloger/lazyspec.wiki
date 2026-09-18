# RFC-046 — Pluggable agent runtime and user-authored prompt templates

🟢 `accepted` · [[rfc|RFCs]] · 2026-06-18 · jkaloger · edited 2026-06-19

> **Supersedes** [[RFC-016|RFC-016-init-agents-from-tui]] ~~Init agents from tui~~ ⚫

## Problem

Interactive agent mode ([[RFC-016|RFC-016-init-agents-from-tui]]) shipped, but the implementation is rigid in three ways that this RFC removes.

`AgentSpawner::spawn` in `src/tui/agent.rs` hardcodes the runtime: `Command::new("claude").args(["-p", prompt])` with a fixed `--allowedTools` string. There is no seam to swap the backend, so adding another runtime (pi, opencode server) means editing the spawner.

Prompts are hardcoded in Rust. `build_expand_prompt` and `build_create_children_prompt` bake prompt text into the binary. A project cannot change what the agent is told without recompiling lazyspec, which contradicts the unopinionated direction of [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]] and the strict-config / no-engine-defaults stance of [[ADR-011|ADR-011-strict-config-load-with-no-engine-baked-defaults]].

Agent mode is always on. There is no per-type gate and no opt-in. Every document type offers the same fixed action set whether or not the project wants agents involved.

This RFC supersedes [[RFC-016|RFC-016-init-agents-from-tui]]. The orchestration-daemon line ([[RFC-036|RFC-036-agent-orchestration-daemon]], [[RFC-041|RFC-041-agent-orchestration-daemon-revised]]) is rejected; nothing here depends on or shares design with it. The scope is the interactive, TUI-initiated agent path only.

## Intent

Make interactive agent mode pluggable, user-authored, and opt-in, without baking any default behaviour into the engine.

- Headless background runs sit behind a trait so the backend is swappable. v1 ships one implementation that runs `claude -p`.
- A template declares one of two run modes. Headless is the existing background flow. Interactive hands over the terminal (like the `e` editor command but for a live agent session), and the command it launches is configured in toml: `claude`, `opencode`, `pi`, or a custom shell/tmux command.
- What the agent is told comes from user-authored prompt templates in `.lazyspec/agents/`, rendered with a real template engine. The engine ships no prompts.
- Whether a document type exposes agents at all is declared per type in config. Absent declaration means off.

Zero defaults is the organising principle. With no config and no template files, agent mode does not appear. There is no embedded prompt to fall back to and nothing for `init` to write. This matches [[ADR-011|ADR-011-strict-config-load-with-no-engine-baked-defaults]] (the engine carries no default ontology; config is the sole source) and [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]] (the tool is unopinionated about taxonomy).

## Design

### Runtime seam

A template declares one of two run modes, and they are built differently: headless is a background job behind a trait, interactive is a configured shell command. They are not two methods on one trait -- interactive has a single behaviour (run whatever the project configured), so per dictum 6 it earns no trait.

**Headless.** Spawning a background agent is subprocess I/O. Per dictum 4, I/O boundaries are defined by traits so production and test code share one interface; `AgentRunner` is that seam (a fake runner lets tests assert on the `AgentContext` without launching a process). v1 ships one implementation, `ClaudeP`, running `claude -p`. pi / opencode-server headless backends are admitted by adding impls later; out of scope for v1.

@draft AgentRunner {
fn spawn(&self, ctx: AgentContext) -> Result<AgentHandle>;
}

@draft AgentContext {
prompt: String,
allowed_tools: Option<String>,
doc_path: PathBuf,
session_id: String,
}

@draft AgentHandle {
session_id: String,
child: Child,
}

`ClaudeP` runs `claude -p <prompt> --session-id <id>` with stdio discarded, passing `--allowedTools` when `allowed_tools` is `Some`. The current spawn logic in **src/tui/agent.rs** @ `021d597` (AgentSpawner)
```rust
pub struct AgentSpawner {
    running: Vec<(String, Child)>,
    pub records: Vec<AgentRecord>,
    runner: Arc<dyn AgentRunner>,
    history_dir: PathBuf,
}
``` refactors onto this trait: `AgentSpawner` becomes the lifecycle/record owner (history, poll, status) and delegates process creation to an injected `AgentRunner`. The hardcoded `Command::new("claude")` call moves into `ClaudeP`.

**Interactive.** Interactive hands over the terminal: the agent runs in the foreground attached to the inherited stdio, blocking until it exits, exactly as the `e` editor command does today (**src/tui/infra/event_loop.rs** @ `021d597` (run_editor)
```rust
fn run_editor(terminal: &mut Terminal<CrosstermBackend<io::Stdout>>, path: &Path) -> Result<()> {
    execute!(terminal.backend_mut(), LeaveAlternateScreen)?;
    disable_raw_mode()?;

    let command = crate::tui::state::resolve_editor_command();
    let (program, args) = command.split_first().expect("editor command is non-empty");
    let status = Command::new(program).args(args).arg(path).status();

    enable_raw_mode()?;
    execute!(terminal.backend_mut(), EnterAlternateScreen)?;
    terminal.clear()?;

    if let Err(e) = status {
        eprintln!("Failed to launch editor '{}': {}", program, e);
    }

    Ok(())
}
``` leaves the alternate screen, disables raw mode, runs the child to completion, then restores). Which tool runs is a property of the machine and project, not the document, so it is configured once in toml:

```toml
[agents]
interactive = 'claude "$LAZYSPEC_PROMPT"'
# or 'opencode -p "$LAZYSPEC_PROMPT"', 'pi', 'tmux new-window claude "$LAZYSPEC_PROMPT"'
```

@draft AgentsConfig {
interactive: Option<String>,
}

The string is run via `bash -lc`. The engine sets `LAZYSPEC_PROMPT` (the rendered template body) and `LAZYSPEC_DOC_PATH` in the child's environment; the command references them. Passing the prompt by environment variable rather than interpolating it into the command line avoids shell-quoting rendered markdown. Zero defaults ([[ADR-015|ADR-015-agent-prompts-are-user-authored-templates-with-zero-engine-defaults]]) holds: there is no built-in interactive command. When `[agents] interactive` is unset, interactive actions are unavailable -- templates with `mode: interactive` do not run and are not offered.

The engine builds the `Command` (program, args, env) for both modes; it never touches terminal state. The alternate-screen / raw-mode dance around an interactive run stays in the TUI event loop (dictum 3: the engine makes no assumption about a terminal). The TUI suspends before running the command and restores (and drains buffered stdin) after, mirroring `run_editor`. CLI and TUI never depend on each other (dictum 3).

### Prompt templates

A prompt template is a markdown file at `.lazyspec/agents/<name>.md` with YAML frontmatter and a minijinja body:

```markdown
---
name: pair-session
description: Open a live Claude session on this document
mode: interactive
allowed_tools: "Read,Edit,Bash(lazyspec *)"
---
You are pairing on {{ document.path }}.
Here is the current {{ document.type }}:

{{ document.body }}
```

@draft AgentPrompt {
name: String,
description: String,
mode: RunMode,
allowed_tools: Option<String>,
body_template: String,
}

@draft RunMode {
Headless,
Interactive,
}

Discovery reads `*.md` under `.lazyspec/agents/`. Frontmatter requires `name` and `description`; `mode` and `allowed_tools` are optional. `mode` defaults to `headless` (background `claude -p`); `interactive` marks the action for terminal handover. The body is rendered with minijinja in strict-undefined mode, so a reference to an unknown variable is an error surfaced to the user, not a silent empty string. A file with missing or malformed frontmatter is skipped with a warning and does not appear in the dialog.

Render context:

- `document`: the selected document, exposing `id`, `title`, `type`, `body`, `status`, `path`.
- `child_types`: the list of child type names for `document.type`, derived from the parent-child rules already in config. This is what lets a user author a "create children" prompt without the engine hardcoding one: the template decides how to use `child_types`.
- `context`: the selected document's resolved lineage, so a template can carry parent RFCs, Stories, and ADRs into the prompt as constraints (e.g. "refine this iteration against the RFC it implements"). It exposes `context.ancestors` (the `implements` chain, nearest parent first) and `context.related` (adjacent `related-to` documents). Each entry exposes the same `document.*` fields, so a template iterates `{% for node in context.ancestors %}{{ node.type }} {{ node.id }}: {{ node.body }}{% endfor %}`. Sourced from the existing **src/engine/context.rs** @ `021d597` (resolve_chain)
```rust
pub fn resolve_chain<'a>(store: &'a Store, id: &str, depth: usize) -> Result<ResolvedContext<'a>> {
    let doc = store
        .resolve_shorthand(id)
        .map_err(|e| match e {
            ResolveError::NotFound(id) => anyhow::anyhow!("document not found: {}", id),
            ResolveError::Ambiguous { id, matches } => {
                let paths: Vec<String> = matches.iter().map(|m| m.to_string_lossy().to_string()).collect();
                anyhow::anyhow!("Ambiguous ID '{}' matches multiple documents:\n  {}\nSpecify the full path to show a specific document.", id, paths.join("\n  "))
            }
        })?;

    // BFS upward over the configured parent-child relationships. The
    // seen-set both dedups shared ancestors (diamonds) and guards against
    // cycles (re-entering a node).
    let mut seen: HashSet<PathBuf> = HashSet::new();
    let mut queue: VecDeque<&DocMeta> = VecDeque::new();
    let mut discovered: HashMap<PathBuf, &DocMeta> = HashMap::new();
    let mut node_parents: HashMap<PathBuf, Vec<PathBuf>> = HashMap::new();

    seen.insert(doc.path.clone());
    queue.push_back(doc);
    discovered.insert(doc.path.clone(), doc);

    while let Some(current) = queue.pop_front() {
        let mut parents: Vec<PathBuf> = Vec::new();
        for rel in &current.related {
            let Some(parent) = store.resolve_relation_target(&rel.target) else {
                continue;
            };
            if !store.traversal_walk.walks_chain(
                current.doc_type.as_str(),
                rel.rel_type.as_str(),
                parent.doc_type.as_str(),
            ) {
                continue;
            }
            if !parents.contains(&parent.path) {
                parents.push(parent.path.clone());
            }
            if seen.insert(parent.path.clone()) {
                discovered.insert(parent.path.clone(), parent);
                queue.push_back(parent);
            }
        }
        node_parents.insert(current.path.clone(), parents);
    }

    let nodes = topo_order(&discovered, &node_parents);

    // Forward context: the target's chain children, each one hop out and
    // reached through the target.
    let target_path = doc.path.clone();
    let forward: Vec<RelatedRef> = chain_children(store, &target_path)
        .into_iter()
        .map(|child| RelatedRef {
            doc: child.doc,
            relation: child.relation.clone(),
            distance: 1,
            via: target_path.clone(),
        })
        .collect();

    // Related: BFS over the configured related relationships (both directions),
    // bounded by `depth`. Hop 0's frontier is the chain/DAG nodes; each
    // subsequent hop expands one ring of related neighbours. First discovery
    // wins, so a doc's recorded `distance` is its shortest hop count. Frontiers
    // and neighbours are processed in path order, so when a doc is reachable
    // from two frontier docs at the same hop the lexicographically-smallest
    // `via` wins (deterministic, test-stable).
    let chain_paths: HashSet<PathBuf> = nodes.iter().map(|n| n.doc.path.clone()).collect();
    let mut related_seen: HashSet<PathBuf> = HashSet::new();
    let mut related: Vec<RelatedRef> = Vec::new();

    let mut frontier: Vec<PathBuf> = chain_paths.iter().cloned().collect();
    frontier.sort();

    for hop in 1..=depth {
        let mut next_frontier: Vec<PathBuf> = Vec::new();

        for from in &frontier {
            let mut neighbours = related_neighbours(store, from);
            neighbours.sort_by(|a, b| a.doc.path.cmp(&b.doc.path));

            for neighbour in neighbours {
                let path = &neighbour.doc.path;
                if chain_paths.contains(path) || !related_seen.insert(path.clone()) {
                    continue;
                }
                related.push(RelatedRef {
                    doc: neighbour.doc,
                    relation: neighbour.relation.clone(),
                    distance: hop,
                    via: from.clone(),
                });
                next_frontier.push(path.clone());
            }
        }

        frontier = next_frontier;
        if frontier.is_empty() {
            break;
        }
    }

    Ok(ResolvedContext {
        target: doc,
        nodes,
        forward,
        related,
    })
}
``` (`ResolvedContext`), already consumed by the resolve-context CLI and the TUI Relations/Graph views; this RFC reuses it for the render scope rather than re-deriving the DAG. The descendant/forward direction is omitted -- a prompt's constraints come from what a document implements, not from what implements it.

The engine owns loading, frontmatter parsing, and rendering. The result is a fully rendered prompt string plus the template's metadata; the headless path passes the string to `AgentRunner::spawn`, the interactive path exports it as `$LAZYSPEC_PROMPT`.

`allowed_tools` is per template (frontmatter) and applies to the headless `claude -p` path: a template that sets it spawns with `--allowedTools`, one that omits it relies on the runtime's defaults. It is ignored for `mode: interactive`, where the configured command (claude, opencode, tmux, ...) owns its own tool policy. The only global `[agents]` key is the interactive launch command; action gating stays per type and tool scope stays per template.

### Per-type opt-in

**src/engine/config.rs** @ `021d597` (TypeDef)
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
``` gains an `agents` field:

```toml
[[types]]
name = "rfc"
agents = ["expand", "create-children"]

[[types]]
name = "story"
# no agents key -> agent mode off for stories
```

The list entries are template file stems under `.lazyspec/agents/`. An absent `agents` key (the default via `#[serde(default)]`) means the type exposes no agents. Resolution is: given the selected document's type, intersect the type's `agents` list with the templates that actually loaded; the result is the action set for that document. A configured name with no matching template file is reported (the user named an action they did not author); a template file not referenced by any type is simply unused.

This keeps gating per type with no global toggle, consistent with the locked direction. Strict-load semantics ([[ADR-011|ADR-011-strict-config-load-with-no-engine-baked-defaults]]) apply to the field's shape, but an empty/absent `agents` list is the valid "off" state, not an error.

### TUI dialog

Pressing `a` on a selected document opens the action dialog. The dialog is fully template-driven: it lists the templates resolved for the document's type (each shown by its frontmatter `name` and `description`), plus one freeform "Custom prompt" entry that takes typed text and spawns with no template and no `allowed_tools` restriction beyond the runtime default. There are no built-in Expand / Create-children entries; those become ordinary templates the user authors if they want them.

Selecting an entry dispatches by its `mode`. A headless action spawns in the background through `AgentRunner::spawn`, records an `AgentRecord`, and returns immediately so the TUI stays responsive (the existing flow). An interactive action suspends the TUI, runs the configured `[agents] interactive` command (`bash -lc` with `$LAZYSPEC_PROMPT` / `$LAZYSPEC_DOC_PATH` exported), and blocks until the session exits, then restores the screen and drains buffered stdin -- the same suspend/run/restore sequence as `run_editor`. Interactive runs are foreground and synchronous; like `e`, they leave no `AgentRecord`. The dialog distinguishes the two so the user knows a selection will hand over the terminal; when `[agents] interactive` is unset, interactive templates are not offered.

If the document's type has no resolved templates, the dialog offers only Custom prompt (or, if the project wants agents fully off for that type and authors no Custom path, nothing). This supersedes [[STORY-051|STORY-051-agent-invocation-from-tui]]'s fixed action set.

### History location cleanup

`agent_history_dir` in `src/tui/agent.rs` writes run records to `$HOME/.lazyspec/agents/`. Prompt templates now live at `<repo>/.lazyspec/agents/`. Same relative path, different roots, which is confusing and risks a future reader conflating the two. This RFC relocates run history to `<repo>/.lazyspec/cache/agents/` (alongside the existing `.lazyspec/cache/`), leaving `.lazyspec/agents/` exclusively for user-authored templates.

## Interfaces

- @draft AgentRunner -- headless background spawn seam; `ClaudeP` is the sole v1 impl.
- @draft AgentContext / @draft AgentHandle -- inputs and headless handle for a spawned agent.
- @draft AgentPrompt / @draft RunMode -- parsed template (frontmatter + minijinja body), `mode` selecting headless vs interactive.
- @draft AgentsConfig -- the `[agents]` block; `interactive` is the optional shell command for terminal handover.
- **src/engine/config.rs** @ `021d597` (TypeDef)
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
``` -- gains `agents: Vec<String>`.
- **src/engine/context.rs** @ `021d597` (resolve_chain)
```rust
pub fn resolve_chain<'a>(store: &'a Store, id: &str, depth: usize) -> Result<ResolvedContext<'a>> {
    let doc = store
        .resolve_shorthand(id)
        .map_err(|e| match e {
            ResolveError::NotFound(id) => anyhow::anyhow!("document not found: {}", id),
            ResolveError::Ambiguous { id, matches } => {
                let paths: Vec<String> = matches.iter().map(|m| m.to_string_lossy().to_string()).collect();
                anyhow::anyhow!("Ambiguous ID '{}' matches multiple documents:\n  {}\nSpecify the full path to show a specific document.", id, paths.join("\n  "))
            }
        })?;

    // BFS upward over the configured parent-child relationships. The
    // seen-set both dedups shared ancestors (diamonds) and guards against
    // cycles (re-entering a node).
    let mut seen: HashSet<PathBuf> = HashSet::new();
    let mut queue: VecDeque<&DocMeta> = VecDeque::new();
    let mut discovered: HashMap<PathBuf, &DocMeta> = HashMap::new();
    let mut node_parents: HashMap<PathBuf, Vec<PathBuf>> = HashMap::new();

    seen.insert(doc.path.clone());
    queue.push_back(doc);
    discovered.insert(doc.path.clone(), doc);

    while let Some(current) = queue.pop_front() {
        let mut parents: Vec<PathBuf> = Vec::new();
        for rel in &current.related {
            let Some(parent) = store.resolve_relation_target(&rel.target) else {
                continue;
            };
            if !store.traversal_walk.walks_chain(
                current.doc_type.as_str(),
                rel.rel_type.as_str(),
                parent.doc_type.as_str(),
            ) {
                continue;
            }
            if !parents.contains(&parent.path) {
                parents.push(parent.path.clone());
            }
            if seen.insert(parent.path.clone()) {
                discovered.insert(parent.path.clone(), parent);
                queue.push_back(parent);
            }
        }
        node_parents.insert(current.path.clone(), parents);
    }

    let nodes = topo_order(&discovered, &node_parents);

    // Forward context: the target's chain children, each one hop out and
    // reached through the target.
    let target_path = doc.path.clone();
    let forward: Vec<RelatedRef> = chain_children(store, &target_path)
        .into_iter()
        .map(|child| RelatedRef {
            doc: child.doc,
            relation: child.relation.clone(),
            distance: 1,
            via: target_path.clone(),
        })
        .collect();

    // Related: BFS over the configured related relationships (both directions),
    // bounded by `depth`. Hop 0's frontier is the chain/DAG nodes; each
    // subsequent hop expands one ring of related neighbours. First discovery
    // wins, so a doc's recorded `distance` is its shortest hop count. Frontiers
    // and neighbours are processed in path order, so when a doc is reachable
    // from two frontier docs at the same hop the lexicographically-smallest
    // `via` wins (deterministic, test-stable).
    let chain_paths: HashSet<PathBuf> = nodes.iter().map(|n| n.doc.path.clone()).collect();
    let mut related_seen: HashSet<PathBuf> = HashSet::new();
    let mut related: Vec<RelatedRef> = Vec::new();

    let mut frontier: Vec<PathBuf> = chain_paths.iter().cloned().collect();
    frontier.sort();

    for hop in 1..=depth {
        let mut next_frontier: Vec<PathBuf> = Vec::new();

        for from in &frontier {
            let mut neighbours = related_neighbours(store, from);
            neighbours.sort_by(|a, b| a.doc.path.cmp(&b.doc.path));

            for neighbour in neighbours {
                let path = &neighbour.doc.path;
                if chain_paths.contains(path) || !related_seen.insert(path.clone()) {
                    continue;
                }
                related.push(RelatedRef {
                    doc: neighbour.doc,
                    relation: neighbour.relation.clone(),
                    distance: hop,
                    via: from.clone(),
                });
                next_frontier.push(path.clone());
            }
        }

        frontier = next_frontier;
        if frontier.is_empty() {
            break;
        }
    }

    Ok(ResolvedContext {
        target: doc,
        nodes,
        forward,
        related,
    })
}
``` -- existing DAG resolver; reused to populate the `context` render variable (ancestors + related).
- **src/tui/agent.rs** @ `021d597` (AgentSpawner)
```rust
pub struct AgentSpawner {
    running: Vec<(String, Child)>,
    pub records: Vec<AgentRecord>,
    runner: Arc<dyn AgentRunner>,
    history_dir: PathBuf,
}
``` -- refactored to delegate process creation to an `AgentRunner`; history dir relocated.

## Stories

1. **AgentRunner trait + ClaudeP impl.** Introduce the `AgentRunner` trait (`spawn` headless) and `AgentContext` / `AgentHandle` in the engine. Implement `ClaudeP` running `claude -p`. Refactor **src/tui/agent.rs** @ `021d597` (AgentSpawner)
```rust
pub struct AgentSpawner {
    running: Vec<(String, Child)>,
    pub records: Vec<AgentRecord>,
    runner: Arc<dyn AgentRunner>,
    history_dir: PathBuf,
}
``` so it owns records/polling and delegates spawning to an injected `AgentRunner`. No behaviour change to the existing actions yet; this is the seam.

2. **Prompt template load + render.** `.lazyspec/agents/*.md` discovery, frontmatter parse (`name`, `description`, optional `mode`, optional `allowed_tools`), minijinja strict-undefined render with `document.*`, `child_types`, and `context` (resolved lineage from **src/engine/context.rs** @ `021d597` (resolve_chain)
```rust
pub fn resolve_chain<'a>(store: &'a Store, id: &str, depth: usize) -> Result<ResolvedContext<'a>> {
    let doc = store
        .resolve_shorthand(id)
        .map_err(|e| match e {
            ResolveError::NotFound(id) => anyhow::anyhow!("document not found: {}", id),
            ResolveError::Ambiguous { id, matches } => {
                let paths: Vec<String> = matches.iter().map(|m| m.to_string_lossy().to_string()).collect();
                anyhow::anyhow!("Ambiguous ID '{}' matches multiple documents:\n  {}\nSpecify the full path to show a specific document.", id, paths.join("\n  "))
            }
        })?;

    // BFS upward over the configured parent-child relationships. The
    // seen-set both dedups shared ancestors (diamonds) and guards against
    // cycles (re-entering a node).
    let mut seen: HashSet<PathBuf> = HashSet::new();
    let mut queue: VecDeque<&DocMeta> = VecDeque::new();
    let mut discovered: HashMap<PathBuf, &DocMeta> = HashMap::new();
    let mut node_parents: HashMap<PathBuf, Vec<PathBuf>> = HashMap::new();

    seen.insert(doc.path.clone());
    queue.push_back(doc);
    discovered.insert(doc.path.clone(), doc);

    while let Some(current) = queue.pop_front() {
        let mut parents: Vec<PathBuf> = Vec::new();
        for rel in &current.related {
            let Some(parent) = store.resolve_relation_target(&rel.target) else {
                continue;
            };
            if !store.traversal_walk.walks_chain(
                current.doc_type.as_str(),
                rel.rel_type.as_str(),
                parent.doc_type.as_str(),
            ) {
                continue;
            }
            if !parents.contains(&parent.path) {
                parents.push(parent.path.clone());
            }
            if seen.insert(parent.path.clone()) {
                discovered.insert(parent.path.clone(), parent);
                queue.push_back(parent);
            }
        }
        node_parents.insert(current.path.clone(), parents);
    }

    let nodes = topo_order(&discovered, &node_parents);

    // Forward context: the target's chain children, each one hop out and
    // reached through the target.
    let target_path = doc.path.clone();
    let forward: Vec<RelatedRef> = chain_children(store, &target_path)
        .into_iter()
        .map(|child| RelatedRef {
            doc: child.doc,
            relation: child.relation.clone(),
            distance: 1,
            via: target_path.clone(),
        })
        .collect();

    // Related: BFS over the configured related relationships (both directions),
    // bounded by `depth`. Hop 0's frontier is the chain/DAG nodes; each
    // subsequent hop expands one ring of related neighbours. First discovery
    // wins, so a doc's recorded `distance` is its shortest hop count. Frontiers
    // and neighbours are processed in path order, so when a doc is reachable
    // from two frontier docs at the same hop the lexicographically-smallest
    // `via` wins (deterministic, test-stable).
    let chain_paths: HashSet<PathBuf> = nodes.iter().map(|n| n.doc.path.clone()).collect();
    let mut related_seen: HashSet<PathBuf> = HashSet::new();
    let mut related: Vec<RelatedRef> = Vec::new();

    let mut frontier: Vec<PathBuf> = chain_paths.iter().cloned().collect();
    frontier.sort();

    for hop in 1..=depth {
        let mut next_frontier: Vec<PathBuf> = Vec::new();

        for from in &frontier {
            let mut neighbours = related_neighbours(store, from);
            neighbours.sort_by(|a, b| a.doc.path.cmp(&b.doc.path));

            for neighbour in neighbours {
                let path = &neighbour.doc.path;
                if chain_paths.contains(path) || !related_seen.insert(path.clone()) {
                    continue;
                }
                related.push(RelatedRef {
                    doc: neighbour.doc,
                    relation: neighbour.relation.clone(),
                    distance: hop,
                    via: from.clone(),
                });
                next_frontier.push(path.clone());
            }
        }

        frontier = next_frontier;
        if frontier.is_empty() {
            break;
        }
    }

    Ok(ResolvedContext {
        target: doc,
        nodes,
        forward,
        related,
    })
}
``` -- ancestors + related). Skip-and-warn on malformed files. Delete `build_expand_prompt` / `build_create_children_prompt`. Subsumes STORY-053 (custom agent prompts) -- STORY-053 should be superseded.

3. **Per-type opt-in config.** Add `agents: Vec<String>` to `TypeDef`, default empty. Resolution from a document's type to its allowed template set, with reporting of named-but-missing templates. Agent mode off when the list is absent/empty.

4. **TUI dialog rewired.** Replace the fixed action dialog with a template-driven list (frontmatter `name`/`description`) plus freeform Custom. Headless entries spawn through the runner with the rendered prompt and the template's `allowed_tools`. Supersedes [[STORY-051|STORY-051-agent-invocation-from-tui]]'s fixed actions.

5. **Interactive run mode.** Add the `[agents]` config block with `interactive: Option<String>`. Add `mode: RunMode` to `AgentPrompt`/template frontmatter (default headless). Build the interactive command from `[agents] interactive` via `bash -lc` with `$LAZYSPEC_PROMPT` and `$LAZYSPEC_DOC_PATH` exported. Wire the TUI dialog to dispatch interactive entries through the suspend/run/restore sequence (leave alternate screen, disable raw mode, run to exit, restore, drain stdin) modelled on > [unresolved: src/tui/infra/event_loop.rs#run_editor.] Interactive templates are offered only when `[agents] interactive` is set. No `AgentRecord` for interactive runs.

## Out of scope

- pi and opencode-server as headless backends. The `AgentRunner` trait is shaped to admit them; no impl ships here. (Interactive use of these tools needs no code -- it is just a different `[agents] interactive` command.)
- A configurable headless command. Headless stays `claude -p` (`ClaudeP`) in v1; only the interactive command is toml-driven.
- The orchestration daemon ([[RFC-036|RFC-036-agent-orchestration-daemon]] / [[RFC-041|RFC-041-agent-orchestration-daemon-revised]], rejected). No daemon, lease, or worktree machinery.
- [[STORY-052|STORY-052-agent-management-screen]] (agent management screen) behaviour. It continues to track running/past agents unchanged; only the history directory moves.

---

## Relations

**Implemented by** — 1/5 complete

- 🟢 [[STORY-132|STORY-132-agent-runner-trait-and-headless-claude-implementation]] Agent runner trait and headless Claude implementation
- 🟢 [[STORY-133|STORY-133-prompt-templates-from-lazyspec-agents-with-minijinja-rendering]] Prompt templates from .lazyspec/agents with minijinja rendering
- 🟢 [[STORY-134|STORY-134-per-type-opt-in-config-for-agent-actions]] Per-type opt-in config for agent actions
- 🟢 [[STORY-135|STORY-135-template-driven-tui-agent-action-dialog]] Template-driven TUI agent action dialog
- 🟢 [[STORY-136|STORY-136-interactive-agent-run-mode-with-configurable-command]] Interactive agent run mode with configurable command

**Related to**

- 🟡 [[ADR-014|ADR-014-agentrunner-trait-as-subprocess-seam-with-claude-p-as-sole-v1-impl]] AgentRunner trait as subprocess seam with claude -p as sole v1 impl
- 🟡 [[ADR-015|ADR-015-agent-prompts-are-user-authored-templates-with-zero-engine-defaults]] Agent prompts are user-authored templates with zero engine defaults
- 🟡 [[ADR-016|ADR-016-per-type-opt-in-for-agent-mode-off-by-default]] Per-type opt-in for agent mode, off by default
- 🟡 [[ADR-017|ADR-017-two-run-modes-on-the-agent-runtime-seam-interactive-via-tui-terminal-handover]] Interactive run mode via a configurable shell command and TUI terminal handover
- 🟡 [[RFC-047|RFC-047-tui-multi-document-selection-and-agent-dispatch]] TUI multi-document selection and agent dispatch
- 🟢 [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] Config-driven agent skills and workflow

**Supersedes**

- ⚫ [[RFC-016|RFC-016-init-agents-from-tui]] ~~Init agents from tui~~

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_014["ADR-014 AgentRunner trait as subprocess seam with claude -p as sole v1 impl"]
  ADR_015["ADR-015 Agent prompts are user-authored templates with zero engine defaults"]
  ADR_016["ADR-016 Per-type opt-in for agent mode, off by default"]
  ADR_017["ADR-017 Interactive run mode via a configurable shell command and TUI terminal handover"]
  RFC_016["RFC-016 Init agents from tui"]
  RFC_046["RFC-046 Pluggable agent runtime and user-authored prompt templates"]
  RFC_047["RFC-047 TUI multi-document selection and agent dispatch"]
  RFC_048["RFC-048 Config-driven agent skills and workflow"]
  STORY_132["STORY-132 Agent runner trait and headless Claude implementation"]
  STORY_133["STORY-133 Prompt templates from .lazyspec/agents with minijinja rendering"]
  STORY_134["STORY-134 Per-type opt-in config for agent actions"]
  STORY_135["STORY-135 Template-driven TUI agent action dialog"]
  STORY_136["STORY-136 Interactive agent run mode with configurable command"]
  RFC_046 -->|supersedes| RFC_016
  ADR_014 -->|related-to| RFC_046
  ADR_015 -->|related-to| RFC_046
  ADR_016 -->|related-to| RFC_046
  ADR_017 -->|related-to| RFC_046
  RFC_047 -->|related-to| RFC_046
  RFC_048 -->|related-to| RFC_046
  STORY_132 -->|implements| RFC_046
  STORY_133 -->|implements| RFC_046
  STORY_134 -->|implements| RFC_046
  STORY_135 -->|implements| RFC_046
  STORY_136 -->|implements| RFC_046
  style RFC_046 stroke-width:3px
```

</details>

<sub>Source: [docs/rfcs/RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/rfcs/RFC-046-pluggable-agent-runtime-and-user-authored-prompt-templates.md) · mirror, do not edit here</sub>
