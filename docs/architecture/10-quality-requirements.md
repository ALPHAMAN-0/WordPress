# 10. Quality Requirements

## Quality tree

- **Usability**
  - Learner finds a topic quickly (table of contents, search)
  - Learner tests recall (flashcards, per-question checkboxes)
  - Learner reads comfortably (dark mode, responsive layout, print styles)
- **Maintainability**
  - Content edits stay in one file (ADR-0003)
  - No build chain to maintain (ADR-0002)
- **Portability**
  - Works from the file scheme and from a static server
  - Works in modern desktop and mobile browsers (inferred from the APIs used: Clipboard, IntersectionObserver, localStorage)
- **Privacy**
  - Learner data stays in the browser (ADR-0005)
- **Accessibility**
  - Keyboard and screen-reader hooks are present (see [§8](08-crosscutting-concepts.md))

## Quality scenarios

The scenarios below describe what the code is designed to do. No test or measurement exists in the repository, so none of them is verified.

| ID | Quality | Scenario | Verified by |
|----|---------|----------|-------------|
| QS-01 | Maintainability | A maintainer adds a new section by adding one object to the data file. The table of contents, checklist, progress and search then include it without other edits. | None (no automated test). Checked by reading `assets/js/app.js`. |
| QS-02 | Usability | A learner types a word in the search box. Sections and questions that do not contain it are hidden within one input event. | None (no automated test). |
| QS-03 | Privacy | A learner ticks several questions. The data is saved only in local storage, and the code makes no network request for it. | None (no automated test). Checked by reading `assets/js/app.js`. |
| QS-04 | Portability | A learner double-clicks `index.html` and sees all 22 sections with no server. | None (no automated test). Checked by reading `index.html`. |
| QS-05 | Security | A code sample containing `<script>` text is displayed as text, not run. | None (no automated test). Checked by reading `assets/js/highlight.js`. |

## Not measured
There are no performance figures, page-weight budgets or accessibility scores in the repository. None are given here.

See also: [requirements traceability matrix](../requirements/traceability-matrix.md).
