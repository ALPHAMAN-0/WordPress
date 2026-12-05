# C4 Level 2: Container, WordPress Mastery study guide

This diagram zooms into the study guide. It shows the parts that run or store data separately: the web app that runs in the learner's browser, the browser's local storage and the deploy pipeline. It is for technical readers.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]"])
    maintainer(["<b>Maintainer</b><br/>[Person]"])
    subgraph boundary ["WordPress Mastery study guide [Software System]"]
        web["<b>Web App</b><br/>[Container: HTML, CSS, browser JavaScript]<br/>Renders the guide, checklist, progress, search, theme and flashcards"]
        store[("<b>Browser Local Storage</b><br/>[Container: localStorage]<br/>Saved checks, theme and flashcard flag")]
        deploy["<b>Deploy Pipeline</b><br/>[Container: GitHub Actions workflow]<br/>Uploads the repository root and deploys it to Pages"]
    end
    pages["<b>GitHub Pages</b><br/>[External System]<br/>Serves the static files"]
    repo["<b>GitHub Repository</b><br/>[External System]<br/>Source code and history"]

    learner -->|"Uses the guide in<br/>[HTTPS, browser]"| web
    web -->|"Reads and writes saved progress using<br/>[localStorage API]"| store
    maintainer -->|"Pushes to main using<br/>[git over HTTPS]"| repo
    repo -->|"Runs on push to main using<br/>[GitHub Actions]"| deploy
    deploy -->|"Deploys the site using<br/>[GitHub Pages actions]"| pages
    pages -->|"Serves the static files using<br/>[HTTPS]"| web

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,maintainer c4person
    class web,store,deploy c4container
    class pages,repo c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Web App | Container | HTML, CSS, browser JavaScript (no framework) | Runs in the learner's browser. Renders all 22 sections and the interface. Components are in [03-component.md](03-component.md). |
| Browser Local Storage | Container (data store) | `localStorage`, one key `wp-mastery:v1` | Keeps the learner's checks, theme and flashcard flag on this device. |
| Deploy Pipeline | Container | GitHub Actions workflow `deploy-pages.yml` | Checks out the repository, uploads the root folder as a Pages artifact and deploys it. |
| GitHub Pages | External system | GitHub Pages | Hosts the published site. |
| GitHub Repository | External system | Git on GitHub | Holds the source and the history. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Web App | Reads the guide and ticks progress | HTTPS, browser |
| Web App | Browser Local Storage | Saves and loads the state as JSON | `localStorage` API |
| Maintainer | GitHub Repository | Pushes changes to `main` | git over HTTPS |
| GitHub Repository | Deploy Pipeline | Starts the workflow on push to `main` or on manual dispatch | GitHub Actions |
| Deploy Pipeline | GitHub Pages | Uploads and deploys the root folder | GitHub Pages actions (`upload-pages-artifact@v3`, `deploy-pages@v4`) |
| GitHub Pages | Web App | Serves the static files to the browser | HTTPS |

The Web App makes no network request for learner data. Its only other browser API use is the Clipboard API for the copy buttons, which is not a separate system.

**Evidence:** `index.html`, `assets/js/app.js`, `.github/workflows/deploy-pages.yml`, `README.md`
