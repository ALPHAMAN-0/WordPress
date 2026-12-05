# 9. Architecture Decisions

Every decision that shapes the system has a record in [`docs/adr/`](../adr/README.md). The index is the table below. The format and rules are in the [ADR index](../adr/README.md).

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](../adr/0002-plain-static-web-stack.md) | Plain HTML, CSS and JavaScript with no build step | accepted | unknown |
| [0003](../adr/0003-content-in-single-data-file.md) | Keep all study content in one JavaScript data file | accepted | unknown |
| [0004](../adr/0004-deploy-with-github-pages-workflow.md) | Deploy the static files to GitHub Pages with a GitHub Actions workflow | accepted | unknown |
| [0005](../adr/0005-progress-in-browser-local-storage.md) | Store learner progress in the browser's local storage | accepted | unknown |
| [0006](../adr/0006-in-house-syntax-highlighter.md) | Use a small in-house syntax highlighter instead of a library | accepted | unknown |

All records are backfilled from the code, so their dates are `unknown` except ADR-0001, which is the date this practice started. A decision that changes gets a new record. The old record is marked as superseded and is not rewritten.
