# 6. Runtime view

This section shows the four runtime paths that matter most. All of them run in the browser.

## Scenario 1: Page load

The browser loads the page, then the scripts in order. `app.js` reads the saved state and renders everything.

```mermaid
sequenceDiagram
  participant B as Browser
  participant H as index.html
  participant D as data.js
  participant L as highlight.js
  participant A as app.js
  B->>H: request page
  H->>B: link styles and load three scripts in order
  B->>D: run, sets window GUIDE
  B->>L: run, sets window WPHighlight
  B->>A: run
  A->>A: load saved state from local storage
  A->>B: render intro, table of contents and 22 sections
  A->>B: update progress bar, counter and tier badge
  A->>B: apply theme and flashcard mode
  A->>B: start scroll-spy observer
```

Notable points: the scripts are classic script tags, so the page needs no server. The state load is inside `try`/`catch`, so blocked storage leaves the page usable.

## Scenario 2: Tick "I can answer this" and see progress update

```mermaid
sequenceDiagram
  participant U as Learner
  participant A as app.js
  participant S as Local storage
  U->>A: clicks "I knew this" or ticks the question box
  A->>A: set the question id to checked
  A->>S: save the whole state as JSON
  A->>A: mark the card as known
  A->>A: recount checked items and redraw progress
```

Notable points: each change saves the whole state object, and the progress is recounted from the full list of ids.

## Scenario 3: Search

```mermaid
sequenceDiagram
  participant U as Learner
  participant A as app.js
  U->>A: types in the search box
  A->>A: trim and lowercase the query
  loop each section
    A->>A: check the section search string
    A->>A: check each Q&A card
    A->>A: hide non-matching sections and cards
  end
  A->>U: show "No sections match your search" if nothing matched
```

Notable points: the search runs on text that was built once at start-up (`sec._hay`). It matches the section title, the blocks and the Q&A text. Code is searched as plain text.

## Scenario 4: Copy a code sample

```mermaid
sequenceDiagram
  participant U as Learner
  participant A as app.js
  participant C as Clipboard API
  U->>A: clicks Copy on a code block
  A->>A: read the text of the code element
  alt Clipboard API available
    A->>C: writeText
    C-->>A: resolves (or fails, then fallback copy runs)
  else not available
    A->>A: fallback copy using a hidden textarea
  end
  A->>U: button label changes to "Copied!" for about 1.4 seconds
```

Scenario 1 makes no network call. Scenarios 2 to 4 use only local storage or the clipboard.

Related: [§5 building blocks](05-building-block-view.md), [C4 Level 3](../03-c4-model/03-component.md).

**Evidence:** `assets/js/app.js`, `index.html`, `assets/js/data.js`, `assets/js/highlight.js`
