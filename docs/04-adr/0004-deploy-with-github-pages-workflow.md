---
status: accepted
date: 2026-07-09
decision-makers: project maintainers
---

# Deploy the static files to GitHub Pages with a GitHub Actions workflow

## Context and Problem Statement

The site has no server, so it must be hosted as static files. The workflow `.github/workflows/deploy-pages.yml` runs on every push to `main` and on manual dispatch. It checks out the repository, uploads the whole root (`path: "."`) as a Pages artifact, and deploys it with the Pages deploy action (version 4). The README still describes an older method, "Deploy from a branch". How should the site be published?

## Decision Drivers

* The site is static, so only file hosting is needed.
* Deploys should run on their own when `main` changes.
* No secrets should be stored in the repository.

## Considered Options

* GitHub Pages deployed by a GitHub Actions workflow (chosen)
* GitHub Pages deployed from a branch and folder (the method in the README)
* Another static host, for example a hosting platform with its own build

## Decision Outcome

Chosen option: "GitHub Pages deployed by a GitHub Actions workflow", because the workflow deploys on each push to `main`, runs one deploy at a time, and needs only the `contents`, `pages` and `id-token` permissions with no secrets. The workflow is `.github/workflows/deploy-pages.yml`.

### Consequences

* Good, because deploys run automatically on every push to `main`, one at a time (`concurrency` group `pages`).
* Good, because no deploy secrets are stored in the repository.
* Bad, because the whole repository root is published, not only the site files (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-01).
* Bad, because the README's deploy steps no longer match the workflow.

### Confirmation

The workflow file uses `actions/configure-pages`, `actions/upload-pages-artifact` and `actions/deploy-pages`, and declares no `secrets:` values. The Pages source setting in the repository's settings must be "GitHub Actions" for this workflow to serve the site; that setting is not visible in the repository and needs a check (inferred).

## Pros and Cons of the Options

### Deploy from a branch and folder (the method in the README)

* Good, because no workflow file is needed, and Pages serves the branch directly.
* Bad, because every file in the chosen folder is published as it is, with no step in between (inferred).
* Neutral, because the repository does not state why this method was dropped (inferred: the workflow method is what it uses now).

### Another static host

* Good, because it offers preview deployments and custom headers (inferred).
* Bad, because a second account and configuration must be managed (inferred).

## More Information

Backfilled on 2026-12-06 from the code and its git history. Evidence: `.github/workflows/deploy-pages.yml` (first added in commit `bdf1cad`, 2026-07-09), `README.md` ("Deploy to GitHub Pages"). Actions are pinned to major version tags, not to commit hashes (see arc42 §11, R-05). The original reasoning was not recorded; points marked (inferred) are reconstructed.
