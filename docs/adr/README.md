# Architecture Decision Records

Each record is a numbered file that explains one decision, its alternatives and its consequences.
Format: Nygard style, see [ADR-0001](0001-record-architecture-decisions.md). Start from [template.md](template.md) for a new record.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](0002-plain-static-web-stack.md) | Plain HTML, CSS and JavaScript with no build step | accepted | unknown |
| [0003](0003-content-in-single-data-file.md) | Keep all study content in one JavaScript data file | accepted | unknown |
| [0004](0004-deploy-with-github-pages-workflow.md) | Deploy the static files to GitHub Pages with a GitHub Actions workflow | accepted | unknown |
| [0005](0005-progress-in-browser-local-storage.md) | Store learner progress in the browser's local storage | accepted | unknown |
| [0006](0006-in-house-syntax-highlighter.md) | Use a small in-house syntax highlighter instead of a library | accepted | unknown |

Rules: never rewrite an accepted record. To change a decision, add a new record and set the old one's status to `superseded by ADR-NNNN`.
