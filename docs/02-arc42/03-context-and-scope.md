# 3. Context and scope

This section describes who uses the guide, what the system exchanges with them and where its boundary lies.

## Business context

The guide is a self-study aid. A learner reads it in a browser, ticks off topics and self-tests with flashcards. No accounts, payments or external users are involved. Nothing in the repository describes a business model or service level.

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Learner | Clicks, checkboxes, search text, theme and flashcard choices | Rendered study content, progress, copied code |
| Maintainer | Edits to content and code, pushes to `main` | A deployed site |

## Technical context

At run time the site needs only a browser. The browser loads the static files from GitHub Pages (or a local static server) and stores progress in its own local storage. The build-and-deploy path runs on GitHub Actions.

Diagram: [C4 Level 1: System Context](../03-c4-model/01-system-context.md). The container view is in [C4 Level 2](../03-c4-model/02-container.md).

| Interface | Protocol / format | Channel | Notes |
|-----------|-------------------|---------|-------|
| Learner to site | HTTP(S), HTML, CSS, JavaScript | Browser | Static files, one page. |
| Browser local storage | JSON text under one key | `localStorage` | Read and written by `assets/js/app.js`; the key is `wp-mastery:v1`. |
| Clipboard | Text | Clipboard API, with a fallback to `document.execCommand` | Used by the copy buttons. |
| Maintainer to repository | git | GitHub | Pushes to `main`. |
| Deploy workflow to GitHub Pages | Pages artifact | GitHub Actions (`upload-pages-artifact@v3`, `deploy-pages@v4`) | Deploy only. |

The site makes no runtime network requests to other services. This was checked by reading `assets/js/app.js`, `assets/js/highlight.js`, `assets/js/data.js` and `index.html`. The file `assets/css/styles.css` has no external imports.

## Scope

- **Inside the system:** the page shell, the stylesheet, the content data, the highlighter, the app script and the deploy workflow.
- **Outside the system:** GitHub Pages and GitHub Actions (hosting and deploy), the browser and its storage and clipboard, and the root notes (`README.md`, `ARCHITECTURE.md`, `CLAUDE.md`), which are not used at run time.

Related: [§5 building blocks](05-building-block-view.md), [§7 deployment](07-deployment-view.md).

**Evidence:** `index.html`, `assets/js/app.js`, `assets/js/highlight.js`, `assets/js/data.js`, `assets/css/styles.css`, `.github/workflows/deploy-pages.yml`
