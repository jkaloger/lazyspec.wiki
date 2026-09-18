# SPEC-022 — TUI Search Overlay

🟡 `draft` · [[spec|Specs]] · 2026-03-25 · jkaloger · edited 2026-03-27
[[#tui|Tag-tui]] [[#search|Tag-search]] [[#overlay|Tag-overlay]]

> **Related to** [[STORY-010|STORY-010-read-only-relations-tab]] Read-Only Relations Tab 🟢

## Summary

The search overlay provides a fuzzy-find mechanism for navigating to any document in the store, regardless of which type tab or filter is active. It renders as a full-screen overlay with an input field and a live-updating results list.

## Activation

Pressing `/` in the normal view mode calls > [unresolved: src/tui/state/app.rs#enter_search,] which sets `search_mode` to true and clears any prior query and results. The `/` binding is also available from the Filters view via > [unresolved: src/tui/views/keys.rs#handle_filters_key.] Once search mode is active, all key events route through **src/tui/views/keys.rs** @ `021d597` (handle_search_key)
```rust
fn handle_search_key(&mut self, code: KeyCode, modifiers: KeyModifiers) {
        match code {
            KeyCode::Esc => self.exit_search(),
            KeyCode::Enter => self.select_search_result(),
            KeyCode::Backspace => {
                self.search_query.pop();
                self.update_search();
            }
            KeyCode::Up => self.search_move_up(),
            KeyCode::Down => self.search_move_down(),
            KeyCode::Char(c) => {
                if modifiers.contains(KeyModifiers::CONTROL) && c == 'k' {
                    self.search_move_up();
                } else if modifiers.contains(KeyModifiers::CONTROL) && c == 'j' {
                    self.search_move_down();
                } else {
                    self.search_query.push(c);
                    self.update_search();
                }
            }
            _ => {}
        }
    }
``` before any other handler runs.

## Search Index

On startup and after any store mutation (create, delete, reload), > [unresolved: src/tui/state/app.rs#rebuild_search_index] builds an in-memory index. Each > [unresolved: src/tui/state/app.rs#SearchEntry] contains the document path and a pre-lowercased string composed of the title, all tags, and the file path, separated by null bytes. This avoids re-lowercasing on every keystroke.

## Query Input

Character keys append to `search_query`. Backspace pops the last character. After each mutation, **src/tui/state/app.rs** @ `021d597` (update_search)
```rust
pub fn update_search(&mut self) {
        self.search_generation = self.search_generation.wrapping_add(1);
        self.search_selected = 0;

        if self.search_query.is_empty() {
            self.search_results.clear();
            self.search_pending = false;
            return;
        }

        self.search_pending = true;
        let corpus = self.store.search_corpus(&*self.fs);
        let _ = self.search_tx.send(SearchRequest {
            corpus,
            query: self.search_query.clone(),
            generation: self.search_generation,
        });
    }
``` runs a case-insensitive substring match against the pre-built search index. If the query is empty, results are cleared immediately. Otherwise, matching entries are collected, sorted alphabetically by path, and the selection resets to index zero.

## Result Rendering

**src/tui/views/overlays.rs** @ `021d597` (draw_search_overlay)
```rust
pub fn draw_search_overlay(f: &mut Frame, app: &App, colors: &StatusPalette) {
    let area = f.area();

    let layout = Layout::default()
        .direction(Direction::Vertical)
        .constraints([Constraint::Length(3), Constraint::Min(0)])
        .split(area);

    let input = Paragraph::new(Line::from(vec![
        Span::styled(" / ", Style::default().fg(Color::Cyan)),
        Span::raw(&app.search_query),
        Span::styled("_", Style::default().add_modifier(Modifier::SLOW_BLINK)),
    ]))
    .block(
        Block::default()
            .borders(Borders::ALL)
            .border_type(BorderType::Rounded)
            .title(" Search ")
            .border_style(Style::default().fg(Color::Cyan)),
    );
    f.render_widget(input, layout[0]);

    // Only the visible window of results becomes ListItems: building per-char
    // spans (and running the matcher) for all 450+ rows every frame is the
    // render-side half of BUG-011. One IndexMatcher parses the query pattern
    // once per frame instead of once per row.
    let window = layout[1].height.saturating_sub(2) as usize;
    let start = window_start(app.search_selected, app.search_results.len(), window);
    let end = (start + window).min(app.search_results.len());
    let mut index_matcher = crate::engine::store::IndexMatcher::new(&app.search_query);

    let items: Vec<ListItem> = app.search_results[start..end]
        .iter()
        .map(|path| {
            let doc = app.store.get(path);
            let (title, status_str, status_clr) = match doc {
                Some(d) => (
                    d.title.as_str(),
                    format!("{}", d.status),
                    status_color(colors, d.doc_type.as_str(), &d.status),
                ),
                None => ("?", "?".to_string(), Color::White),
            };
            let gutter_span = match app.git_status_cache.get(path) {
                Some(GitFileStatus::New) => Span::styled("┃", Style::default().fg(Color::Green)),
                Some(GitFileStatus::Modified) => {
                    Span::styled("┃", Style::default().fg(Color::Yellow))
                }
                None => Span::raw(" "),
            };

            // Highlight the title characters the query fuzzy-matched, using the
            // engine matcher's indices so the on-screen feedback matches the
            // ranking (STORY-130). A body-only match yields no title indices, so
            // the row simply renders unhighlighted.
            let matched: std::collections::HashSet<usize> = index_matcher
                .indices(title)
                .into_iter()
                .map(|i| i as usize)
                .collect();
            let highlight = Style::default()
                .fg(Color::Yellow)
                .add_modifier(Modifier::BOLD);

            let mut spans = vec![gutter_span, Span::raw("  ")];
            let title_width = title.chars().count();
            for (i, ch) in title.chars().enumerate() {
                if matched.contains(&i) {
                    spans.push(Span::styled(ch.to_string(), highlight));
                } else {
                    spans.push(Span::raw(ch.to_string()));
                }
            }
            // Left-align to width 40 like the previous `{:<40}` (no truncation).
            if title_width < 40 {
                spans.push(Span::raw(" ".repeat(40 - title_width)));
            }
            spans.push(Span::raw(" "));
            spans.push(Span::styled(status_str, Style::default().fg(status_clr)));
            ListItem::new(Line::from(spans))
        })
        .collect();

    // The results title always carries the shared face (same spinner machinery
    // as the create form): the loading face while a search is in flight on the
    // worker, the happy idle face otherwise.
    let state = if app.search_pending {
        crate::spinners::SpinnerState::Loading
    } else {
        crate::spinners::SpinnerState::Idle
    };
    let frame = crate::spinners::spinner("face").compact(state, app.frame_idx);
    let style = super::colors::frame_style(frame.colour);
    let results_title = Line::from(vec![
        Span::raw(" Results "),
        Span::styled(frame.lines.join(""), style),
        Span::raw(" "),
    ]);

    let list = List::new(items)
        .block(
            Block::default()
                .borders(Borders::ALL)
                .border_type(BorderType::Rounded)
                .title(results_title)
                .border_style(Style::default().fg(Color::DarkGray)),
        )
        .highlight_style(Style::default().add_modifier(Modifier::REVERSED));
    // Items are a window slice, so the selection must be window-relative.
    let mut state = ListState::default().with_selected(Some(app.search_selected - start));
    f.render_stateful_widget(list, layout[1], &mut state);
}
``` splits the terminal into two vertical regions: a 3-line input field at the top and a results list filling the remainder. The input field displays a cyan `/ ` prompt followed by the current query and a blinking cursor.

Each result row shows three elements: a git status gutter, the document title (left-aligned, 40 characters wide), and the document status with colour coding. The git gutter renders a green `┃` for new files, a yellow `┃` for modified files, and a space otherwise. The currently selected result uses `REVERSED` styling.

## Result Navigation

`Ctrl-j`, `Ctrl-k`, the Down arrow, and the Up arrow move the selection cursor. **src/tui/state/app.rs** @ `021d597` (search_move_down)
```rust
pub fn search_move_down(&mut self) {
        if !self.search_results.is_empty() && self.search_selected < self.search_results.len() - 1 {
            self.search_selected += 1;
        }
    }
``` increments the selection index if it is not already at the last result. **src/tui/state/app.rs** @ `021d597` (search_move_up)
```rust
pub fn search_move_up(&mut self) {
        if self.search_selected > 0 {
            self.search_selected -= 1;
        }
    }
``` decrements it if it is not already at zero.

## Selection

Pressing Enter calls > [unresolved: src/tui/state/app.rs#select_search_result.] This looks up the selected path in the store, switches `selected_type` to match the document's type tab, rebuilds the doc tree, positions the cursor on the matching document, and then exits search mode.

## Exit

Pressing Escape calls > [unresolved: src/tui/state/app.rs#exit_search,] which clears the query, results, and selection, and sets `search_mode` to false. No navigation occurs.

---

## Relations

**Related to**

- 🟢 [[STORY-010|STORY-010-read-only-relations-tab]] Read-Only Relations Tab

<details><summary>Graph</summary>

```mermaid
graph LR
  SPEC_022["SPEC-022 TUI Search Overlay"]
  STORY_010["STORY-010 Read-Only Relations Tab"]
  SPEC_022 -->|related-to| STORY_010
  style SPEC_022 stroke-width:3px
```

</details>

<sub>Source: [docs/specs/SPEC-022-tui-search-overlay.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/specs/SPEC-022-tui-search-overlay.md) · mirror, do not edit here</sub>
