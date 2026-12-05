# 5. Building Block View

## Level 1: white-box overview

```mermaid
flowchart TD
  idx["index.html page shell"]
  css["assets/css/styles.css styling"]
  data["assets/js/data.js guide content"]
  hl["assets/js/highlight.js code colouring"]
  app["assets/js/app.js rendering and state"]
  wf[".github/workflows/deploy-pages.yml deploy"]
  notes["Root notes README.md and ARCHITECTURE.md"]

  idx --> css
  idx --> data
  idx --> hl
  idx --> app
  app --> data
  app --> hl
  wf --> idx
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Page shell | Static DOM: top bar, search box, progress strip, sidebar, main area, script and style includes. Has the element ids that the app fills. | `index.html` |
| Styles | Design system with light and dark themes, layout, components, print and reduced-motion rules. | `assets/css/styles.css` |
| Content | The 22 sections as one object with `blocks` and `qa` arrays. The single source of truth. | `assets/js/data.js` |
| Highlighter | Tokenizes code for six languages and escapes the output. | `assets/js/highlight.js` |
| App | Renders the page, saves progress, handles theme, search, flashcards, copy and scroll-spy. | `assets/js/app.js` |
| Deploy workflow | Publishes the repository root to GitHub Pages on push to `main`. | `.github/workflows/deploy-pages.yml` |
| Dev launch config | Local launch settings for an editor tool. Not part of the site. | `.claude/launch.json` |
| Root notes | Human and tool notes about the project. Not used at run time. | `README.md`, `ARCHITECTURE.md`, `CLAUDE.md` |

## Level 2: inside `assets/js/app.js`

The app is one file wrapped in an immediately invoked function. It has no modules. The areas below follow the order of the file.

| Area | Lines (approx.) | What it does |
|------|-----------------|--------------|
| State and storage | 35 to 56 | Loads the saved state (checks, theme, flashcard flag) and saves it. Storage errors are ignored. |
| Inline formatter | 58 to 65 | Escapes text, then applies bold, italic and code markup. |
| Search index | 67 to 89 | Builds one lowercase text string per section for search. |
| Renderers | 91 to 185 | Turn blocks, Q&A cards, sections, the table of contents and the intro into HTML. |
| Progress | 187 to 232 | Counts checked items, sets the percentage bar, the counter and the tier badge. |
| Theme | 234 to 243 | Sets the `data-theme` attribute and the toggle button label. |
| Flashcards | 245 to 261 | Toggles a body class that hides answers. |
| Copy | 263 to 301 | Copies code text with the Clipboard API and a fallback. |
| Event handling | 303 to 341 | One click handler and one change handler on the sections container. |
| Search | 343 to 383 | Shows or hides sections and Q&A cards. |
| Reset | 385 to 394 | Clears saved checks after a confirmation prompt. |
| Mobile navigation | 396 to 405 | Opens and closes the sidebar drawer on small screens. |
| Scroll-spy | 407 to 412 | Marks the table-of-contents link for the visible section. |
| Boot | 414 to 436 | Renders everything once, applies the theme and starts the observer. |

Line numbers are from the current file and will drift as the code changes.

Related: [§6 runtime view](06-runtime-view.md), [§8 crosscutting concepts](08-crosscutting-concepts.md).
