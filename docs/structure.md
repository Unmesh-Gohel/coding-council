# Coding Council — Project Structure

```
coding-council/
├── frontend/
│   └── index.html        # The full app (single file)
├── docs/
│   └── structure.md      # This file
├── .gitignore
├── LICENSE
└── README.md
```

## Single-File Architecture

The entire app lives in `frontend/index.html`. This is intentional:

- Zero build step required
- Runs as a Claude.ai artifact out of the box
- Easy to fork, modify, and deploy as a static file

## Extending to Multi-File

If you want to split it up:

```
frontend/
├── index.html
├── styles/
│   └── main.css
└── js/
    ├── api.js       # Claude / OpenRouter calls
    ├── council.js   # Pipeline orchestration
    ├── ui.js        # DOM rendering helpers
    └── main.js      # Entry point
```
