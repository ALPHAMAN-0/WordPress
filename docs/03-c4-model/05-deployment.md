# C4 Deployment: where the study guide runs

This supplementary diagram shows where the containers run: on the learner's device, on a GitHub Actions runner that publishes the site, and on GitHub Pages. It is drawn from `.github/workflows/deploy-pages.yml` and the README. The hosting setting of the repository is not visible in the files and is not shown (inferred).

```mermaid
flowchart TB
    subgraph runner ["GitHub Actions runner [Deployment node: ubuntu-latest]"]
        deployI["<b>Deploy Pipeline</b><br/>[Container: GitHub Actions workflow]"]
    end
    subgraph pagesNode ["GitHub Pages [Deployment node: static hosting]"]
        siteI["<b>Static site</b><br/>[Artifact: repository root uploaded as a Pages artifact]"]
    end
    subgraph device ["Learner's device [Deployment node: web browser]"]
        webI["<b>Web App</b><br/>[Container: HTML, CSS, browser JavaScript]"]
        storeI[("<b>Browser Local Storage</b><br/>[Container: localStorage]")]
    end
    subgraph localDev ["Developer machine [Deployment node: local static server]"]
        localI["<b>Web App</b><br/>[Container: served by python3 -m http.server 8000]"]
    end

    deployI -->|"Deploys the artifact using<br/>[GitHub Pages actions]"| siteI
    siteI -->|"Delivers the files using<br/>[HTTPS]"| webI
    webI -->|"Saves progress using<br/>[localStorage API]"| storeI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4artifact fill:#ffffff,stroke:#438dd5,color:#000000,stroke-dasharray:3 3
    class deployI,webI,storeI,localI c4container
    class siteI c4artifact
    style runner fill:none,stroke:#444444
    style pagesNode fill:none,stroke:#444444
    style device fill:none,stroke:#444444
    style localDev fill:none,stroke:#444444
```

The artifact class is the dashed box: the uploaded repository root.

## Environments

| Environment | How it is reached | Source |
|-------------|-------------------|--------|
| Local | `python3 -m http.server 8000` from the repository root, then `http://localhost:8000/`. Or open `index.html` directly. | `README.md` |
| Production | GitHub Pages, deployed by the workflow on each push to `main` or on manual dispatch. The address is given in `README.md`. | `.github/workflows/deploy-pages.yml` |

## Notes

- The deploy uploads the whole repository root (`path: "."`), so the root notes and `.claude/launch.json` are published with the site (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-01).
- The workflow declares no secrets and no environment variables.

**Evidence:** `.github/workflows/deploy-pages.yml`, `README.md`, `.claude/launch.json`
