# Requirements traceability matrix

The requirements come from two places: the feature list and deploy and run steps in `README.md`, and behaviour that the code shows but the README does not list (marked `Inferred from code`). No issues, user stories or requirement documents exist in the repository. The matrix was traced against commit `1ebd25d`. Rows FR-01 to FR-12 and NFR-01 to NFR-06 keep their meaning from the earlier matrix of 2026-12-05. FR-13 and FR-14 were added on 2026-12-06.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Show all 22 study sections on one page, rendered from the content file. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-content-in-single-data-file.md) | `assets/js/data.js`, `assets/js/app.js`, `index.html` | None (no automated test) | Implemented |
| FR-02 | Provide a table of contents that jumps to each section, highlights the section on screen, and opens as a drawer on small screens. | `README.md` | [§6](../02-arc42/06-runtime-view.md), [C4 Level 3](../03-c4-model/03-component.md) | `assets/js/app.js`, `assets/css/styles.css` | None (no automated test) | Implemented |
| FR-03 | Let the learner mark each section "Mastered" and each question "I can answer this", and keep the marks between visits. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0005](../04-adr/0005-progress-in-browser-local-storage.md) | `assets/js/app.js` | None (no automated test) | Implemented |
| FR-04 | Show overall progress as a percentage, a count of mastered sections, and a mastery tier badge. | `README.md` | [§6](../02-arc42/06-runtime-view.md) | `assets/js/app.js`, `index.html` | None (no automated test) | Implemented |
| FR-05 | Search concepts, code and questions live as the learner types. | `README.md` | [§6](../02-arc42/06-runtime-view.md) | `assets/js/app.js`, `index.html` | None (no automated test) | Implemented |
| FR-06 | Flashcard mode hides all answers until the learner reveals each one. | `README.md` | [§6](../02-arc42/06-runtime-view.md) | `assets/js/app.js`, `assets/css/styles.css` | None (no automated test) | Implemented |
| FR-07 | Offer dark and light themes, saved between visits. Start from the system setting. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md) | `assets/js/app.js`, `assets/css/styles.css` | None (no automated test) | Implemented |
| FR-08 | Show syntax-highlighted code with a one-click copy button. | `README.md` | [ADR-0006](../04-adr/0006-in-house-syntax-highlighter.md) | `assets/js/highlight.js`, `assets/js/app.js` | None (no automated test) | Implemented |
| FR-09 | Let the learner reset all saved progress after a confirmation prompt. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md) | `assets/js/app.js` | None (no automated test) | Implemented |
| FR-10 | Deploy the site to GitHub Pages on every push to `main`. The README's deploy steps should match this. | `README.md` (deploy section), `.github/workflows/deploy-pages.yml` | [§7](../02-arc42/07-deployment-view.md), [ADR-0004](../04-adr/0004-deploy-with-github-pages-workflow.md) | `.github/workflows/deploy-pages.yml` | None (no automated test) | Partial |
| FR-11 | Run locally with any static server, or by opening `index.html` directly. | `README.md` | [§7](../02-arc42/07-deployment-view.md) | `index.html`, `assets/js/app.js` | None (no automated test) | Unverified |
| FR-12 | Add a new section by editing only the content file. | `README.md` | [§2](../02-arc42/02-architecture-constraints.md), [ADR-0003](../04-adr/0003-content-in-single-data-file.md) | `assets/js/data.js`, `assets/js/app.js` | None (no automated test) | Implemented |
| FR-13 | Show, for each section, how many of its Q&A cards the learner has ticked, and show the same count on the card group. | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [C4 Level 3](../03-c4-model/03-component.md) | `assets/js/app.js` | None (no automated test) | Implemented |
| FR-14 | Show an intro with the title, the tagline and a "How to use this guide" list, taken from the content file. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `assets/js/data.js`, `assets/js/app.js` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | No build step, no runtime dependencies, no external CDNs. | `README.md` | [§2](../02-arc42/02-architecture-constraints.md), [ADR-0002](../04-adr/0002-plain-static-web-stack.md) | `index.html`, `assets/css/styles.css`, `assets/js/app.js` | None (no automated test) | Implemented |
| NFR-02 | The site works when opened from the file scheme, with no server. | `README.md` | [§3](../02-arc42/03-context-and-scope.md), [ADR-0003](../04-adr/0003-content-in-single-data-file.md) | `index.html`, `assets/js/data.js` | None (no automated test) | Unverified |
| NFR-03 | Text is escaped before it is turned into HTML. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `assets/js/app.js`, `assets/js/highlight.js` | None (no automated test) | Implemented |
| NFR-04 | Learner data stays in the browser. The code makes no network request for it. | Inferred from code (footer text in `index.html`) | [ADR-0005](../04-adr/0005-progress-in-browser-local-storage.md) | `assets/js/app.js` | None (no automated test) | Implemented |
| NFR-05 | Basic accessibility: skip link, labelled controls, progress bar role, live region for feedback. Not audited. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `index.html`, `assets/js/app.js` | None (no automated test) | Partial |
| NFR-06 | Respect reduced-motion settings, and provide print styles that show all answers. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `assets/css/styles.css` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 20 (14 FR, 6 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 16 / 2 / 0 / 2 / 0 |

## Gaps

### Requirements without automated tests

All 20 rows. No test file, test runner or lint configuration exists.

### Partial or unverified requirements

- **FR-10**: the README says to deploy from a branch, but the workflow uses the GitHub Pages action. Which source Pages actually uses needs a check in the repository settings.
- **NFR-05**: accessibility has not been audited with a tool or a screen reader.
- **FR-11** and **NFR-02**: need a browser and a running page to confirm.

### Documented features missing from the code

None found. Every feature listed in the README has matching code. The CSS also has one unused rule (see [§11](../02-arc42/11-risks-and-technical-debt.md), R-07), which does not affect any requirement.
