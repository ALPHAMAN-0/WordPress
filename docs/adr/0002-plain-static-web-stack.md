# ADR-0002: Plain HTML, CSS and JavaScript with no build step

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is unknown.

## Context
The site is a static study guide for GitHub Pages. The README says it has "No build step, no dependencies, no external CDNs", and that `index.html` also works when opened directly from disk. The repository has no package manifest, lock file, bundler or transpiler config. The file `.nojekyll` turns off Jekyll processing on Pages.

## Decision
We write the site in plain HTML, CSS and browser JavaScript. The scripts load as classic script tags in a fixed order (`assets/js/data.js`, then `assets/js/highlight.js`, then `assets/js/app.js`). There is no bundler, package manager or transpiler.

## Alternatives Considered
### Alternative 1: Single-page app with a framework and bundler
- **Pros**: Components, state handling and tooling out of the box.
- **Cons**: Needs a build step and dependencies. Built output may not open from disk.
- **Why not**: The README rules out a build step and dependencies. (inferred for the framework choice)

### Alternative 2: Static site generator with Markdown content
- **Pros**: Content could be written as Markdown files.
- **Cons**: The generator must run before every deploy.
- **Why not**: Not stated in the repository (inferred). Content lives in one JavaScript file instead (see ADR-0003).

### Alternative 3: Server-side app with a database
- **Pros**: Progress could sync across devices.
- **Cons**: A server and database to run, secure and pay for.
- **Why not**: The repository has no server code, database or hosting config (inferred). Progress stays in the browser (see ADR-0005).

## Consequences
### Positive
- Nothing to install in order to view or edit the site.
- The site runs from `file://` and from any static server.
### Negative
- No modules, types or linter. The app logic is one file of about 440 lines.
### Risks
- Without tooling, syntax and rendering errors show up only when the page is opened in a browser.
