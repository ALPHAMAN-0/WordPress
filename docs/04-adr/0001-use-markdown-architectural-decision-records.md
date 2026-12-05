---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

The site has several design choices that are not written down anywhere in the code: no build step, one content file, browser-only progress storage, and a GitHub Pages deploy. A new contributor would have to guess the reasons. The repository had no decision records before the documentation set was added. How should decisions be recorded so they stay next to the code and are easy to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs in a single flat folder
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, changes in the same commit or pull request as the code, and has a known structure that records the options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Good, because accepted records are never rewritten, so the history of a decision stays visible.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change that alters the architecture comes with a new ADR (or a status change on an old one), and the [ADR index](README.md) lists every record. Reviewers check this with the checklist in [01-docs-as-code](../01-docs-as-code/README.md).

## Pros and Cons of the Options

### MADR in `docs/04-adr/`

* Good, because the template is public and widely used.
* Good, because the options and their trade-offs are part of the record.
* Bad, because the template is longer than a one-paragraph note.

### Nygard-style ADRs

* Good, because the format is short: context, decision, consequences.
* Bad, because the options that were rejected are not recorded in a fixed place (inferred).

### A wiki page outside the repository

* Good, because it is easy to edit in a browser.
* Bad, because it is not versioned with the code and can drift from it (inferred).

### No written records

* Good, because nothing extra to write.
* Bad, because the reasons behind the design are lost, and new contributors have to guess them.

## More Information

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. It was rewritten in MADR form on 2026-12-06. The format is the one described in the [MADR project](https://adr.github.io/madr/). Evidence: commit `1ebd25d` (adds `docs/`), `docs/04-adr/`. The earlier decisions (0002 to 0006) were backfilled from the code and their git history; see the [ADR index](README.md).
