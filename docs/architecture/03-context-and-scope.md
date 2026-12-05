# 3. Context and Scope

## Business context
The guide is a self-study aid. A learner reads it in a browser, ticks off topics and self-tests with flashcards. No accounts, payments or external users are involved. Nothing in the repository describes a business model or service level.

| Partner | Input to the system | Output from the system |
|---------|--------------------|------------------------|
| Learner | Clicks, checkboxes, search text, theme and flashcard choices | Rendered study content, progress, copied code |
| Maintainer | Edits to content and code, pushes to `main` | A deployed site |

## Technical context
At run time the site needs only a browser. The browser loads the static files from GitHub Pages (or a local static server) and stores progress in its own local storage. The build-and-deploy path runs on GitHub Actions.

```mermaid
flowchart LR
  learner["Learner in a web browser"]
  site["Static site files on GitHub Pages"]
  store["Browser local storage"]
  maintainer["Maintainer"]
  repo["GitHub repository"]
  actions["GitHub Actions deploy workflow"]

  learner -->|"opens the page"| site
  learner -->|"ticks progress and sets theme"| store
  maintainer -->|"edits and pushes to main"| repo
  repo -->|"runs on push"| actions
  actions -->|"publishes the root folder"| site
```

## External interfaces

| Interface | Direction | Notes |
|-----------|-----------|-------|
| Browser local storage | read and write | One versioned key, owned by `assets/js/app.js`. |
| Clipboard API | write | Used by the copy buttons, with a fallback to `document.execCommand`. |
| GitHub Pages and Actions | deploy only | Uses the checkout, configure-pages, upload-pages-artifact and deploy-pages actions listed in the workflow file. |

The site makes no runtime network requests to other services. This was checked by reading `assets/js/app.js`, `assets/js/highlight.js`, `assets/js/data.js` and `index.html`. The file `assets/css/styles.css` has no external imports.

Related: [§5 building blocks](05-building-block-view.md), [§7 deployment](07-deployment-view.md).
