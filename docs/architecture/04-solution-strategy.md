# 4. Solution Strategy

| Area | Choice | Reason (source) | Decision record |
|------|--------|-----------------|-----------------|
| Technology | Plain HTML, CSS and browser JavaScript | No build, no dependencies (`README.md`) | [ADR-0002](../adr/0002-plain-static-web-stack.md) |
| Structure | One page, rendered from one data object | Single source of truth (`README.md`, `ARCHITECTURE.md`) | [ADR-0003](../adr/0003-content-in-single-data-file.md) |
| Rendering | Client-side: `assets/js/app.js` builds the DOM from the data | Adding a section needs no other edit (`README.md`) | [ADR-0003](../adr/0003-content-in-single-data-file.md) |
| Hosting | GitHub Pages, deployed by a workflow on push to `main` | `.github/workflows/deploy-pages.yml` | [ADR-0004](../adr/0004-deploy-with-github-pages-workflow.md) |
| State | Browser local storage, one versioned key | No backend (`assets/js/app.js`) | [ADR-0005](../adr/0005-progress-in-browser-local-storage.md) |
| Code colouring | Small in-house tokenizer | No dependencies or CDN (`assets/js/highlight.js`) | [ADR-0006](../adr/0006-in-house-syntax-highlighter.md) |
| Theming | CSS custom properties with `data-theme` on the root element | Light and dark themes in `assets/css/styles.css` | Not applicable: no separate record; a small styling choice. |
| Safety of output | Escape text before it becomes HTML | `fmt` in `assets/js/app.js`, `escapeHtml` in `assets/js/highlight.js` | Not applicable: no separate record; a coding practice. |
| Decision history | Numbered records in `docs/adr/` | This documentation set | [ADR-0001](../adr/0001-record-architecture-decisions.md) |

## How the strategy meets the quality goals
- Viewing and hosting are simple because there is nothing to build (ADR-0002, ADR-0004).
- Editing is simple because content is in one place (ADR-0003).
- Privacy holds because progress never leaves the browser (ADR-0005).

See [§10 quality requirements](10-quality-requirements.md).
