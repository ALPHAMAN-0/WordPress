---
status: accepted
date: 2026-07-09
decision-makers: project maintainers
---

# Keep all study content in one JavaScript data file

## Context and Problem Statement

The guide has 22 sections, each with prose blocks, code samples, tables and question-and-answer cards. The README and `ARCHITECTURE.md` describe `assets/js/data.js` as the single source of truth. The app builds the table of contents, progress counts and search index from that data. The site must also work from the file scheme, where browsers block `fetch` of local JSON files. Where should the study content live?

## Decision Drivers

* Adding or editing a section should need one edit.
* The site must work from the file scheme.
* No dependencies (see [ADR-0002](0002-plain-static-web-stack.md)).

## Considered Options

* One object in a global JavaScript data file (chosen)
* One Markdown file per section, parsed at runtime
* A JSON file loaded with `fetch`
* Content hard-coded in `index.html`

## Decision Outcome

Chosen option: "One object in a global JavaScript data file", because `assets/js/data.js` assigns all content to one global object, which works from the file scheme without a fetch. The rendering code in `assets/js/app.js` derives the table of contents, progress and search from this object, so adding a section needs no other edit.

### Consequences

* Good, because there is one place to edit content, and new sections appear in the table of contents, checklist, progress and search automatically.
* Good, because the site works from `file://`.
* Bad, because `assets/js/data.js` is about 940 lines and will keep growing, so merge conflicts are likely if two people edit it at once.
* Bad, because the content is JavaScript, so a missing comma breaks the whole site.

### Confirmation

`assets/js/data.js` defines `window.GUIDE` with a `sections` array of 22 objects, and `assets/js/app.js` reads `G.sections` for every view. Adding a section is checked by reading the code, because no automated test exists.

## Pros and Cons of the Options

### One Markdown file per section, parsed at runtime

* Good, because the content is easier to write and review as Markdown.
* Bad, because it needs a Markdown parser, which breaks the no-dependency rule (inferred).

### A JSON file loaded with `fetch`

* Good, because the data is separate from the code.
* Bad, because `fetch` of a local file fails under the file scheme, which the README promises works (inferred).

### Content hard-coded in `index.html`

* Good, because there is one file and no script.
* Bad, because the HTML would be very large and hard to search or edit (inferred).

## More Information

Backfilled on 2026-12-06 from the code and its git history. Evidence: `assets/js/data.js`, `assets/js/app.js` (header and the `G.sections` loops), `README.md` ("Editing the content"), first added in commit `46fb948` (2026-07-09). The original reasoning was not recorded; points marked (inferred) are reconstructed.
