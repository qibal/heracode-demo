# Heracode

**Cross-Platform Developer Environment — Terminal, Editor, Git, AI, and Markdown IDE**

Heracode is a full-featured developer environment that integrates a terminal emulator, code editor, Git GUI, AI coding agent, and Obsidian-compatible markdown editor into a single desktop application. It combines VS Code-grade editing with the knowledge management paradigm of Obsidian and the power of AI-assisted development.

Built on Tauri 2 (Rust) + React 19 (TypeScript).

---

## Interface Layout

```
+-----------++------------------------------------++-----------+
| Activity  ||        Main Workspace Area          || AI Panel  |
| Bar       ||  +-------------------------------+ || (right,   |
| (44px)    ||  | Header (Tabs + Search)        || |  toggle)  |
|           ||  +-------------------------------+ ||           |
| Icons:    ||  | Editor / Terminal / Preview   || | Chat      |
|  Files    ||  | (Split panes, tab groups)     || | History   |
|  Search   ||  |                               || | Input     |
|  Git      ||  +-------------------------------+ ||           |
|  Recents  ||  | Bottom Panel                  || | Model     |
|  Console  ||  | (Problems | Terminal | LLM)   || | Selector  |
|  Snapshot ||  +-------------------------------+ ||           |
|  Bookmarks||                                   ||           |
+-----------++------------------------------------++-----------+
```

The interface consists of four main zones: the **Activity Bar** on the left for switching between views, the **Main Workspace Area** containing the header, editor/terminal panes, and bottom panel, and the **AI Panel** on the right for chat interactions.

---

## Screenshots

### Workspace

| Tab Layout (Horizontal) | Tab Layout (Vertical) |
|-------------------------|-----------------------|
| ![Horizontal Tabs](screenshots/tab-horizontal.png) | ![Vertical Tabs](screenshots/tab-vertical.png) |

| Split Tabs (4 Panes) | Split + Horizontal Mix | Multiple Projects |
|----------------------|------------------------|------------------|
| ![4 Split Tabs](screenshots/split-tab-4.png) | ![Split Mixed Layout](screenshots/split-tab-mixed.png) | ![Multiple Projects Open](screenshots/multi-project.png) |

### Editing Features

| Headings | Inline Formatting | Lists |
|----------|-------------------|-------|
| ![Heading Levels & Fold](screenshots/headings.png) | ![Bold, Italic, Strikethrough, Highlight](screenshots/formatting.png) | ![Ordered & Unordered Lists](screenshots/lists.png) |

| Task Lists | Code Blocks | Tables |
|------------|-------------|--------|
| ![Checklist](screenshots/task-lists.png) | ![Syntax Highlighting](screenshots/code-blocks.png) | ![Table Formatting](screenshots/tables.png) |

### Obsidian-Style Features

| Wiki Links | Callouts | Frontmatter |
|------------|----------|-------------|
| ![Wiki Link Navigation](screenshots/wiki-link-navigation.png) | ![Obsidian Callouts](screenshots/obsidian-callouts.png) | ![YAML Frontmatter](screenshots/frontmatter.png) |

| Block Quotes | Slash Commands |
|--------------|----------------|
| ![Callout Blocks](screenshots/callouts.png) | ![Slash Command Menu](screenshots/slash-commands.png) |

### Math & Diagrams

| KaTeX Formulas | Mermaid Diagrams |
|----------------|------------------|
| ![Math Equations](screenshots/math-formulas.png) | ![Mermaid Flowchart](screenshots/mermaid.png) |

### System

| Settings Panel | Git Sidebar |
|----------------|-------------|
| ![Settings](screenshots/settings.png) | ![Git Source Control](screenshots/git-sidebar.png) |

### Performance

![Windows Task Manager - CPU & RAM Usage](screenshots/system-monitor.png)
*Windows Task Manager showing HeraCode's CPU and RAM usage*

---

## Features

### Terminal

Multi-tab terminal emulator using xterm.js with a native PTY backend. Supports local shells (bash, zsh, pwsh), split panes (horizontal and vertical), and remote SSH sessions. Features include WebGL rendering, shell integration with CWD tracking, inline search, and private/incognito mode for sensitive operations.

### Code Editor

CodeMirror 6-based editor with syntax highlighting for 30+ languages, LSP integration for diagnostics and formatting, Vim mode, inline Git blame annotations, and find/replace. Supports split editor groups with up to 8 panes and customizable themes.

### Git Integration

Full source control panel supporting staging/unstaging files, committing (with conventional commit chips), branching, merging, stashing, tagging, and remote operations (push, pull, fetch, sync). Includes an inline diff viewer, commit graph visualization, conflict resolution interface, and GitHub PR creation.

### AI Assistant

Built-in AI coding agent with support for 11 LLM providers (OpenAI, Anthropic, Google, xAI, Groq, DeepSeek, OpenRouter, Cerebras, LM Studio, Ollama, and OpenAI-compatible endpoints). Features include multi-session chat, streaming responses, agent tools (file read/write, shell execution, search), inline autocomplete, AI diff preview with accept/reject workflow, and sub-agent delegation.

### File Explorer

File tree with expand/collapse folders, icon themes (Catppuccin, VSCode Icons, Material Icon Theme), context menu actions (rename, delete, copy, cut, paste), inline rename, fuzzy filename search, drag-and-drop, and file bookmarks.

### Workspace Environments

Supports local filesystem, WSL (Windows Subsystem for Linux) distros, and remote SSH servers as workspace environments. Seamless switching between environments with automatic detection of SSH hosts from `~/.ssh/config` and WSL distros.

### Markdown & Knowledge Management

Full markdown editor with WYSIWYG live preview mode, Obsidian-compatible syntax (wiki links, embeds, callouts, tags, frontmatter, highlight, comments), KaTeX mathematical typesetting, Mermaid diagram rendering, heading folding with outline panel, and slash commands for quick insertion.

### Additional Tools

- **Search** — Full-text and filename search across workspace with regex and glob support
- **Command Palette** — Quick command execution (Ctrl+Shift+P style)
- **Snapshots** — Project-wide file snapshots with diff and restore
- **Problems Panel** — LSP diagnostics with error/warning navigation
- **Preview Pane** — Built-in webview for rendering HTML/markdown
- **Bookmarks** — Per-project file bookmarks
- **Notifications** — Toast notification system
- **Keyboard Shortcuts** — Fully customizable with override support
- **Auto Updater** — Automatic application updates

---

## Stack

| Layer | Technology |
|-------|------------|
| Desktop Shell | Tauri 2 (Rust + WebView) |
| Frontend | React 19, TypeScript |
| Editor Engine | CodeMirror 6 |
| Terminal | xterm.js + PTY (Rust) |
| AI / LLM | Multi-provider (OpenAI, Anthropic, Google, local, etc.) |
| Git | Rust backend (git2) |
| Math Rendering | KaTeX |
| Diagram Rendering | Mermaid.js |
| Styling | Tailwind CSS v4, shadcn/ui |
| State Management | Zustand |
| Build Tooling | Vite 8 |

---

*Heracode - the markdown editor for developers.*
