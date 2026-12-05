# 6. Runtime View

Four scenarios cover the important runtime paths. All of them run in the browser.

## Scenario 1: Page load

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

Scenario 1 has no network calls. Scenarios 2 to 4 use only local storage or the clipboard.

Related: [§5 building blocks](05-building-block-view.md).
