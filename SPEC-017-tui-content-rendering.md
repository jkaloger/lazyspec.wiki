# SPEC-017 — TUI Content Rendering

🟡 `draft` · [[spec|Specs]] · 2026-03-25 · jkaloger · edited 2026-09-07
[[#tui|Tag-tui]] [[#rendering|Tag-rendering]] [[#markdown|Tag-markdown]] [[#diagrams|Tag-diagrams]]

> **Implements** [[STORY-057|STORY-057-rendering-integration]] Rendering integration 🟢
>
> **Implements** [[STORY-063|STORY-063-diagram-rendering-pipeline]] Diagram rendering pipeline 🟢
>
> **Implements** [[STORY-067|STORY-067-gfm-extensions-for-markdown-preview]] GFM extensions for markdown preview 🟢

## Summary

The TUI content rendering pipeline transforms document bodies into styled terminal output. Rendering proceeds in distinct stages: GFM extraction, diagram processing, `@ref` expansion, and a two-pass display cycle (paragraph rendering followed by image overlay). The preview panel and fullscreen reader share the same rendering path, differing only in layout and scroll mechanics.

## GFM Extraction and Rendering

Markdown bodies pass through `extract_gfm_segments` before rendering. This function uses `pulldown-cmark` with GFM options enabled (tables, footnotes, strikethrough, task lists) and dispatches events to a set of extractors that implement the `GfmExtractor` trait.

**src/tui/content/gfm/parse.rs** @ `7b2e5ae` (GfmExtractor)
```rust
pub(super) trait GfmExtractor {
    fn try_start(&mut self, event: &Event, range: &std::ops::Range<usize>) -> bool;
    fn feed(&mut self, event: &Event, range: &std::ops::Range<usize>) -> Option<ExtractorResult>;
    fn active(&self) -> bool;
}
```

Three extractors run in priority order: `FootnoteExtractor`, `AdmonitionExtractor`, `TableExtractor`. Each watches the event stream for its start tag and accumulates content until the matching end tag. The `extract_gfm_segments` function iterates the `pulldown-cmark` offset iterator once, feeding each event to the first active extractor. When no extractor is active, it tries to start one. The result is a `Vec<GfmSegment>` where non-extracted byte ranges become `GfmSegment::Markdown` segments and extracted ranges become their respective typed variants.

**src/tui/content/gfm.rs** @ `7b2e5ae` (GfmSegment)
```rust
pub enum GfmSegment {
    Markdown(String),
    Table(GfmTable),
    Admonition { kind: String, body: String },
    Footnote { label: String, body: String },
}
```

Footnotes receive special handling: they are collected separately via `ExtractorResult::FootnoteFinished` and appended at the end of the segment list regardless of their position in source. The `assemble_segments` function sorts extracted ranges by byte offset, fills gaps with `Markdown` segments, and appends footnotes last.

Rendering converts each `GfmSegment` into `Vec<Line>` via `render_gfm_segments`. Plain markdown segments delegate to `tui_markdown::from_str`. Tables render with column alignment (left, center, right), bold headers, and box-drawing separators. Admonitions display an uppercase label colored by kind (Note=blue, Warning=yellow, Tip=green, Important=magenta, Caution=red) followed by body lines prefixed with a colored `▌` gutter. Footnotes are collected across all segments and rendered at the bottom behind a horizontal rule.

**src/tui/content/gfm/render.rs** @ `7b2e5ae` (render_gfm_segments)
```rust
pub fn render_gfm_segments(segments: &[GfmSegment], max_width: u16) -> Vec<Line<'static>> {
    let mut lines: Vec<Line<'static>> = Vec::new();
    let mut collected_footnotes: Vec<(String, String)> = Vec::new();

    for segment in segments {
        match segment {
            GfmSegment::Markdown(text) => {
                let md = tui_markdown::from_str(text);
                for line in md.lines {
                    let owned_spans: Vec<Span<'static>> = line
                        .spans
                        .into_iter()
                        .map(|s| Span::styled(s.content.to_string(), s.style))
                        .collect();
                    lines.push(Line::from(owned_spans).style(line.style));
                }
            }
            GfmSegment::Table(table) => {
                lines.push(Line::default());
                lines.extend(render_table(table, max_width));
                lines.push(Line::default());
            }
            GfmSegment::Admonition { kind, body } => {
                lines.push(Line::default());
                lines.extend(render_admonition(kind, body));
                lines.push(Line::default());
            }
            GfmSegment::Footnote { label, body } => {
                collected_footnotes.push((label.clone(), body.clone()));
            }
        }
    }

    if !collected_footnotes.is_empty() {
        lines.push(Line::default());
        lines.extend(render_footnotes(&collected_footnotes));
    }

    lines
}
```

## Diagram Rendering Pipeline

Fenced code blocks tagged `d2` or `mermaid` are identified by `extract_diagram_blocks`, which scans the body line-by-line. Blocks fenced with four or more backticks are skipped to avoid matching nested examples.

**src/tui/content/diagram.rs** @ `7b2e5ae` (DiagramBlock)
```rust
pub struct DiagramBlock {
    pub language: DiagramLanguage,
    pub source: String,
    pub byte_range: Range<usize>,
}
```

Each detected block carries its `DiagramLanguage`, source text, and byte range within the document body. The `build_preview_segments` function splits the body into `PreviewSegment` variants: `Markdown` for text between diagrams, and `DiagramImage`, `DiagramText`, `DiagramLoading`, or `DiagramError` for diagram blocks depending on cache state and tool availability.

**src/tui/content/diagram.rs** @ `7b2e5ae` (PreviewSegment)
```rust
pub enum PreviewSegment {
    Markdown(String),
    DiagramImage(PathBuf),
    DiagramText(String),
    DiagramLoading,
    DiagramError(String),
}
```

Rendering is asynchronous. `request_diagram_render` checks `DiagramCache` first; if the source hash has no entry, it marks the hash as `Rendering` and spawns a background thread. That thread shells out to the `d2` CLI (at `--scale 2` for PNG mode) or produces ASCII text output when `ascii_diagrams` is true. Results arrive as `AppEvent::DiagramRendered` and are inserted into the in-memory cache.

**src/tui/state/expansion.rs** @ `7b2e5ae` (request_diagram_render)
```rust
pub fn request_diagram_render(
        &mut self,
        block: &crate::tui::content::diagram::DiagramBlock,
        tx: &crossbeam_channel::Sender<AppEvent>,
    ) {
        let hash = crate::tui::content::diagram::source_hash(&block.source);

        if self.diagram_cache.get(hash).is_some() {
            return;
        }

        if !self.tool_availability.is_available(&block.language) {
            return;
        }

        self.diagram_cache.mark_rendering(hash);

        let source = block.source.clone();
        let language = block.language.clone();
        let cache_dir = self.diagram_cache.cache_dir().to_path_buf();
        let tx = tx.clone();
        let ascii = self.ascii_diagrams;

        std::thread::spawn(move || {
            let block = crate::tui::content::diagram::DiagramBlock {
                language,
                source,
                byte_range: 0..0,
            };

            let entry =
                if ascii && block.language == crate::tui::content::diagram::DiagramLanguage::D2 {
                    match crate::tui::content::diagram::render_diagram_text(&block, &cache_dir) {
                        Ok(text) => crate::tui::content::diagram::DiagramCacheEntry::Text(text),
                        Err(err) => {
                            crate::tui::content::diagram::DiagramCacheEntry::Failed(err.to_string())
                        }
                    }
                } else {
                    match crate::tui::content::diagram::render_diagram(&block, &cache_dir) {
                        Ok(path) => crate::tui::content::diagram::DiagramCacheEntry::Image(path),
                        Err(err) => {
                            crate::tui::content::diagram::DiagramCacheEntry::Failed(err.to_string())
                        }
                    }
                };

            let _ = tx.send(AppEvent::DiagramRendered {
                source_hash: hash,
                entry,
            });
        });
    }
```

`DiagramCache` is a `HashMap<u64, DiagramCacheEntry>` keyed by content hash (`DefaultHasher` over the source string). The cache directory lives at `$TMPDIR/lazyspec-diagrams`. Cache invalidation is implicit: changed source text produces a different hash, so the old entry is never looked up again.

**src/tui/content/diagram.rs** @ `7b2e5ae` (DiagramCache)
```rust
pub struct DiagramCache {
    cache_dir: PathBuf,
    entries: HashMap<u64, DiagramCacheEntry>,
}
```

When the CLI tool is missing or the terminal lacks image protocol support, `fallback_hint` injects a bracketed message (e.g. `[d2: install d2 CLI for diagram rendering]`) after the code block in the markdown text. Tool availability is probed once at startup via `ToolAvailability::detect`, which runs `d2 --version`.

## > [unresolved: Expansion] Display

`request_expansion` runs `@ref` directive expansion on a background thread. It reads the document file, extracts the body, and checks whether the body contains any `> [unresolved: `] strings. If none exist, the raw body is sent back immediately with its hash.

**src/tui/state/expansion.rs** @ `7b2e5ae` (request_expansion)
```rust
pub fn request_expansion(&mut self, tx: &crossbeam_channel::Sender<AppEvent>) {
        let Some((cache_key, source)) = self.expansion_source() else {
            return;
        };

        if self.expanded_body_cache.contains_key(&cache_key)
            && !self.expansion_stale.contains(&cache_key)
        {
            return;
        }

        if self.expansion_in_flight.as_ref() == Some(&cache_key) {
            return;
        }
        self.expansion_stale.remove(&cache_key);

        if let Some(cancel) = &self.expansion_cancel {
            cancel.store(true, Ordering::Relaxed);
        }

        let cancel = Arc::new(AtomicBool::new(false));
        self.expansion_cancel = Some(cancel.clone());
        self.expansion_in_flight = Some(cache_key.clone());

        let root = self.store.root().to_path_buf();
        let tx = tx.clone();
        let disk_cache = self.disk_cache.clone();
        std::thread::spawn(move || match source {
            ExpansionSource::Part { part_path } => {
                // A part carries no frontmatter (RFC-074), so there is no
                // body to extract -- the whole file, expanded, is the body.
                let Ok(content) = fs::read_to_string(root.join(&part_path)) else {
                    return;
                };
                let expander = RefExpander::new(root);
                let body = expand_or_plain(&content, &expander, &cancel);
                let body_hash = DiskCache::body_hash(&body);
                let _ = tx.send(AppEvent::ExpansionResult {
                    path: cache_key,
                    body,
                    body_hash,
                });
            }
            ExpansionSource::Doc { parts } => {
                let doc_path = cache_key;
                let full_path = root.join(&doc_path);
                let content = match fs::read_to_string(&full_path) {
                    Ok(c) => c,
                    Err(_) => return,
                };
                let body = match DocMeta::extract_body(&content) {
                    Ok(b) => b,
                    Err(_) => return,
                };

                // RFC-074 AC6: a bundle's parts are expanded the same way as
                // the index body, then concatenated after it under a
                // `## <name>` heading -- the same shape `show --parts`
                // renders. Bypasses the disk cache below, which is keyed on
                // the index body alone.
                if !parts.is_empty() {
                    let expander = RefExpander::new(root.clone());
                    let mut full = expand_or_plain(&body, &expander, &cancel);
                    for part in &parts {
                        let Ok(part_content) = fs::read_to_string(root.join(&part.path)) else {
                            continue;
                        };
                        let part_body = expand_or_plain(&part_content, &expander, &cancel);
                        full.push_str(&format!("\n\n## {}\n\n{}", part.name, part_body));
                    }
                    let body_hash = DiskCache::body_hash(&full);
                    let _ = tx.send(AppEvent::ExpansionResult {
                        path: doc_path,
                        body: full,
                        body_hash,
                    });
                    return;
                }

                if !body.contains("@ref ") {
                    let body_hash = DiskCache::body_hash(&body);
                    let _ = tx.send(AppEvent::ExpansionResult {
                        path: doc_path,
                        body,
                        body_hash,
                    });
                    return;
                }

                let body_hash = DiskCache::body_hash(&body);

                if let Some(cached) = disk_cache.read(&doc_path, body_hash) {
                    let _ = tx.send(AppEvent::ExpansionResult {
                        path: doc_path,
                        body: cached,
                        body_hash,
                    });
                    return;
                }

                let expander = RefExpander::new(root);
                match expander.expand_cancellable(&body, &cancel) {
                    Ok(Some(expanded)) => {
                        let _ = tx.send(AppEvent::ExpansionResult {
                            path: doc_path,
                            body: expanded,
                            body_hash,
                        });
                    }
                    Ok(None) => {}
                    Err(_) => {
                        let _ = tx.send(AppEvent::ExpansionResult {
                            path: doc_path,
                            body,
                            body_hash,
                        });
                    }
                }
            }
        });
    }
```

When refs are present, the function first checks `DiskCache` using a body hash. On a cache miss, it creates a `RefExpander` and calls `expand_cancellable`, which supports cooperative cancellation via an `AtomicBool`. If the user navigates to a different document before expansion completes, the previous cancellation flag is set and a new thread is spawned.

Expanded bodies are stored in `app.expanded_body_cache` keyed by document path. Both the preview panel and fullscreen reader display `[expanding refs...]` as a yellow status indicator while expansion is in flight.

## Two-Pass Preview Rendering

The preview panel (`render_document_preview`) and fullscreen reader (`render_fullscreen_document`) both use a two-pass approach. The first pass calls `render_markdown_segment`, which iterates `PreviewSegment` variants and builds a flat `Vec<Line>`. For `DiagramImage` segments, it inserts blank placeholder lines sized to the image dimensions. The function returns a `SegmentLines` struct containing the lines, image segment metadata (hash, path, height), and the total wrapped height.

**src/tui/views/panels.rs** @ `7b2e5ae` (render_markdown_segment)
```rust
fn render_markdown_segment(
    app: &mut App,
    segments: &[crate::tui::content::diagram::PreviewSegment],
    panel_width: u16,
    panel_height: u16,
    content_width: usize,
) -> SegmentLines {
    let mut lines: Vec<Line<'static>> = Vec::new();
    let mut image_segments: Vec<(u64, std::path::PathBuf, u16)> = Vec::new();
    let mut wrapped_height: usize = 0;

    for segment in segments {
        match segment {
            crate::tui::content::diagram::PreviewSegment::Markdown(text) => {
                let gfm_lines = render_markdown_to_lines(text, panel_width);
                wrapped_height += wrapped_lines_total(&gfm_lines, content_width);
                lines.extend(gfm_lines);
            }
            crate::tui::content::diagram::PreviewSegment::DiagramImage(path) => {
                let hash = crate::tui::content::diagram::source_hash_path(path);
                let img_height = get_image_dimensions_cached(app, path)
                    .map(|(w, h)| calculate_image_height(w, h, panel_width, panel_height))
                    .unwrap_or(12);
                image_segments.push((hash, path.clone(), img_height));
                for _ in 0..img_height {
                    lines.push(Line::from(""));
                }
                wrapped_height += img_height as usize;
            }
            crate::tui::content::diagram::PreviewSegment::DiagramText(text) => {
                for line_str in text.lines() {
                    let display_line = Line::from(Span::raw(format!(" {}", line_str)));
                    wrapped_height += wrapped_line_count(&display_line, content_width);
                    lines.push(display_line);
                }
            }
            crate::tui::content::diagram::PreviewSegment::DiagramLoading => {
                lines.push(Line::from(Span::styled(
                    " [rendering diagram...]",
                    Style::default().fg(Color::Yellow),
                )));
                wrapped_height += 1;
            }
            crate::tui::content::diagram::PreviewSegment::DiagramError(msg) => {
                lines.push(Line::from(Span::styled(
                    format!(" [diagram error: {}]", msg),
                    Style::default().fg(Color::Red),
                )));
                wrapped_height += 1;
            }
        }
    }

    SegmentLines {
        lines,
        image_segments,
        wrapped_height,
    }
}
```

The first pass output is rendered as a `Paragraph` widget with `Wrap { trim: false }`. The second pass, `render_diagram_overlays`, walks the segments again to compute y-offsets for each image and calls `render_image_overlay` to paint the actual image at the correct position. Images are decoded once via `image::open` and cached in `app.image_states` as `StatefulProtocol` instances for `ratatui-image`.

**src/tui/views/panels.rs** @ `7b2e5ae` (render_image_overlay)
```rust
fn render_image_overlay(
    f: &mut Frame,
    app: &mut App,
    hash: u64,
    path: &std::path::Path,
    img_area: Rect,
) {
    if img_area.height == 0 {
        return;
    }
    if !app.image_states.contains_key(&hash) {
        if let Ok(dyn_img) = image::open(path) {
            let protocol = app.picker.new_resize_protocol(dyn_img);
            app.image_states.insert(hash, protocol);
        }
    }
    if let Some(state) = app.image_states.get_mut(&hash) {
        let widget =
            ratatui_image::StatefulImage::<ratatui_image::protocol::StatefulProtocol>::new();
        f.render_stateful_widget(widget, img_area, state);
    }
}
```

## Fullscreen Reader

Pressing Enter on a selected document opens the fullscreen reader. It renders a header line (title, status, type, author) followed by the document body using the same `render_markdown_segment` and diagram overlay pipeline. Scroll state is tracked via `app.scroll_offset` (a `u16`) and the `Paragraph` widget's `scroll()` method.

Navigation uses vim-style keys: `j`/`k` for single-line scroll, `Ctrl-D`/`Ctrl-U` for half-page jumps (computed as `fullscreen_height / 2`), `g` to jump to top, `G` to jump to bottom. A vertical scrollbar appears when content exceeds the viewport, rendered via `ScrollbarState` with cyan thumb and dark gray track.

**src/tui/views/panels.rs** @ `7b2e5ae` (render_fullscreen_document)
```rust
pub fn render_fullscreen_document(f: &mut Frame, app: &mut App, colors: &StatusPalette) {
    let area = f.area();
    app.fullscreen_height = area.height.saturating_sub(2) as usize;

    let layout = Layout::default()
        .direction(Direction::Vertical)
        .constraints([Constraint::Length(2), Constraint::Min(0)])
        .split(area);

    let Some(doc) = app.selected_doc_meta() else {
        return;
    };
    let node = app.doc_tree.get(app.selected_doc);

    let mut header_spans = vec![
        Span::styled(
            format!(" {} ", doc.title),
            Style::default()
                .fg(Color::Cyan)
                .add_modifier(Modifier::BOLD),
        ),
        Span::raw(" | "),
        Span::styled(
            format!("{}", doc.status),
            Style::default().fg(status_color(colors, doc.doc_type.as_str(), &doc.status)),
        ),
        Span::raw(format!(" | {} | {} ", doc.doc_type, doc.author)),
    ];
    if let Some(assignee) = &doc.assignee {
        header_spans.push(Span::raw(format!("| @{} ", assignee)));
    }
    header_spans.push(Span::styled(
        "[Esc] back",
        Style::default().fg(Color::DarkGray),
    ));
    let header = Line::from(header_spans);
    f.render_widget(Paragraph::new(header), layout[0]);

    // STORY-294 AC3: same row-keyed body as the split-pane preview.
    let (body, body_key, expanding) = resolve_preview_body(app, doc, node);
    let display_body = if expanding {
        format!("[expanding refs...]\n\n{}", body)
    } else {
        body
    };

    let content_width = layout[1].width.saturating_sub(2) as usize;
    let panel_width = layout[1].width.saturating_sub(2);
    let panel_height = layout[1].height.saturating_sub(2);

    let display_body_hash = crate::engine::cache::DiskCache::body_hash(&display_body);
    let fullscreen_blocks = match &app.diagram_blocks_cache {
        Some((p, h, b)) if p == &body_key && *h == display_body_hash => b.clone(),
        _ => crate::tui::content::diagram::extract_diagram_blocks(&display_body),
    };
    let segments = crate::tui::content::diagram::build_preview_segments(
        &display_body,
        &app.diagram_cache,
        app.terminal_image_protocol,
        &app.tool_availability,
        &fullscreen_blocks,
    );

    let segment_lines =
        render_markdown_segment(app, &segments, panel_width, panel_height, content_width);
    let total_lines = segment_lines.wrapped_height;

    let paragraph = Paragraph::new(segment_lines.lines)
        .block(
            Block::default()
                .borders(Borders::ALL)
                .border_type(BorderType::Rounded)
                .border_style(Style::default().fg(Color::DarkGray)),
        )
        .wrap(Wrap { trim: false })
        .scroll((app.scroll_offset, 0));
    f.render_widget(paragraph, layout[1]);

    let inner = layout[1].inner(ratatui::layout::Margin {
        horizontal: 1,
        vertical: 1,
    });
    render_diagram_overlays(f, app, &segments, inner, panel_width, 0, app.scroll_offset);

    if total_lines > app.fullscreen_height {
        render_scrollbar(
            f,
            layout[1],
            total_lines,
            app.fullscreen_height,
            app.scroll_offset as usize,
        );
    }
}
```

## Search Overlay

The search overlay is activated by `/` and renders a text input at the top of the screen with results listed below. The search index is built by `rebuild_search_index`, which concatenates each document's title, tags, and file path (lowercased, null-separated) into a single `searchable` string per entry.

> [unresolved: src/tui/state/app.rs#rebuild_search_index]

Matching is substring-based: `update_search` lowercases the query and filters the index with `contains`. Results display as a list with title, status (colored), type, and git gutter indicators. The index is rebuilt whenever the document store changes (on file watch events, manual refresh, or store mutations).

---

## Relations

**Implements**

- 🟢 [[STORY-057|STORY-057-rendering-integration]] Rendering integration
- 🟢 [[STORY-063|STORY-063-diagram-rendering-pipeline]] Diagram rendering pipeline
- 🟢 [[STORY-067|STORY-067-gfm-extensions-for-markdown-preview]] GFM extensions for markdown preview

<details><summary>Graph</summary>

```mermaid
graph LR
  SPEC_017["SPEC-017 TUI Content Rendering"]
  STORY_057["STORY-057 Rendering integration"]
  STORY_063["STORY-063 Diagram rendering pipeline"]
  STORY_067["STORY-067 GFM extensions for markdown preview"]
  SPEC_017 -->|implements| STORY_057
  SPEC_017 -->|implements| STORY_063
  SPEC_017 -->|implements| STORY_067
  style SPEC_017 stroke-width:3px
```

</details>

<sub>Source: [docs/specs/SPEC-017-tui-content-rendering.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/specs/SPEC-017-tui-content-rendering.md) · mirror, do not edit here</sub>
