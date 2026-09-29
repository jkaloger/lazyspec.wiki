# SPEC-014 — TUI Lifecycle and Threading

🟡 `draft` · [[spec|Specs]] · 2026-03-25 · jkaloger · edited 2026-09-07
[[#tui|Tag-tui]] [[#threading|Tag-threading]] [[#lifecycle|Tag-lifecycle]]

> **Related to** [[STORY-003|STORY-003-tui-dashboard]] TUI Dashboard 🟢
>
> **Related to** [[STORY-073|STORY-073-tui-async-document-creation]] TUI async document creation 🟢

## Summary

The TUI application follows a multi-threaded architecture where a single main thread owns all mutable state and rendering, while dedicated threads handle terminal input, filesystem watching, and one-shot capability probing. All inter-thread communication flows through a single unbounded `crossbeam_channel`, with events dispatched by variant in `handle_app_event`.

## Initialization

**src/tui/infra/event_loop.rs** @ `ad44f28` (run)
```rust
pub fn run(store: Store, config: &Config, no_hooks: bool) -> Result<()> {
    // Owned, reassignable session config: `reload_session` re-parses
    // `.lazyspec.toml` and rebinds this so subsequent reads see it.
    let mut config: Config = config.clone();

    // Probe terminal capabilities BEFORE entering raw mode and spawning the input thread.
    // `Picker::from_query_stdio` reads stdin directly to capture terminal capability responses;
    // running it concurrently with the crossterm input thread races for stdin and silently
    // consumes user keystrokes (the parser eats bytes looking for the DSR Status terminator).
    let picker = terminal_caps::create_picker();
    let protocol = terminal_caps::TerminalImageProtocol::from(picker.protocol_type());
    let tool_availability = content::diagram::ToolAvailability::detect();

    // Restore the terminal on panic. Without this, an unwinding panic skips the
    // teardown at the end of `run`, leaving raw mode and the alternate screen
    // active: the panic message overwrites the UI and the cursor is left
    // mispositioned. Chain the original hook so the message still prints.
    let original_hook = std::panic::take_hook();
    std::panic::set_hook(Box::new(move |info| {
        let _ = disable_raw_mode();
        let _ = execute!(io::stdout(), LeaveAlternateScreen, crossterm::cursor::Show);
        original_hook(info);
    }));

    enable_raw_mode()?;
    let mut stdout = io::stdout();
    execute!(stdout, EnterAlternateScreen)?;
    let backend = CrosstermBackend::new(stdout);
    let mut terminal = Terminal::new(backend)?;

    let mut app = App::new(
        store,
        &config,
        picker,
        Box::new(crate::engine::fs::RealFileSystem),
    );
    app.terminal_image_protocol = protocol;
    app.tool_availability = tool_availability;
    app.hook_env.disabled = no_hooks;
    app.refresh_validation(&config);
    // Seeds the header's unpushed count from whatever shared clones already
    // exist on disk (BUG-032 AC7), without a poll: `unpushed` never fetches,
    // so this is safe before the watcher/poll thread below is even spawned --
    // and it is the only way a `git`-only project (which `has_pollable_types`
    // excludes from the header's poll countdown) gets a correct count without
    // polling.
    app.recompute_unpushed_count(&config);

    let (tx, rx) = crossbeam_channel::unbounded();
    app.event_tx = tx.clone();

    // Background search worker (BUG-011): fuzzy-scoring every doc body takes
    // tens of milliseconds, which blocked the event loop when run per keystroke.
    // The worker owns each request's corpus snapshot (DICTUM-007: threads never
    // touch App state; messages only) and drains the channel to the newest
    // request before searching, so a burst of keystrokes costs one search.
    // Results carry their generation; the handler drops stale ones.
    let (search_tx, search_rx) = crossbeam_channel::unbounded::<crate::tui::state::SearchRequest>();
    app.search_tx = search_tx;
    let search_result_tx = tx.clone();
    std::thread::spawn(move || {
        while let Ok(mut req) = search_rx.recv() {
            while let Ok(newer) = search_rx.try_recv() {
                req = newer;
            }
            let results: Vec<std::path::PathBuf> = req
                .corpus
                .search(&req.query)
                .into_iter()
                .map(|r| r.path)
                .collect();
            if search_result_tx
                .send(AppEvent::SearchResults {
                    generation: req.generation,
                    results,
                })
                .is_err()
            {
                break;
            }
        }
    });

    // One `(reviewed, HEAD)` memo for the whole session, shared by both
    // staleness workers below (STORY-276). Loaded here rather than per request:
    // a memo per request pays a JSON read on every cursor move, and a memo per
    // worker writes the whole file back from two owners, so whichever wrote
    // second would discard what the other learned. Flushed by each worker after
    // its pass, which is a no-op unless that pass learned something.
    let staleness_cache = Arc::new(crate::engine::staleness_cache::StalenessCache::load(
        app.store.root(),
    ));

    // Background staleness worker (STORY-275): `compute` shells out to
    // `git diff`, which on the render path stalls every cursor move. Same shape
    // as the search worker above -- an owned request, drained to the newest
    // before computing, results carrying their generation -- with its own
    // `GitCli`, because `App.git` is a `Box<dyn GitRefOps>` that cannot cross a
    // thread boundary.
    let (staleness_tx, staleness_rx) =
        crossbeam_channel::unbounded::<crate::tui::state::StalenessRequest>();
    app.staleness_tx = staleness_tx;
    let staleness_result_tx = tx.clone();
    let badge_cache = Arc::clone(&staleness_cache);
    std::thread::spawn(move || {
        let git = crate::engine::git_ref::GitCli;
        while let Ok(mut req) = staleness_rx.recv() {
            while let Ok(newer) = staleness_rx.try_recv() {
                req = newer;
            }
            let staleness = crate::engine::staleness::compute(
                &req.governs_root,
                req.terms,
                &req.doc,
                &git,
                &badge_cache,
            );
            badge_cache.flush();
            if staleness_result_tx
                .send(AppEvent::StalenessComputed {
                    generation: req.generation,
                    staleness,
                })
                .is_err()
            {
                break;
            }
        }
    });

    // Background `stale` and hook findings worker (STORY-276): the validation panel's
    // share of the same rule. `refresh_validation` gates it out of the
    // synchronous pass, so this thread is what answers it -- one pass per event
    // that can change what validation says, drained to the newest, results
    // carrying their generation, exactly as the two workers above.
    let (background_findings_tx, background_findings_rx) =
        crossbeam_channel::unbounded::<crate::tui::state::BackgroundFindingsRequest>();
    app.background_findings_tx = background_findings_tx;
    let background_findings_result_tx = tx.clone();
    std::thread::spawn(move || {
        let git = crate::engine::git_ref::GitCli;
        while let Ok(mut req) = background_findings_rx.recv() {
            while let Ok(newer) = background_findings_rx.try_recv() {
                req = newer;
            }
            let (result, hook_findings) = req.compute(&git, &staleness_cache);
            if background_findings_result_tx
                .send(AppEvent::BackgroundFindingsComputed {
                    generation: req.generation,
                    result,
                    hook_findings,
                })
                .is_err()
            {
                break;
            }
        }
    });

    let shared_gh_store: Option<Arc<Mutex<GithubIssuesStore>>> =
        if crate::tui::has_pollable_types(&config) {
            let gh_config = config.documents.github.as_ref();
            let repo = gh_config.and_then(|g| g.repo.clone());
            repo.map(|repo| {
                let root = app.store.root();
                Arc::new(Mutex::new(GithubIssuesStore {
                    client: Box::new(GhCli::new()),
                    root: root.to_path_buf(),
                    repo,
                    config: config.clone(),
                    issue_map: IssueMap::load(root)
                        .unwrap_or_else(|_| serde_json::from_str("{}").unwrap()),
                    issue_cache: IssueCache::new(root),
                }))
            })
        } else {
            None
        };

    let cache_ttl = config
        .documents
        .github
        .as_ref()
        .map(|g| g.cache_ttl)
        .unwrap_or(60);
    // Schedule polling whenever the project has any pollable type, independent of
    // whether a github store was built: a clickup-only project has no github repo
    // (shared_gh_store == None) but must still poll to refresh its task cache.
    let mut next_poll = if crate::tui::has_pollable_types(&config) {
        Some(Instant::now())
    } else {
        None
    };
    let refresh_in_flight = Arc::new(AtomicBool::new(false));

    let root = app.store.root().to_path_buf();
    let fs_tx = tx.clone();
    let mut _watcher = notify::recommended_watcher(move |res: notify::Result<notify::Event>| {
        if let Ok(event) = res {
            let _ = fs_tx.send(AppEvent::FileChange(event));
        }
    })?;
    // Route startup through the same helper reload uses, so `.lazyspec.toml` is
    // watched from startup (AC5) and both paths share one watch-set source.
    rewatch(&mut _watcher, &root, &config, &tx)?;

    // Dedicated terminal input thread: sends key events through the unified channel.
    // The mutex enforces single-reader ownership of stdin: the main thread acquires it
    // before disabling raw mode for an external editor / subprocess, guaranteeing that
    // no concurrent crossterm poll consumes bytes meant for the child process.
    let stdin_lock = Arc::new(Mutex::new(()));
    let term_tx = tx.clone();
    let thread_stdin_lock = stdin_lock.clone();
    std::thread::spawn(move || loop {
        // The lock guards `()`: a poisoned mutex carries no corrupt state, so
        // recover the guard rather than panicking and silently killing input.
        let _guard = thread_stdin_lock
            .lock()
            .unwrap_or_else(PoisonError::into_inner);
        if let Ok(true) = crossterm::event::poll(Duration::from_millis(50)) {
            if let Ok(Event::Key(key)) = crossterm::event::read() {
                if key.kind == KeyEventKind::Press {
                    perf_log::log(&format!("input_thread: read key {:?}", key.code));
                    let _ = term_tx.send(AppEvent::Terminal(key));
                    perf_log::log("input_thread: sent to channel");
                }
            }
        }
        drop(_guard);
        std::thread::yield_now();
    });

    let mut loop_count: u64 = 0;
    let anim_start = Instant::now();
    loop {
        let loop_start = Instant::now();

        let t = Instant::now();
        // Spinner cadence: wall-clock seconds, not loop count. The render loop
        // wakes tens of times/sec for input; binding frame_idx to that spun the
        // spinner far too fast. One frame per second.
        app.frame_idx = anim_start.elapsed().as_secs();
        app.refresh_in_flight = refresh_in_flight.load(Ordering::Relaxed);
        terminal.draw(|f| views::draw(f, &mut app, &config))?;
        perf_log::log_duration("draw", t);

        let t = Instant::now();
        app.request_expansion(&tx);
        app.request_staleness(&config);

        if let Some(meta) = app.selected_doc_meta() {
            if let Some(body) = app.expanded_body_cache.get(&meta.path) {
                let body_hash = crate::engine::cache::DiskCache::body_hash(body);
                let blocks = match &app.diagram_blocks_cache {
                    Some((p, h, b)) if p == &meta.path && *h == body_hash => b.clone(),
                    _ => {
                        let b = content::diagram::extract_diagram_blocks(body);
                        app.diagram_blocks_cache = Some((meta.path.clone(), body_hash, b.clone()));
                        b
                    }
                };
                for block in &blocks {
                    app.request_diagram_render(block, &tx);
                }
            }
        }
        perf_log::log_duration("between_frames", t);

        let t = Instant::now();
        match rx.recv_timeout(Duration::from_millis(16)) {
            Ok(event) => {
                perf_log::log_duration("recv_wait", t);
                let t2 = Instant::now();
                let mut event_count = 1u32;
                let mut needs_validation = handle_app_event(&mut app, event, &root, &config);
                while let Ok(event) = rx.try_recv() {
                    event_count += 1;
                    needs_validation |= handle_app_event(&mut app, event, &root, &config);
                }
                if needs_validation {
                    app.refresh_validation(&config);
                }
                perf_log::log_duration(&format!("handle_events({})", event_count), t2);
            }
            Err(_) => {
                perf_log::log_duration("recv_timeout", t);
            }
        }

        if let Some(deadline) = app.create_form.dismiss_at {
            if Instant::now() >= deadline {
                app.close_create_form();
            }
        }

        if app.gh_issue_map_stale {
            match shared_gh_store {
                Some(ref shared_store) => {
                    if try_refresh_issue_map(shared_store, &root) {
                        app.gh_issue_map_stale = false;
                    }
                }
                None => app.gh_issue_map_stale = false,
            }
        }

        if let Some(deadline) = next_poll {
            if Instant::now() >= deadline
                && poll_spawn_ready(
                    refresh_in_flight.load(Ordering::Relaxed),
                    app.push_in_flight.load(Ordering::Relaxed),
                )
            {
                // Always advance the deadline, even when there is no work this
                // poll, so the trigger keeps firing for later refreshes.
                next_poll = Some(Instant::now() + Duration::from_secs(cache_ttl));
                // Spawn ONE poll thread whenever there is ANY work: a github store
                // to refresh, or at least one clickup-tasks or git type. A project
                // with none skips the spawn and just rides the advanced deadline
                // above.
                let has_clickup_types = config
                    .documents
                    .types
                    .iter()
                    .any(|t| t.store == StoreBackend::ClickupTasks);
                let has_git_types = config
                    .documents
                    .types
                    .iter()
                    .any(|t| t.store == StoreBackend::Git);
                if shared_gh_store.is_some() || has_clickup_types || has_git_types {
                    refresh_in_flight.store(true, Ordering::Relaxed);
                    let poll_tx = tx.clone();
                    let poll_root = root.clone();
                    let poll_config = config.clone();
                    let poll_flag = refresh_in_flight.clone();
                    let poll_store = shared_gh_store.clone();
                    std::thread::spawn(move || {
                        // Real clients/tokens, injected into the engine seam
                        // (DICTUM-003) and reused across every type this poll
                        // refreshes. The ClickUp token is loaded only when a
                        // clickup-tasks type exists, so a github-only project
                        // never touches the credential store.
                        let gh = GhCli::new();
                        let git_ops = GitCli;
                        let clickup = crate::engine::clickup::ClickupHttpClient::new();
                        let clickup_token = if has_clickup_types {
                            LayeredCredentialStore::global()
                                .load_clickup_token()
                                .ok()
                                .flatten()
                        } else {
                            None
                        };

                        let warnings = poll_sync(
                            &poll_root,
                            &poll_config,
                            poll_store.as_ref(),
                            &gh,
                            &git_ops,
                            &clickup,
                            clickup_token.as_ref().map(|t| t.expose()),
                        );

                        poll_flag.store(false, Ordering::Relaxed);
                        let _ = poll_tx.send(AppEvent::CacheRefresh { warnings });
                    });
                }
            }
        }

        loop_count += 1;
        if perf_log::enabled() && loop_count.is_multiple_of(60) {
            perf_log::log(&format!("--- loop #{} ---", loop_count));
        }
        perf_log::log_duration("loop_total", loop_start);

        if let Some(path) = app.editor_request.take() {
            let _stdin_guard = stdin_lock.lock().unwrap_or_else(PoisonError::into_inner);
            while rx.try_recv().is_ok() {}
            run_editor(&mut terminal, &path)?;
            drain_stdin();
            while rx.try_recv().is_ok() {}
            drop(_stdin_guard);
            let root = app.store.root().to_path_buf();
            if let Ok(relative) = path.strip_prefix(&root) {
                let _ = app.store.reload_file(&root, relative, &*app.fs);
                let cache_key = app.store.bundle_root(relative);
                app.invalidate_expansion(&cache_key);
                // STORY-294 AC3/AC4: `e` on a part row edits the part's own
                // file, which caches its own preview -- invalidate that too,
                // not just the parent's concatenated one.
                if cache_key != relative {
                    app.invalidate_expansion(relative);
                }
                if let Some(ref shared_store) = shared_gh_store {
                    let push_root = root.clone();
                    let push_relative = relative.to_path_buf();
                    let push_config = config.clone();
                    let push_tx = tx.clone();
                    let push_flag = app.gh_push_in_flight.clone();
                    let push_store = Arc::clone(shared_store);
                    push_flag.store(true, Ordering::Relaxed);
                    std::thread::spawn(move || {
                        let result =
                            try_push_gh_edit(&push_root, &push_relative, &push_config, &push_store);
                        push_flag.store(false, Ordering::Relaxed);
                        let _ = push_tx.send(AppEvent::GhPushResult(result));
                    });
                }
                {
                    let push_root = root.clone();
                    let push_relative = relative.to_path_buf();
                    let push_config = config.clone();
                    let push_tx = tx.clone();
                    std::thread::spawn(move || {
                        let result =
                            try_push_git_ref_edit(&push_root, &push_relative, &push_config);
                        if let Err(msg) = result {
                            let _ = push_tx.send(AppEvent::GhPushResult(Err(msg)));
                        }
                    });
                }
                {
                    let push_root = root.clone();
                    let push_relative = relative.to_path_buf();
                    let push_config = config.clone();
                    let push_tx = tx.clone();
                    std::thread::spawn(move || {
                        let result = try_push_git_edit(&push_root, &push_relative, &push_config);
                        if let Some(event) = git_edit_event(result) {
                            let _ = push_tx.send(event);
                        }
                    });
                }
                {
                    let push_root = root.clone();
                    let push_relative = relative.to_path_buf();
                    let push_config = config.clone();
                    let push_tx = tx.clone();
                    std::thread::spawn(move || {
                        let result =
                            try_push_clickup_edit(&push_root, &push_relative, &push_config);
                        if let Err(msg) = result {
                            let _ = push_tx.send(AppEvent::GhPushResult(Err(msg)));
                        }
                    });
                }
            }
            app.refresh_validation(&config);
        }

        if let Some(req) = app.open_request.take() {
            match req {
                crate::tui::state::OpenRequest::Browser(url) => {
                    // Detached: no terminal suspend/resume for a browser hand-off.
                    let opener = if cfg!(target_os = "macos") {
                        "open"
                    } else {
                        "xdg-open"
                    };
                    if let Err(e) = Command::new(opener).arg(&url).spawn() {
                        app.open_message =
                            Some(format!("failed to launch browser via '{opener}': {e}"));
                    }
                }
                crate::tui::state::OpenRequest::Viewer { command, path } => {
                    let _stdin_guard = stdin_lock.lock().unwrap_or_else(PoisonError::into_inner);
                    while rx.try_recv().is_ok() {}
                    run_viewer(&mut terminal, &command, &path)?;
                    drain_stdin();
                    while rx.try_recv().is_ok() {}
                    drop(_stdin_guard);
                }
            }
        }

        if app.fix_request {
            app.fix_request = false;
            let root = app.store.root().to_path_buf();
            let paths: Vec<String> = app
                .store
                .parse_errors()
                .iter()
                .map(|e| e.path.to_string_lossy().to_string())
                .collect();
            let fs = crate::engine::fs::RealFileSystem;
            let fixes = crate::engine::ops::fix::plan_field_and_conflict_fixes(
                &root, &app.store, &config, &paths, false, &fs,
            );
            // A rejected push rolled the clone back, so the plan's `written`
            // entries are no longer true; the error replaces them (DICTUM-006).
            let commit = fixes.written_paths().try_for_each(|path| {
                crate::engine::git_store::commit_if_git_backed_outcome(
                    &root,
                    &config,
                    Path::new(path),
                    &GitCli,
                    "fix",
                )
                .map(|_| ())
            });
            let output = match commit {
                Ok(()) => format_fix_output(&fixes),
                Err(e) => format!("error: {e:#}"),
            };
            app.store = Store::load(&root, &config)?;
            app.refresh_validation(&config);
            app.recompute_unpushed_count(&config);
            app.fix_result = if output.is_empty() {
                None
            } else {
                Some(output)
            };
            app.warnings_selected = 0;
        }

        if app.push_request {
            match push_spawn_decision(
                refresh_in_flight.load(Ordering::Relaxed),
                app.push_in_flight.load(Ordering::Relaxed),
            ) {
                // A poll's `rebase_onto_remote` (BUG-032) touches the same
                // clone a push commits/pushes to; leave `push_request` set
                // rather than racing it -- this same check runs again next
                // iteration, and fires once the poll clears.
                PushSpawnDecision::DeferToRefresh => {}
                // Already running (double-press): the in-flight push will
                // refresh the count when it lands, so a second run is
                // redundant, not just wasted work -- two concurrent rebases
                // in the same clone race.
                PushSpawnDecision::AlreadyRunning => {
                    app.push_request = false;
                }
                PushSpawnDecision::Spawn => {
                    app.push_request = false;
                    app.push_in_flight.store(true, Ordering::Relaxed);
                    let push_root = root.clone();
                    let push_config = config.clone();
                    let push_tx = tx.clone();
                    let push_flag = app.push_in_flight.clone();
                    std::thread::spawn(move || {
                        // Cleared here even on an unwind out of `push::run`,
                        // so a panicked push cannot wedge `P` forever.
                        let _clear = ClearOnDrop(push_flag);
                        let ops = GitCli;
                        let results = crate::engine::ops::push::run(&push_root, &push_config, &ops);
                        let _ = push_tx.send(AppEvent::PushResult(results));
                    });
                }
            }
        }

        if app.config_reload_request {
            app.config_reload_request = false;
            // TODO(slice-3): gate on dirty buffer; prompt keep/discard when edits unsaved.
            // There is no dirty edit buffer this iteration, so the buffer is always
            // clean -> honor the reload unconditionally (AC6).
            //
            // AC8: a failed reload must not kill the session. `reload_session`
            // mutates nothing on Err, so swallow it here and keep looping; the
            // previous Config/Store/watch set remain in effect.
            if let Err(e) = reload_session(&mut app, &mut config, &mut _watcher, &root, &tx) {
                perf_log::log(&format!("config reload failed: {e}"));
            }
        }

        if app.should_quit {
            break;
        }
    }

    disable_raw_mode()?;
    execute!(terminal.backend_mut(), LeaveAlternateScreen)?;
    terminal.show_cursor()?;

    Ok(())
}
```

The `run` function is the TUI entrypoint. It enables raw mode, enters the alternate screen, and constructs a ratatui `Terminal` backed by crossterm. An `App` is created with an initial halfblocks `Picker` (a cheap fallback that does not require terminal queries), then validation is run against the loaded store.

**src/tui/state/app.rs** @ `ad44f28` (App)
```rust
pub struct App {
    pub fs: Box<dyn FileSystem>,
    /// The git seam every App-owned engine call reads through. Defaulted to the
    /// real CLI in `new` rather than taken as a parameter, so a test that needs
    /// determinism swaps the field (DICTUM-002/003: injected here in the TUI
    /// layer, never constructed in the engine).
    pub git: Box<dyn GitRefOps>,
    pub store: Store,
    pub selected_type: usize,
    pub selected_doc: usize,
    pub doc_types: Vec<DocType>,
    /// Graph-view pivot anchor: the whole-store forest, a type, or a tag. The
    /// TUI only selects the anchor; the re-rooting lives in `resolve_forest` /
    /// `resolve_forest_by_tag` (engine).
    pub graph_anchor: GraphAnchor,
    /// Active graph-view sibling sort column id (ITERATION-209): `path` (topo
    /// identity), `status`, or a declared attribute name. Seeded from
    /// `tui.graph.sort`. Cycled by `o`; presentation-only and sibling-scoped.
    pub graph_sort_col: String,
    /// Whether the active graph sort is reversed (toggled by `O`). Missing
    /// attribute values still sort last regardless.
    pub graph_sort_rev: bool,
    pub should_quit: bool,
    pub fullscreen_doc: bool,
    pub scroll_offset: u16,
    pub search_mode: bool,
    pub search_query: String,
    pub search_results: Vec<std::path::PathBuf>,
    pub search_selected: usize,
    /// True while a search request is in flight on the worker; the overlay
    /// renders a spinner until the matching-generation results land.
    pub search_pending: bool,
    /// Monotonic id stamped onto each dispatched search; results carrying an
    /// older generation are dropped so a slow search never overwrites a newer
    /// query's results.
    pub search_generation: u64,
    /// Sender to the background search worker (BUG-011). Like `event_tx`, a
    /// throwaway channel at construction; the event loop rebinds it when it
    /// spawns the worker, so state code just sends and ignores errors.
    pub search_tx: crossbeam_channel::Sender<SearchRequest>,
    /// The selected document's band once the worker answers (RFC-069 Decision
    /// 6). One slot for one selection, not a cache: it is cleared the moment
    /// [`App::request_staleness`] sees a new key, so a band can never be shown
    /// against a document it was not computed for.
    pub staleness: Option<Staleness>,
    /// Monotonic id stamped onto each dispatched computation; a result carrying
    /// an older generation is dropped, so a git subprocess that outlives its
    /// selection cannot repaint the badge.
    pub staleness_generation: u64,
    /// The `(path, reviewed)` the current slot belongs to, and the dedupe key
    /// that keeps a re-render from re-dispatching. `reviewed` is in the key
    /// because a TUI status change stamps it in place (STORY-274): keyed on
    /// path alone, the pre-stamp band would sit on screen until the cursor left
    /// the document and came back.
    pub staleness_key: Option<(PathBuf, Option<String>)>,
    /// Sender to the background staleness worker, rebound by the event loop
    /// exactly as `search_tx` is.
    pub staleness_tx: crossbeam_channel::Sender<StalenessRequest>,
    /// The last `stale` findings the background worker answered with
    /// (STORY-276), folded into the validation panel by
    /// [`App::fold_validation`] the way the gh fetch warnings beside them are.
    /// Unlike `staleness`, this one is a cache: it holds the previous answer
    /// while the next is being computed, so the panel does not flicker.
    pub background_findings: crate::engine::validation::ValidationResult,
    /// The `validate` hooks' findings from the last worker pass. The quick
    /// refresh folds these in and touches no hook, so the render path does no
    /// hook I/O (STORY-295 AC6).
    pub hook_findings: crate::engine::validation::ValidationResult,
    /// Monotonic id stamped onto each dispatched findings pass; an older
    /// result is dropped, so a slow pass cannot overwrite a newer one.
    pub background_findings_generation: u64,
    pub background_findings_tx: crossbeam_channel::Sender<BackgroundFindingsRequest>,
    /// Cloned into each findings request for the worker, and used directly by
    /// the status picker's transitions. `--no-hooks` lands here.
    pub hook_env: crate::engine::hooks::HookEnv,
    pub show_help: bool,
    pub help_scroll: u16,
    /// Maximum legal `help_scroll` for the current help content + viewport,
    /// written by `draw_help_overlay` each frame (render-feeds-state, like
    /// `doc_list_height`/`fullscreen_height`). 0 when the content fits.
    pub help_max_scroll: u16,
    pub preview_tab: PreviewTab,
    pub selected_relation: usize,
    pub create_form: CreateForm,
    pub delete_confirm: DeleteConfirm,
    pub status_picker: StatusPicker,
    pub link_editor: LinkEditor,
    pub provenance_editor: ProvenanceEditor,
    pub view_mode: ViewMode,
    pub graph_nodes: Vec<GraphNode>,
    pub graph_selected: usize,
    /// Top row of the graph viewport and its visible height, mirroring
    /// `doc_list_offset`/`doc_list_height` so the graph table scrolls with the
    /// same scrolloff padding via [`clamp_viewport_offset`]. `graph_list_height`
    /// is render-fed each frame by `draw_graph`.
    pub graph_offset: usize,
    pub graph_list_height: usize,
    pub editor_request: Option<PathBuf>,
    pub open_request: Option<OpenRequest>,
    pub open_message: Option<String>,
    pub filter_focused: FilterField,
    pub filter_status: Option<Status>,
    pub filter_tag: Option<String>,
    pub available_tags: Vec<String>,
    /// The union of every configured type's lifecycle states, in first-seen
    /// order. Drives the status filter cycle so custom DAGs are reachable.
    pub available_statuses: Vec<String>,
    pub type_icons: HashMap<String, String>,
    pub type_plurals: HashMap<String, String>,
    /// Declared part stems in template order, per type whose template is a
    /// directory (RFC-074), keyed by type name. Refreshed in `apply_config`
    /// from the real config -- never from `settings_buffer`, which can hold
    /// unsaved edits -- so `build_doc_tree`'s bundle rows (STORY-294) always
    /// reflect what is on disk, not a pending settings edit.
    pub bundle_part_order: HashMap<String, Vec<String>>,
    pub expanded_parents: HashSet<PathBuf>,
    pub wrap_mode: bool,
    pub doc_tree: Vec<DocListNode>,
    pub show_warnings: bool,
    pub warnings_selected: usize,
    pub validation_errors: Vec<String>,
    pub validation_warnings: Vec<String>,
    pub status_bar_warnings: Vec<String>,
    pub gh_fetch_warnings: Vec<String>,
    pub fix_request: bool,
    pub config_reload_request: bool,
    pub fix_result: Option<String>,
    pub doc_list_offset: usize,
    pub doc_list_height: usize,
    pub fullscreen_height: usize,
    pub expanded_body_cache: HashMap<PathBuf, String>,
    /// Documents whose cached body is out of date but still on screen (BUG-031).
    /// The preview falls back to an empty body on a cache miss, so invalidation
    /// marks a path here rather than dropping its entry; `request_expansion`
    /// re-dispatches and `ExpansionResult` overwrites in place.
    pub expansion_stale: HashSet<PathBuf>,
    pub expansion_in_flight: Option<PathBuf>,
    pub event_tx: crossbeam_channel::Sender<AppEvent>,
    pub expansion_cancel: Option<Arc<AtomicBool>>,
    pub disk_cache: DiskCache,
    pub terminal_image_protocol: crate::tui::infra::terminal_caps::TerminalImageProtocol,
    pub tool_availability: crate::tui::content::diagram::ToolAvailability,
    pub diagram_cache: crate::tui::content::diagram::DiagramCache,
    pub picker: ratatui_image::picker::Picker,
    pub image_states: HashMap<u64, ratatui_image::protocol::StatefulProtocol>,
    pub image_dimensions_cache: HashMap<PathBuf, (u32, u32)>,
    pub ascii_diagrams: bool,
    pub diagram_blocks_cache: Option<(
        PathBuf,
        u64,
        Vec<crate::tui::content::diagram::DiagramBlock>,
    )>,
    pub filtered_docs_cache: Option<Vec<PathBuf>>,
    pub git_branch: Option<String>,
    pub git_status_cache: GitStatusCache,
    pub gh_conflict_message: Option<String>,
    pub gh_push_in_flight: Arc<AtomicBool>,
    /// Mirror of the event loop's local `refresh_in_flight` atomic, refreshed
    /// each frame so the header sync face can reflect an in-flight poll.
    pub refresh_in_flight: bool,
    /// Every existing shared git clone's `unpushed` commit count, summed
    /// (BUG-032 AC7). Read-only from the render path -- `recompute_unpushed_count`
    /// is the only writer, called after a local git write, a `push`, or a poll
    /// that rebased a clone, never from `draw`.
    pub unpushed_count: usize,
    /// True while the manual `push` keybind's background push is running
    /// (BUG-032 AC7), so the header can show a loading spinner in its place.
    /// Distinct from `gh_push_in_flight`, which tracks the editor's
    /// push-on-save for `github-issues`.
    pub push_in_flight: Arc<AtomicBool>,
    /// Set by the `push` keybind; the run loop drains it and spawns the
    /// background push (BUG-032 AC7), mirroring `fix_request`/
    /// `config_reload_request`.
    pub push_request: bool,
    pub last_sync: Option<Instant>,
    pub gh_issue_map_stale: bool,
    pub status_bar_enabled: bool,
    pub status_bar_components: StatusBarComponents,
    /// Link-editor keywords (relationship names + inverses), derived from the
    /// config `[[relationships]]` registry at construction. The link editor
    /// cycles `rel_type_index` over this list.
    pub rel_types: Vec<String>,
    pub settings_category: usize,
    pub settings_entry: usize,
    pub settings_drill: Option<usize>,
    /// Field cursor within the current settings field-view (0-based). Reset to 0
    /// on category change. Unused by entry-list views (those track `settings_entry`).
    pub settings_field: usize,
    /// The in-memory edit buffer the settings view renders from, so future edits
    /// show immediately. Seeded from the session config; while clean it tracks
    /// config reloads (see `apply_config`).
    pub settings_buffer: Config,
    pub settings_dirty: bool,
    pub settings_editing: bool,
    pub settings_edit_input: String,
    pub settings_edit_error: Option<String>,
    pub settings_footer_error: Option<String>,
    /// The save/discard/cancel prompt shown when quitting Settings with unsaved
    /// buffer edits (AC10).
    pub settings_quit_prompt: SettingsQuitPrompt,
    /// A pending dependency-scaffold offer raised by `settings_cycle_enum` when a
    /// just-cycled enum value (numbering = sqids/reserved, store = github-issues)
    /// auto-inserts its required config section. When the section carries a
    /// required-but-empty field (only the sqids salt), the offer prompts a jump to
    /// fill it; any non-accept key dismisses it (the buffer-state flag persists).
    pub settings_scaffold_offer: Option<ScaffoldResult>,
    /// The confirm prompt for removing a settings collection entry from the
    /// buffer. Removal is buffer-only and happens only on confirm (no disk).
    pub settings_delete_confirm: SettingsDeleteConfirm,
    /// The confirm prompt raised before a save that orphans existing documents by
    /// altering a load-bearing `[[types]]` field (`dir`/`prefix`/`store`) on a type
    /// with docs on disk (RFC-023 slice 6). When active, the save is paused: nothing
    /// is written until the user confirms.
    pub settings_impact_confirm: SettingsImpactConfirm,
    /// The spec-path key prompt for seeding a new certification override. The key
    /// is entered before the override is inserted into the buffer.
    pub override_key_prompt: OverrideKeyPrompt,
    /// The two-pane Selected/Available picker, active while a `statusbar` zone
    /// row is being reordered (RFC-023 slice 7) or an edge's `from`/`to` target
    /// set is being chosen (STORY-260 AC3). `Some` routes keys to the picker
    /// instead of the field list; commit writes the chosen members back into
    /// `settings_buffer`.
    pub settings_set_picker: Option<SetPicker>,
    /// The enum variant-picker overlay, active while an enum field (numbering,
    /// store, or reserved format) is being edited via `Enter`. `Some` routes keys
    /// to the picker; selecting writes the chosen variant back into
    /// `settings_buffer` (RFC-023 / STORY-144).
    pub settings_variant_picker: Option<SettingsVariantPicker>,
    /// Free-running render-loop counter, set each frame before `terminal.draw`.
    /// Drives spinner animation phase; shared with the header sync/push face.
    pub frame_idx: u64,
}
```

After `App` construction, `run` creates the unbounded crossbeam channel and stores the sender on `app.event_tx`, making it available for background work spawned later (expansion workers, diagram renderers, async document creation).

## Threading Model

Three persistent threads exist for the lifetime of the application, plus a one-shot probe thread that exits after sending a single event.

### Main Thread

The main thread owns the `App` struct, the ratatui `Terminal`, and the crossbeam receiver. Each iteration of the main loop performs: draw, request background expansion and diagram renders, then `recv_timeout` on the channel for 16ms. When events arrive, it drains them all via `try_recv` before proceeding to post-loop checks (editor launch, fix request, quit).

**src/tui/infra/event_loop.rs** @ `ad44f28` (handle_app_event)
```rust
fn handle_app_event(app: &mut App, event: AppEvent, root: &Path, config: &Config) -> bool {
    let mut needs_validation = false;
    match event {
        AppEvent::Terminal(key) => {
            app.handle_key(key.code, key.modifiers, root, config);
        }
        AppEvent::FileChange(event) => match event.kind {
            EventKind::Create(_) | EventKind::Modify(_) | EventKind::Remove(_) => {
                let mut has_non_md = false;
                let config_path = root.join(".lazyspec.toml");
                // STORY-284 AC12: under `extends`, the shared project's
                // `.lazyspec.toml` also requests a reload -- `Config::load`
                // re-resolves `extends` on that reload, so new extended types
                // land.
                let extended_config_path = config
                    .extends
                    .as_ref()
                    .map(|e| Extends::config_path(&e.root));
                for path in &event.paths {
                    // BUG-031: `atomic_write` renames from an extensionless
                    // `.tmpXXXXXX` beside its target, so one document write
                    // delivers three events that look like "some unknown
                    // non-md file changed". Acting on them cleared every
                    // cached body and wiped the on-disk expansion cache.
                    if is_atomic_write_temp(path) {
                        continue;
                    }
                    if path.extension().and_then(|e| e.to_str()) == Some("md") {
                        // A doc under the extended root is outside `root`, so
                        // `strip_prefix` fails; STORY-283 made external doc
                        // paths absolute in `meta.path`, so fall back to the
                        // absolute path as the cache/store key.
                        let key = path.strip_prefix(root).unwrap_or(path);
                        let _ = app.store.reload_file(root, key, &*app.fs);
                        // The concatenated preview lives under the index's own
                        // path (STORY-291 AC6/AC8); a part's own path also
                        // caches its standalone preview now that a part row
                        // can be selected on its own (STORY-294 AC3) -- both
                        // need invalidating on a change to either file.
                        let cache_key = app.store.bundle_root(key);
                        app.invalidate_expansion(&cache_key);
                        if cache_key != key {
                            app.invalidate_expansion(key);
                        }
                    } else {
                        has_non_md = true;
                        // The root `.lazyspec.toml` (or the extended project's,
                        // under `extends`) changed externally (e.g. a `git
                        // pull`). Request a full session reload; the `run`
                        // loop drains this flag and calls `reload_session`.
                        // `handle_app_event` only holds `&Config` and no
                        // `&mut watcher`, so it cannot reload directly.
                        if path == &config_path || Some(path) == extended_config_path.as_ref() {
                            app.config_reload_request = true;
                        }
                    }
                }
                if has_non_md {
                    app.invalidate_all_expansions();
                }
                needs_validation = true;
                app.git_status_cache.invalidate();
            }
            _ => {}
        },
        AppEvent::ExpansionResult {
            path,
            body,
            body_hash,
        } => {
            if app.expansion_in_flight.as_ref() == Some(&path) {
                app.expansion_in_flight = None;
            }
            app.disk_cache.write(&path, body_hash, &body);
            app.expanded_body_cache.insert(path, body);
        }
        AppEvent::DiagramRendered { source_hash, entry } => {
            app.diagram_cache.insert(source_hash, entry);
        }
        AppEvent::CacheRefresh { warnings } => {
            let root = app.store.root().to_path_buf();
            if let Ok(refreshed) = Store::load(&root, config) {
                app.store = refreshed;
            }
            app.last_sync = Some(Instant::now());
            app.gh_fetch_warnings = warnings;
            app.filtered_docs_cache = None;
            app.refresh_validation(config);
            // The poll rebases every `git`/`git-ref` clone it fetches (BUG-032
            // AC5), which changes how far ahead of the remote each is.
            app.recompute_unpushed_count(config);
        }
        AppEvent::GhPushResult(result) => {
            // Owned and cleared by the `github-issues` spawn itself before it
            // sends this event -- never cleared here, so a `git`/`git-ref`/
            // `clickup` thread's error (the other three senders) cannot flip
            // a still-running `github-issues` push's flag false out from
            // under it.
            match result {
                Ok(()) => {
                    let root = app.store.root().to_path_buf();
                    if let Ok(refreshed) = Store::load(&root, config) {
                        app.store = refreshed;
                    }
                    app.filtered_docs_cache = None;
                    app.refresh_validation(config);
                    app.invalidate_all_expansions();
                }
                Err(msg) => {
                    app.gh_conflict_message = Some(msg);
                }
            }
        }
        AppEvent::GitCommitted => {
            // A `git`-store external-edit commit landed (BUG-032 AC2): only
            // the clone's unpushed count changed.
            app.recompute_unpushed_count(config);
        }
        AppEvent::PushResult(results) => {
            app.push_in_flight.store(false, Ordering::Relaxed);
            let root = app.store.root().to_path_buf();
            if let Ok(refreshed) = Store::load(&root, config) {
                app.store = refreshed;
            }
            app.filtered_docs_cache = None;
            app.refresh_validation(config);
            app.recompute_unpushed_count(config);
            let errors: Vec<String> = results
                .iter()
                .filter_map(crate::engine::ops::push::describe_error)
                .collect();
            if !errors.is_empty() {
                app.gh_conflict_message = Some(errors.join("\n\n"));
            }
        }
        AppEvent::SearchResults {
            generation,
            results,
        } => {
            app.apply_search_results(generation, results);
        }
        AppEvent::StalenessComputed {
            generation,
            staleness,
        } => {
            app.apply_staleness(generation, staleness);
        }
        AppEvent::BackgroundFindingsComputed {
            generation,
            result,
            hook_findings,
        } => {
            app.apply_background_findings(generation, result, hook_findings, config);
        }
        AppEvent::CreateStarted => {}
        AppEvent::CreateProgress { message, state } => {
            if app.create_form.active && app.create_form.loading {
                app.create_form.status_message = Some(message);
                app.create_form.state = state;
            }
        }
        AppEvent::CreateComplete { result } => {
            if !app.create_form.active {
                return needs_validation;
            }
            match result {
                Ok(create_result) => {
                    let _ = app.store.reload_file(root, &create_result.path, &*app.fs);
                    app.filtered_docs_cache = None;
                    if let Some(type_idx) = app
                        .doc_types
                        .iter()
                        .position(|t| *t == create_result.doc_type)
                    {
                        app.selected_type = type_idx;
                        app.build_doc_tree();
                        if let Some(doc_idx) = app
                            .doc_tree
                            .iter()
                            .position(|n| n.path == create_result.path)
                        {
                            app.selected_doc = doc_idx;
                        }
                    }
                    app.refresh_validation(config);
                    app.git_status_cache.invalidate();
                    app.gh_issue_map_stale = true;
                    // The reserved-numbering create path commits into a shared
                    // git clone in the background thread above (BUG-032 AC2).
                    app.recompute_unpushed_count(config);
                    // Hold the success face over the updated list for a beat so a
                    // create that finishes instantly still renders it before the
                    // overlay is torn down; the run loop dismisses on this deadline.
                    app.create_form.loading = false;
                    app.create_form.state = crate::spinners::SpinnerState::Success;
                    app.create_form.dismiss_at =
                        Some(std::time::Instant::now() + std::time::Duration::from_millis(600));
                }
                Err(msg) => {
                    app.create_form.loading = false;
                    app.create_form.state = crate::spinners::SpinnerState::Error;
                    app.create_form.error = Some(msg);
                    app.create_form.status_message = None;
                }
            }
        }
    }
    needs_validation
}
```

### Input Thread

A dedicated thread calls `crossterm::event::read()` in a blocking loop and forwards `KeyEvent` values as `AppEvent::Terminal` through the channel. The thread checks an `AtomicBool` (`input_paused`) on each iteration; when the flag is set, it sleeps for 50ms instead of reading, preventing stale keystrokes from accumulating while an external process holds the terminal.

### File Watcher Thread

The `notify` crate spawns its own OS thread internally. `run` creates a `recommended_watcher` (inotify on Linux, kqueue on macOS) and registers each document type directory from the config as a non-recursive watch. The watcher callback sends `AppEvent::FileChange` through the channel.

### Probe Thread

A one-shot thread launched at startup that detects terminal image protocol support and diagram tool availability. It calls `create_picker`, which queries the terminal via `Picker::from_query_stdio` and falls back to halfblocks on failure. The result arrives as `AppEvent::ProbeResult`, which replaces the initial halfblocks picker and populates `terminal_image_protocol` and `tool_availability` on the app.

**src/tui/infra/terminal_caps.rs** @ `ad44f28` (create_picker)
```rust
pub fn create_picker() -> Picker {
    Picker::from_query_stdio().unwrap_or_else(|_| Picker::halfblocks())
}
```

## Channel Architecture

**src/tui/state/app.rs** @ `ad44f28` (AppEvent)
```rust
pub enum AppEvent {
    Terminal(crossterm::event::KeyEvent),
    FileChange(notify::Event),
    ExpansionResult {
        path: PathBuf,
        body: String,
        body_hash: u64,
    },
    DiagramRendered {
        source_hash: u64,
        entry: crate::tui::content::diagram::DiagramCacheEntry,
    },
    CreateStarted,
    CreateProgress {
        message: String,
        state: crate::spinners::SpinnerState,
    },
    CreateComplete {
        result: Result<CreateResult, String>,
    },
    SearchResults {
        generation: u64,
        results: Vec<PathBuf>,
    },
    StalenessComputed {
        generation: u64,
        staleness: Staleness,
    },
    BackgroundFindingsComputed {
        generation: u64,
        result: crate::engine::validation::ValidationResult,
        hook_findings: crate::engine::validation::ValidationResult,
    },
    CacheRefresh {
        warnings: Vec<String>,
    },
    GhPushResult(Result<(), String>),
    /// A `git`-store external-edit save committed to its clone (BUG-032 AC2):
    /// lighter than `GhPushResult(Ok(()))` since only the header's unpushed
    /// count needs a refresh, not a full store reload.
    GitCommitted,
    /// The manual `push` keybind's background push finished (BUG-032 AC7):
    /// one entry per shared git clone `engine::ops::push::run` visited.
    PushResult(Vec<crate::engine::ops::push::CloneResult>),
}
```

All threads communicate through a single unbounded `crossbeam_channel`. The `AppEvent` enum has these variants:

- `Terminal(KeyEvent)` -- keyboard input from the input thread
- `FileChange(notify::Event)` -- filesystem events from the watcher
- `ExpansionResult` -- completed `@ref` expansion from a background worker
- `DiagramRendered` -- rendered diagram image from a background worker
- `ProbeResult` -- terminal capability detection result from the probe thread
- `CreateStarted`, `CreateProgress`, `CreateComplete` -- async document creation lifecycle
- `AgentFinished` -- (behind `agent` feature flag) signals an agent session completed

The main loop calls `recv_timeout(Duration::from_millis(16))` to wait for the first event, then `try_recv` in a loop to drain any additional events that arrived during processing, before proceeding to the next draw cycle.

## Input Pause Protocol

When the main thread needs to hand terminal control to an external process (editor or Claude agent), it follows a specific pause protocol:

**src/tui/infra/event_loop.rs** @ `ad44f28` (run_editor)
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
```

1. Set `input_paused` to `true` on the `AtomicBool`, causing the input thread to spin-sleep instead of reading keys.
2. Drain the channel with `try_recv` to discard any in-flight events.
3. Leave the alternate screen and disable raw mode.
4. Spawn and wait on the external process (`$EDITOR` for editing, `claude --resume` for agent sessions).
5. Re-enable raw mode and re-enter the alternate screen.
6. Drain the channel again to discard stale file-change events that may have arrived.
7. Set `input_paused` to `false`.
8. Reload affected documents and refresh validation.

> [unresolved: src/tui/state/app.rs#resolve_editor]

Editor resolution checks `$EDITOR`, then `$VISUAL`, falling back to `vi`.

## File Watcher and Hot-Reload

The watcher distinguishes between Markdown and non-Markdown file changes. For `.md` files, `store.reload_file` is called for the specific path, and the expansion and disk caches for that path are invalidated. For non-`.md` file changes (source code referenced by `@ref` directives), all expansion caches are cleared because any ref could now be stale. In both cases, `refresh_validation` is called and the git status cache is invalidated.

Watch registration is non-recursive: only the top-level directory for each document type is watched, not subdirectories. Directories that do not exist on disk are silently skipped.

## Terminal Capability Detection

**src/tui/infra/terminal_caps.rs** @ `ad44f28` (TerminalImageProtocol)
```rust
pub enum TerminalImageProtocol {
    Sixel,
    KittyGraphics,
    Iterm2,
    Halfblocks,
    Unsupported,
}
```

The `TerminalImageProtocol` enum represents the detected image rendering capability: `Sixel`, `KittyGraphics`, `Iterm2`, `Halfblocks`, or `Unsupported`. The app starts with a `Halfblocks` picker as a safe default, then replaces it when `ProbeResult` arrives from the probe thread.

`create_picker` calls `Picker::from_query_stdio()`, which writes escape sequences to stdout and reads the terminal's response to determine protocol support. If the query fails (piped output, unsupported terminal), it falls back to `Picker::halfblocks()`. When the probe result arrives, the app also resets its diagram cache and image states, since the rendering protocol may have changed.

## Shutdown

The main loop exits when `app.should_quit` is `true`. Cleanup disables raw mode, leaves the alternate screen, and restores the cursor. There is no explicit thread join; the input thread and watcher thread are detached and terminate when the process exits.

---

## Relations

**Related to**

- 🟢 [[STORY-003|STORY-003-tui-dashboard]] TUI Dashboard
- 🟢 [[STORY-073|STORY-073-tui-async-document-creation]] TUI async document creation

<details><summary>Graph</summary>

```mermaid
graph LR
  SPEC_014["SPEC-014 TUI Lifecycle and Threading"]
  STORY_003["STORY-003 TUI Dashboard"]
  STORY_073["STORY-073 TUI async document creation"]
  SPEC_014 -->|related-to| STORY_003
  SPEC_014 -->|related-to| STORY_073
  style SPEC_014 stroke-width:3px
```

</details>

<sub>Source: [docs/specs/SPEC-014-tui-lifecycle-and-threading.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/specs/SPEC-014-tui-lifecycle-and-threading.md) · mirror, do not edit here</sub>
