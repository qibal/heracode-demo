# Heracode

**Cross-Platform Markdown IDE with Real-Time WYSIWYG Live Preview**

Heracode is a desktop markdown editor that combines VS Code-grade editing with Obsidian-compatible extended syntax - wiki links, embeds, callouts, tags, frontmatter, KaTeX, and Mermaid - all rendered inline in a single editing surface.

Built on Tauri 2 (Rust) + React 19 (TypeScript).

---

## Demo

### Video

[![Demo Video](docs/video/hero-thumbnail.png)](docs/video/hero-demo.mp4)

### Screenshots

| Editor | Wiki Link | Mermaid |
|--------|-----------|---------|
| ![Live Preview](docs/screenshot/editor-live-preview.png) | ![Wiki Link Navigation](docs/screenshot/wiki-link-navigation.png) | ![Mermaid Diagram](docs/screenshot/mermaid-rendering.png) |

| Math | Table | Callouts |
|------|-------|----------|
| ![KaTeX Formula](docs/screenshot/katex-formula.png) | ![Table Formatting](docs/screenshot/table-formatting.png) | ![Callouts](docs/screenshot/callouts.png) |

| Empty State | Project Open |
|-------------|--------------|
| ![Welcome Screen - No Project](docs/screenshot/empty-state.png) | ![Project Workspace](docs/screenshot/project-open.png) |

| Mode Source | Mode Preview | Mode Reading |
|-------------|--------------|--------------|
| ![Source Code Mode](docs/screenshot/mode-source.png) | ![Live Preview Mode](docs/screenshot/mode-preview.png) | ![Reading Mode](docs/screenshot/mode-reading.png) |

| Settings | SSH Connection |
|----------|----------------|
| ![Settings Page](docs/screenshot/settings.png) | ![SSH Connection](docs/screenshot/ssh-connection.png) |

---

## Capabilities

**Live Preview** - Formatting renders in-place using CodeMirror 6 StateField and DecorationSet with custom WidgetType subclasses. Delimiters hide on blur, reveal on focus.

**Wiki Links** - `[[page]]` resolves via `fs_find_files`, dispatches `editor:wikilink-navigate` IPC event to open target. Supports alias (`[[page|text]]`) and heading anchors (`[[page#Section]]`).

**Extended Syntax**

| Feature | Syntax |
|---------|--------|
| Wiki Links | `[[page]]`, `[[page\|alias]]` |
| Embed | `![[file]]` |
| Tags | `#tag` |
| Callouts | `> [!NOTE/TIP/WARNING/DANGEROUS]` |
| Frontmatter | `---\nkey: val\n---` |
| Highlight | `==text==` |
| Math | `$...$` inline, `$$...$$` block |
| Diagram | `` ```mermaid `` |

**Math & Diagrams** - KaTeX for formulas, Mermaid.js (dynamic `import()` to avoid bundling 800+ KB).

**Tables** - GFM syntax with cell formatting and column drag-reorder via `tableDragPlugin`.

**Task Lists** - `- [x]` / `- [ ]` with clickable checkboxes.

**Heading Fold** - H1-H6 collapsible subtrees with OutlinePanel for document navigation.

---

## Stack

## Stack

| Layer | Technology |
|-------|------------|
| Desktop Shell | Tauri 2 (Rust + WebView) |
| Frontend | React 19, TypeScript |
| Editor Engine | CodeMirror 6 |
| Styling | Tailwind CSS v4, shadcn/ui |
| Math Rendering | KaTeX |
| Diagram Rendering | Mermaid.js |
| State Management | Zustand |
| Build Tooling | Vite 8 |

---

*Heracode - the markdown editor for developers.*
