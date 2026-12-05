# Architecture (arc42)

This folder holds the architecture of the WordPress study guide in the arc42 structure, one file per section.

The site is a static, interactive study guide. It is plain HTML, CSS and browser JavaScript with no build step. The content lives in one data file and is rendered by one script. Learner progress is stored in the browser. A GitHub Actions workflow publishes the repository to GitHub Pages.

| Section | File | Covers |
|---------|------|--------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Purpose, features, quality goals, stakeholders |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Technical, organisational and convention constraints |
| 3 | [Context and scope](03-context-and-scope.md) | Business and technical context, context diagram |
| 4 | [Solution strategy](04-solution-strategy.md) | Key technology and structure choices |
| 5 | [Building block view](05-building-block-view.md) | Main files and their roles, app internals |
| 6 | [Runtime view](06-runtime-view.md) | Page load, progress, search, copy |
| 7 | [Deployment view](07-deployment-view.md) | Run locally, GitHub Pages deploy |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Content model, escaping, persistence, theme, accessibility |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Index of all ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Risks with suggested mitigations |
| 12 | [Glossary](12-glossary.md) | Study, technical and WordPress terms |

Decision records are in [`docs/adr/`](../adr/README.md). Requirements are in the [traceability matrix](../requirements/traceability-matrix.md).
