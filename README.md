# LLM Todo HTML Frontend

> Standalone web frontend for [LLM Todo](https://github.com/mayf3/llm-todo) — a local-first task management system powered by LLMs.

Make frontend changes in [LLM Todo’s `web/` directory](https://github.com/mayf3/llm-todo/tree/main/web).
See [Static frontend](https://github.com/mayf3/llm-todo#static-frontend) to build and verify the archive
(`--check`) or restore the last working archive with its compatible backend.
For separate hosting, route `/api/*` to the backend on the same origin. CORS alone cannot redirect requests.

## Features

- **Task Dashboard** — view and manage all tasks from browser
- **Character View** — character-based task visualization
- **Design System** — visual design showcase
- **Skill Tree** — skill/todo relationship graph (map view)
- **Dark Theme** — built-in dark mode support

## Quick Start

```bash
# Clone
git clone https://github.com/mayf3/llm-todo-html.git
cd llm-todo-html

# Serve with any HTTP server
python3 -m http.server 8080
# Then open http://localhost:8080
```

The frontend expects the LLM Todo API at `http://localhost:8720`.  
Configure via the API server's CORS settings.

## Structure

```
├── index.html         # Task dashboard (main entry)
├── styles.css         # Global styles (dark theme)
├── app.js             # Task management logic
├── shared.js          # Shared utilities
├── character.html     # Character view
├── character.js
├── design.html        # Design system
├── design.js
├── map.html           # Skill tree / map view
├── map.js
├── skill-tree.html    # Skill tree view
└── index.html
```

## License

MIT — see [LICENSE](LICENSE)
