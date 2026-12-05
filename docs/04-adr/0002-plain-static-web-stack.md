---
status: accepted
date: 2026-07-09
decision-makers: project maintainers
---

# Plain HTML, CSS and JavaScript with no build step

## Context and Problem Statement

The site is a static study guide for GitHub Pages. The README says it has "No build step, no dependencies, no external CDNs" and that `index.html` also works when opened directly from disk. The repository has no package manifest, lock file, bundler or transpiler configuration. The file `.nojekyll` turns off Jekyll processing on Pages. Which technology should the site use so that it stays easy to view and edit?

## Decision Drivers

* Viewing the site needs nothing to install.
* The site must open from the file scheme and from any static server.
* Maintenance effort should stay low for one maintainer.

## Considered Options

* Plain HTML, CSS and browser JavaScript, with no build step (chosen)
* Single-page app with a framework and a bundler
* Static site generator with Markdown content
* Server-side app with a database

## Decision Outcome

Chosen option: "Plain HTML, CSS and browser JavaScript, with no build step", because the README rules out a build step and dependencies, and the site must run from disk. The scripts load as classic script tags in a fixed order: `assets/js/data.js`, then `assets/js/highlight.js`, then `assets/js/app.js`. There is no bundler, package manager or transpiler.

### Consequences

* Good, because nothing needs to be installed to view or edit the site.
* Good, because the site runs from `file://` and from any static server.
* Bad, because there are no modules, types or linter, and the app logic is one file of about 440 lines.

### Confirmation

The repository has no `package.json`, lock file or bundler configuration, and `index.html` loads the three scripts with plain script tags. A new package manifest or build config would contradict this decision and needs a new ADR.

## Pros and Cons of the Options

### Single-page app with a framework and a bundler

* Good, because components, state handling and tooling come out of the box.
* Bad, because it needs a build step and dependencies, and the built output may not open from disk.
* Neutral, because the README rules out a build step and dependencies, which is the main reason it was not chosen (inferred for the framework choice).

### Static site generator with Markdown content

* Good, because content could be written as Markdown files.
* Bad, because the generator must run before every deploy (inferred).

### Server-side app with a database

* Good, because progress could sync across devices.
* Bad, because a server and a database must be run, secured and paid for (inferred). The repository has no server code, database or hosting configuration, and progress stays in the browser (see [ADR-0005](0005-progress-in-browser-local-storage.md)).

## More Information

Backfilled on 2026-12-06 from the code and its git history. Evidence: `index.html`, `assets/js/app.js`, `assets/js/data.js`, `assets/js/highlight.js`, `assets/css/styles.css`, `.nojekyll`, first added in commit `46fb948` (2026-07-09). The original reasoning was not recorded; points marked (inferred) are reconstructed. Related: [ADR-0003](0003-content-in-single-data-file.md), [ADR-0004](0004-deploy-with-github-pages-workflow.md).
