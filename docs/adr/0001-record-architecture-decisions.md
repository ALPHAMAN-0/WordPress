# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the date this practice was adopted in this repository.

## Context
The site has several design choices that are not written down anywhere in the code: no build step, one content file, browser-only progress storage, and a GitHub Pages deploy. A new contributor would have to guess the reasons. The repository has no existing decision records.

## Decision
We record architecture decisions as numbered Markdown files in `docs/adr/`, using the Nygard format from adr.github.io. Accepted records are never rewritten; a changed decision gets a new record that supersedes the old one.

## Alternatives Considered
### Alternative 1: Keep decisions in the README or ARCHITECTURE.md
- **Pros**: One place, no new folder.
- **Cons**: The README is for users and the root ARCHITECTURE.md has no decision history. Old reasoning gets overwritten.
- **Why not**: Decisions need a dated, numbered history. (inferred)

### Alternative 2: Record decisions only in pull request descriptions
- **Pros**: Tied to the change that made the decision.
- **Cons**: Hard to find later, and the text is not versioned with the code.
- **Why not**: (inferred) Pull requests are not part of the repository files.

## Consequences
### Positive
- Each design choice has a numbered, reviewable record.
- Reviewers can see when a decision was superseded.
### Negative
- One more folder to keep in sync with the code.
### Risks
- Records can become stale if authors skip them. The rule in `docs/README.md` asks for a new record for each new architectural decision.
