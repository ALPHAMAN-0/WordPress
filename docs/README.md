# Documentation

This folder holds the project documentation for the WordPress study guide. It is written in the docs-as-code style: plain Markdown files in the repository, with Mermaid diagrams.

## What is here

| Folder or file | Holds |
|----------------|-------|
| [architecture](architecture/README.md) | Architecture in the arc42 structure, one file per section (12 sections). |
| [adr](adr/README.md) | Architecture decision records, numbered, with an index and a template. |
| [requirements](requirements/traceability-matrix.md) | The requirements traceability matrix: where each requirement is designed and built, and how it is verified. |

Outside this folder, the repository root has `README.md` (the user guide), `ARCHITECTURE.md` and `CLAUDE.md`. Those files predate this folder and are not part of it. For the code layout, see [§5 building blocks](architecture/05-building-block-view.md).

## Docs as code

- **Location**: docs live in the repository, next to the code they describe.
- **Format**: Markdown, with Mermaid diagrams that GitHub renders.
- **Same pull request**: a change to the code that changes its architecture, behaviour or requirements updates the docs in the same pull request.
- **Decisions**: a new architectural decision gets a new ADR. Never rewrite an accepted ADR. To change one, write a new ADR that supersedes it and mark the old one as superseded.
- **Requirements**: every new requirement gets a row in the traceability matrix, with its design, implementation and verification.
- **Links**: use relative links between docs files. Every path in backticks must exist in the repository.
- **Dates**: write `unknown` for a date that the repository does not show. Do not guess dates.
- **Secrets**: never put secret values, tokens or personal data in the docs. Name environment variables only.
