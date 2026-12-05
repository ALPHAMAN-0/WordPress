# 7. Deployment view

This section describes how the site is built, run and published.

## Build

Not applicable: there is no build step. The files in the repository are the deployed files. No package manager, bundler or compiler is used (see [ADR-0002](../04-adr/0002-plain-static-web-stack.md)).

## Run locally

Either option works. The README gives both.

1. From the repository root, run `python3 -m http.server 8000`, then open `http://localhost:8000/`.
2. Or double-click `index.html`. The scripts are plain script tags, so this works from the file scheme.

## Hosting: GitHub Pages

The live address is given in `README.md`. The workflow `.github/workflows/deploy-pages.yml` does the deploy. The diagram is in [C4 deployment](../03-c4-model/05-deployment.md).

```mermaid
flowchart LR
  push["Push to main or manual run"]
  co["Checkout repository"]
  cfg["Configure Pages"]
  up["Upload root folder as Pages artifact"]
  dep["Deploy to GitHub Pages"]
  site["Live static site"]

  push --> co --> cfg --> up --> dep --> site
```

| Workflow setting | Value |
|------------------|-------|
| Trigger | Push to `main`, or manual dispatch |
| Permissions | `contents: read`, `pages: write`, `id-token: write` |
| Concurrency | One deploy at a time, group `pages`, newer runs cancel older ones |
| Uploaded path | `.` (the whole repository root) |
| Secrets used | None |
| Environment | `github-pages` |

The README's deploy steps ("Deploy from a branch") do not match this workflow. See [ADR-0004](../04-adr/0004-deploy-with-github-pages-workflow.md) and [§11](11-risks-and-technical-debt.md).

## Configuration

The site reads no environment variables and no configuration files at run time. Its only persistent settings are the browser's saved theme and progress.

## Infrastructure

Not applicable: no servers, containers, databases or cloud resources are defined in the repository. There is no Dockerfile or compose file.

Related: [§3 context](03-context-and-scope.md).

**Evidence:** `README.md`, `.github/workflows/deploy-pages.yml`, `.nojekyll`, `index.html`
