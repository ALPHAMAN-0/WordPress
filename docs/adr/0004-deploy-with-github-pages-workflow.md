# ADR-0004: Deploy the static files to GitHub Pages with a GitHub Actions workflow

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is unknown.

## Context
The site has no server, so it must be hosted as static files. The workflow `.github/workflows/deploy-pages.yml` runs on every push to `main` and on manual dispatch. It checks out the repository, uploads the whole root (`path: "."`) as a Pages artifact, and deploys it with the Pages deploy action (version 4). The README, however, describes the older method, "Deploy from a branch".

## Decision
We publish the site with the GitHub Pages deploy actions, run from `.github/workflows/deploy-pages.yml`. The workflow needs only the `contents`, `pages` and `id-token` permissions and uses no secrets.

## Alternatives Considered
### Alternative 1: Deploy from a branch and folder (the method in the README)
- **Pros**: No workflow file needed. Pages serves the branch directly.
- **Cons**: Every file in the chosen folder is published as-is, with no step in between.
- **Why not**: Not stated (inferred). The workflow method is what the repository currently uses.

### Alternative 2: Another static host (for example a hosting platform with its own build)
- **Pros**: Preview deployments and custom headers.
- **Cons**: A second account and configuration to manage.
- **Why not**: Not stated in the repository (inferred).

## Consequences
### Positive
- Deploys run automatically on every push to `main`, with one deploy at a time (`concurrency` group `pages`).
- No deploy secrets are stored in the repository.
### Negative
- The whole repository root is published, not only the site files. See the risks in [§11](../architecture/11-risks-and-technical-debt.md).
- The README's deploy steps no longer match the workflow.
### Risks
- Pages must use "GitHub Actions" as its source for this workflow to deploy (inferred from the use of the Pages deploy action). If the source is set to a branch, the workflow's output is not what is served.
- Actions are pinned by version tag, not by commit hash.
