# 5. Building block view

This section shows the main files and what each one is responsible for.

## Level 1: whitebox of the whole system

The site is one page. `index.html` loads the stylesheet and three scripts. The scripts run in a fixed order, and `app.js` uses the other two. The deploy workflow publishes the whole root. The container view is in [C4 Level 2](../03-c4-model/02-container.md).

```mermaid
flowchart TD
  idx["index.html page shell"]
  css["assets/css/styles.css styling"]
  data["assets/js/data.js guide content"]
  hl["assets/js/highlight.js code colouring"]
  app["assets/js/app.js rendering and state"]
  wf[".github/workflows/deploy-pages.yml deploy"]
  notes["Root notes README.md, ARCHITECTURE.md, CLAUDE.md"]

  idx --> css
  idx --> data
  idx --> hl
  idx --> app
  app --> data
  app --> hl
  wf --> idx
```

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Page shell | Static DOM: top bar, search box, progress strip, sidebar, main area, script and style includes. Has the element ids that the app fills. | `index.html` |
| Styles | Design system with light and dark themes, layout, components, print and reduced-motion rules. | `assets/css/styles.css` |
| Content | The 22 sections as one object with `blocks` and `qa` arrays. The single source of truth. | `assets/js/data.js` |
| Highlighter | Tokenizes code for six languages and escapes the output. | `assets/js/highlight.js` |
| App | Renders the page, saves progress, handles theme, search, flashcards, copy and scroll-spy. | `assets/js/app.js` |
| Deploy workflow | Publishes the repository root to GitHub Pages on push to `main`. | `.github/workflows/deploy-pages.yml` |
| Dev launch config | Local launch settings for an editor tool. Not part of the site. | `.claude/launch.json` |
| Root notes | Human and tool notes about the project. Not used at run time. | `README.md`, `ARCHITECTURE.md`, `CLAUDE.md` |

The C4 component view of the Web App is in [C4 Level 3](../03-c4-model/03-component.md).

## Level 2: inside `assets/js/app.js`

The app is one file wrapped in an immediately invoked function. It has no modules. The areas below follow the order of the file. Line numbers are left out because they drift as the code changes.

| Area | What it does | Functions or names to look for |
|------|--------------|--------------------------------|
| State and storage | Loads the saved state (checks, theme, flashcard flag) and saves it. Storage errors are ignored. | `KEY`, `state`, `load`, `save`, `setCheck` |
| Inline formatter | Escapes text, then applies bold, italic and code markup. | `fmt` |
| Search index | Builds one lowercase text string per section for search. | `sec._hay` |
| Renderers | Turn blocks, Q&A cards, sections, the table of contents and the intro into HTML. | `renderBlock`, `renderQA`, `renderSection`, `renderTOC`, `renderIntro` |
| Progress | Counts checked items, sets the percentage bar, the counter, the tier badge and the per-section Q&A count. | `updateProgress`, `updateSectionMeta`, `tierFor` |
| Theme | Sets the `data-theme` attribute and the toggle button label. | `applyTheme` |
| Flashcards | Toggles a body class that hides answers. | `applyFlashcard` |
| Copy | Copies code text with the Clipboard API and a fallback. | `handleCopy`, `fallbackCopy` |
| Event handling | One click handler and one change handler on the sections container. | `sectionsEl` listeners |
| Search | Shows or hides sections and Q&A cards. | `runSearch` |
| Reset | Clears saved checks after a confirmation prompt. | `resetBtn` listener |
| Mobile navigation | Opens and closes the sidebar drawer on small screens. | `closeNav`, `menuBtn` |
| Scroll-spy | Marks the table-of-contents link for the visible section. | `setActive`, `IntersectionObserver` |
| Boot | Renders everything once, applies the theme and starts the observer. Exposes `window.__WPM` for debugging. | end of the file |

Related: [§6 runtime view](06-runtime-view.md), [§8 crosscutting concepts](08-crosscutting-concepts.md).

**Evidence:** `index.html`, `assets/js/app.js`, `assets/js/data.js`, `assets/js/highlight.js`, `assets/css/styles.css`, `.github/workflows/deploy-pages.yml`
