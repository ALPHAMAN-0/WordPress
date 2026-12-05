# Architecture Decision Records

This folder records the significant technical decisions of the WordPress study guide in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-plain-static-web-stack.md) | Plain HTML, CSS and JavaScript with no build step | accepted | 2026-07-09 |
| [0003](0003-content-in-single-data-file.md) | Keep all study content in one JavaScript data file | accepted | 2026-07-09 |
| [0004](0004-deploy-with-github-pages-workflow.md) | Deploy the static files to GitHub Pages with a GitHub Actions workflow | accepted | 2026-07-09 |
| [0005](0005-progress-in-browser-local-storage.md) | Store learner progress in the browser's local storage | accepted | 2026-07-09 |
| [0006](0006-in-house-syntax-highlighter.md) | Use a small in-house syntax highlighter instead of a library | accepted | 2026-07-09 |

Dates for 0002 to 0006 are the first git commit that added the code (see each record's More Information). ADR-0001 is dated by the commit that added this folder.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`. Numbers are never reused.
2. Fill it in with `status: proposed`. Add it in the same commit as the code change it describes.
3. Set `status: accepted` once the change is in `main`, add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one's status to `superseded by ADR-NNNN`. The content of the old ADR is not edited.
