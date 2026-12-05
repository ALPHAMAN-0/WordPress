# 9. Architecture decisions

Every decision that shapes the system has a record in [`docs/04-adr/`](../04-adr/README.md). The table is the same as the ADR index.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-plain-static-web-stack.md) | Plain HTML, CSS and JavaScript with no build step | accepted | 2026-07-09 |
| [0003](../04-adr/0003-content-in-single-data-file.md) | Keep all study content in one JavaScript data file | accepted | 2026-07-09 |
| [0004](../04-adr/0004-deploy-with-github-pages-workflow.md) | Deploy the static files to GitHub Pages with a GitHub Actions workflow | accepted | 2026-07-09 |
| [0005](../04-adr/0005-progress-in-browser-local-storage.md) | Store learner progress in the browser's local storage | accepted | 2026-07-09 |
| [0006](../04-adr/0006-in-house-syntax-highlighter.md) | Use a small in-house syntax highlighter instead of a library | accepted | 2026-07-09 |

The dates for 0002 to 0006 are the first git commit that added the code, so they are the earliest evidence and not the date of the original decision. The format and rules are in the [ADR index](../04-adr/README.md).
