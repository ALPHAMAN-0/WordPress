# 4. Solution strategy

This section lists the main choices and how they meet the quality goals in [§1](01-introduction-and-goals.md).

| Goal or problem | Approach | Reason (source) | Decision |
|-----------------|----------|-----------------|----------|
| Technology | Plain HTML, CSS and browser JavaScript | No build, no dependencies (`README.md`) | [ADR-0002](../04-adr/0002-plain-static-web-stack.md) |
| Structure | One page, rendered from one data object | Single source of truth (`README.md`, `ARCHITECTURE.md`) | [ADR-0003](../04-adr/0003-content-in-single-data-file.md) |
| Rendering | Client-side: `assets/js/app.js` builds the DOM from the data | Adding a section needs no other edit (`README.md`) | [ADR-0003](../04-adr/0003-content-in-single-data-file.md) |
| Hosting and deploy | GitHub Pages, deployed by a workflow on push to `main` | `.github/workflows/deploy-pages.yml` | [ADR-0004](../04-adr/0004-deploy-with-github-pages-workflow.md) |
| State | Browser local storage, one versioned key | No backend (`assets/js/app.js`) | [ADR-0005](../04-adr/0005-progress-in-browser-local-storage.md) |
| Code colouring | Small in-house tokenizer | No dependencies or CDN (`assets/js/highlight.js`) | [ADR-0006](../04-adr/0006-in-house-syntax-highlighter.md) |
| Theming | CSS custom properties with `data-theme` on the root element | Light and dark themes in `assets/css/styles.css` | Not applicable: a small styling choice, no separate record. |
| Safety of output | Escape text before it becomes HTML | `fmt` in `assets/js/app.js`, `escapeHtml` in `assets/js/highlight.js` | Not applicable: a coding practice, no separate record. |
| Decision history | Numbered records in `docs/04-adr/` | This documentation set | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |

## How the strategy meets the quality goals

- **Portability and hosting:** nothing needs to be built, so the site opens from disk and from GitHub Pages (ADR-0002, ADR-0004, NFR-01, NFR-02).
- **Maintainability:** content is in one place, so an edit to `assets/js/data.js` is enough (ADR-0003, FR-12).
- **Privacy:** progress never leaves the browser (ADR-0005, NFR-04).

See [§10 quality requirements](10-quality-requirements.md) for the scenarios.
