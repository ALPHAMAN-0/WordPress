# C4 Level 3: Component, Web App container

This diagram zooms into the Web App container. The app is one browser page with no build step. Its components are plain files and, inside `assets/js/app.js`, groups of functions that share one closure. The names of the app's groups follow the order of the file. It is for developers.

## Web App components

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]"])
    store[("<b>Browser Local Storage</b><br/>[Container: localStorage]")]
    subgraph webBoundary ["Web App [Container: HTML, CSS, browser JavaScript]"]
        shell["<b>Page Shell</b><br/>[Component: HTML]<br/>Static top bar, sidebar, main area and script tags"]
        style["<b>Stylesheet</b><br/>[Component: CSS]<br/>Light and dark themes, layout, print and reduced-motion rules"]
        data["<b>Guide Content</b><br/>[Component: JavaScript data]<br/>The 22 sections as window.GUIDE"]
        hl["<b>Highlighter</b><br/>[Component: JavaScript]<br/>Colours code for six languages and escapes output"]
        state["<b>State Store</b><br/>[Component: JavaScript, app.js]<br/>Loads and saves checks, theme and flashcard flag"]
        render["<b>Renderer</b><br/>[Component: JavaScript, app.js]<br/>Builds the intro, table of contents, sections and cards"]
        progress["<b>Progress Tracker</b><br/>[Component: JavaScript, app.js]<br/>Counts checks and sets the bar, counter and tier badge"]
        ui["<b>Interaction Handlers</b><br/>[Component: JavaScript, app.js]<br/>Search, flashcards, copy, reset, mobile menu and scroll-spy"]
    end

    learner -->|"Uses the page in<br/>[browser]"| shell
    shell -->|"Loads the styles from<br/>[link tag]"| style
    shell -->|"Loads first, then the highlighter and app, using<br/>[script tag]"| data
    render -->|"Reads sections from"| data
    render -->|"Colours code with"| hl
    ui -->|"Re-renders through"| render
    state -->|"Reads and writes saved state using<br/>[localStorage API]"| store
    render -->|"Reads check state from"| state
    ui -->|"Changes checks through"| state
    progress -->|"Reads check state from"| state
    ui -->|"Updates counts through"| progress

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class learner c4person
    class store c4container
    class shell,style,data,hl,state,render,progress,ui c4component
    style webBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

The Learner is shown as a person; the Browser Local Storage is the container from [Level 2](02-container.md).

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Page Shell | Component | HTML | Static DOM with the element ids the app fills, plus script and style includes. | `index.html` |
| Stylesheet | Component | CSS | Design system with light and dark themes, layout, components, print and reduced-motion rules. | `assets/css/styles.css` |
| Guide Content | Component | JavaScript data | The 22 sections, each with `blocks` and `qa`. The single source of content. | `assets/js/data.js` |
| Highlighter | Component | JavaScript | Tokenizes code for six languages and escapes the output. | `assets/js/highlight.js` |
| State Store | Component | JavaScript (in `app.js`) | Loads and saves one state object in local storage. Storage errors are ignored. | `assets/js/app.js` |
| Renderer | Component | JavaScript (in `app.js`) | Turns blocks, Q&A cards, sections, the table of contents and the intro into HTML. | `assets/js/app.js` |
| Progress Tracker | Component | JavaScript (in `app.js`) | Counts checked sections and cards, then sets the percentage, the counter and the tier badge. | `assets/js/app.js` |
| Interaction Handlers | Component | JavaScript (in `app.js`) | Handles clicks and changes, search, flashcards, copy, reset, the mobile drawer and scroll-spy. | `assets/js/app.js` |

The split of `app.js` into State Store, Renderer, Progress Tracker and Interaction Handlers is a reading of its sections (inferred): the file has no modules, and the groups share one closure.

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Page Shell | Stylesheet | Loads the styles | `<link>` |
| Page Shell | Guide Content, Highlighter, Renderer | Loads the scripts in this order: data, highlighter, app | `<script>` |
| Renderer | Guide Content | Reads the sections | JavaScript object |
| Renderer | Highlighter | Colours code blocks | `WPHighlight.highlight` |
| Interaction Handlers | Renderer | Re-renders the affected parts | function calls |
| State Store | Browser Local Storage | Saves and loads the state | `localStorage` |
| Interaction Handlers | State Store | Changes checks, theme and flashcard flag | function calls |
| Progress Tracker | State Store | Reads checks to count progress | function calls |

**Evidence:** `index.html`, `assets/js/app.js`, `assets/js/data.js`, `assets/js/highlight.js`, `assets/css/styles.css`
