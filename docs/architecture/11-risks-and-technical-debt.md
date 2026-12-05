# 11. Risks and Technical Debt

Each risk comes from something seen in the repository. The mitigations are suggestions. None has been applied.

| ID | Risk or debt | Evidence | Severity (inferred) | Suggested mitigation |
|----|--------------|----------|---------------------|----------------------|
| R-01 | The deploy publishes the whole repository root, including root notes, component stub notes, the instructions file and a dev launch config. | `.github/workflows/deploy-pages.yml` uploads `path: "."`. The root contains `Instruction.md`, `ARCHITECTURE.md`, `CLAUDE.md`, several component stub notes ending in .md (for example `app.js.md`) and `.claude/launch.json`. The launch config contains a machine-specific absolute path. | Medium | Upload a dedicated folder (for example a `site` folder) containing only the site files, or add an exclusion step. Remove the machine-specific path from the committed launch config. |
| R-02 | The README's deploy steps do not match the workflow. | README "Deploy to GitHub Pages" says to deploy from a branch; the workflow uses the Pages deploy action. | Medium | Update the README to say that Pages uses GitHub Actions, or change the workflow. |
| R-03 | No automated tests or lint. Rendering, search and progress bugs are found only by hand. | No test files, no test configuration, no lint configuration. | Medium | Add a small browser smoke test that loads the page and checks the section count and a search. |
| R-04 | Progress is lost when browser data is cleared. There is no export. | `assets/js/app.js` saves only to local storage. | Low | Add an export and import of the saved state as a file. |
| R-05 | Actions are pinned to major version tags, not to commit hashes. | `.github/workflows/deploy-pages.yml` uses `@v4`, `@v5` and `@v3` tags. | Low | Pin each action to a full commit hash, with a comment for the version. |
| R-06 | The inline formatter applies italic before code spans. A `*` inside inline code can therefore be changed into italic markup. | Order of replacements in `fmt` in `assets/js/app.js`. Inferred from reading the code; not tested. | Low | Protect code spans first, then apply bold and italic. |
| R-07 | A CSS rule targets an element that does not exist. | `.flashcard-btn-label` in `assets/css/styles.css` has no matching element in `index.html`. | Low | Remove the unused rule. |
| R-08 | The whole guide depends on one data file. One malformed section breaks the render for every section. | `assets/js/data.js` is loaded as one object with no validation. | Medium | Add a validation script or a unit test for the data shape. |
| R-09 | Saved state keeps keys for removed sections. | `assets/js/app.js` writes keys by section and question id; nothing removes old keys. | Low | Prune unknown keys when loading. |
| R-10 | The app exposes its state on the global object for debugging. | `window.__WPM` set at the end of `assets/js/app.js`. | Low | Remove it or guard it behind a debug flag. |
| R-11 | Content trust: the rendering path turns content into HTML. It is safe only because the content is author-written. | `fmt` and `escapeHtml` escape text; `data.js` is trusted. | Low today, Medium if content ever comes from users | Keep content author-only. Review the escaping before any change that loads content from elsewhere. |

## Technical debt in the code
- Long single file for the app (about 440 lines), with several concerns in one closure.
- Hand-written highlighter that may colour some code edge cases wrongly (see [ADR-0006](../adr/0006-in-house-syntax-highlighter.md)).
- Duplicate notes in the root (`ARCHITECTURE.md` and the component stub notes) that can drift from this documentation set.
