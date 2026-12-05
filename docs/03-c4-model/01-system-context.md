# C4 Level 1: System Context, WordPress Mastery study guide

This diagram shows the study guide as one system, the people who use it and the external systems it depends on. It is for everyone, including readers who have never seen the code.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Reads the guide, ticks topics and self-tests"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Edits content and code, pushes to main"])
    guide["<b>WordPress Mastery study guide</b><br/>[Software System]<br/>Interactive, static WordPress interview guide with a progress checklist"]
    pages["<b>GitHub Pages</b><br/>[External System]<br/>Serves the static files to browsers"]
    repo["<b>GitHub repository and Actions</b><br/>[External System]<br/>Stores the source and runs the deploy workflow"]

    learner -->|"Reads the guide and ticks progress using<br/>[HTTPS, browser]"| guide
    maintainer -->|"Pushes changes to main using<br/>[git over HTTPS]"| repo
    repo -->|"Triggers the deploy of the site using<br/>[GitHub Actions]"| pages
    pages -->|"Delivers the static files to the browser using<br/>[HTTPS]"| guide

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,maintainer c4person
    class guide c4system
    class pages,repo c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person | Browser | Studies the 22 sections, ticks "Mastered" and "I can answer this", uses flashcards and search. |
| Maintainer | Person | Git | Edits `assets/js/data.js`, `assets/js/app.js` and the other files, and pushes to `main`. |
| WordPress Mastery study guide | Software system | HTML, CSS, browser JavaScript | The guide itself. See [the container view](02-container.md). |
| GitHub Pages | External system | GitHub Pages | Hosts the static files of the site. |
| GitHub repository and Actions | External system | GitHub, GitHub Actions | Stores the source. Its deploy workflow publishes the site. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Guide | Reads the guide and ticks progress | HTTPS, browser |
| Maintainer | Repository | Pushes changes to `main` | git over HTTPS |
| Repository | GitHub Pages | Triggers the deploy workflow, which uploads the site | GitHub Actions |
| GitHub Pages | Guide | Delivers the static files | HTTPS |

The guide makes no runtime request to any other service. This was checked by reading `assets/js/app.js`, `assets/js/highlight.js`, `assets/js/data.js` and `index.html`.

**Evidence:** `README.md`, `index.html`, `assets/js/app.js`, `.github/workflows/deploy-pages.yml`
