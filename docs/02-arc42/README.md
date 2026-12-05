# arc42 architecture

The WordPress study guide is a static, interactive web page. It is plain HTML, CSS and browser JavaScript with no build step and no dependencies. The content lives in one data file and is rendered by one script. Learner progress is stored in the browser. A GitHub Actions workflow publishes the repository to GitHub Pages.

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Purpose, key features, top quality goals and stakeholders |
| 2 | [Architecture constraints](02-architecture-constraints.md) | No build, no dependencies, file-scheme support, GitHub Pages hosting |
| 3 | [Context and scope](03-context-and-scope.md) | The learner, the maintainer and the browser; the external interfaces |
| 4 | [Solution strategy](04-solution-strategy.md) | Choices of technology, structure, hosting and state, with their ADRs |
| 5 | [Building block view](05-building-block-view.md) | The main files and their roles, and the groups inside `app.js` |
| 6 | [Runtime view](06-runtime-view.md) | Page load, progress, search and copy |
| 7 | [Deployment view](07-deployment-view.md) | Running locally, and the GitHub Pages deploy |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Content model, escaping, persistence, theme, accessibility |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Index of all ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Risks with suggested mitigations |
| 12 | [Glossary](12-glossary.md) | Study, technical and WordPress terms |

## Quick tour

Read §1 for what the guide is, §3 for its context, §4 for the main choices and §5 for the files. The C4 diagrams are in [docs/03-c4-model](../03-c4-model/README.md). The decisions are in [docs/04-adr](../04-adr/README.md). The requirements and their status are in the [RTM](../05-rtm/README.md).
