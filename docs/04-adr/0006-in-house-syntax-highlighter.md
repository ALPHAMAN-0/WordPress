---
status: accepted
date: 2026-07-09
decision-makers: project maintainers
---

# Use a small in-house syntax highlighter instead of a library

## Context and Problem Statement

The guide has many code samples in PHP, JavaScript, SQL, CSS, JSON and Bash. The README promises no dependencies and no external CDNs (see [ADR-0002](0002-plain-static-web-stack.md)). The header of `assets/js/highlight.js` describes it as a "Tiny dependency-free syntax highlighter". How should the code samples be coloured?

## Decision Drivers

* No dependencies and no external requests.
* The highlighter must escape its output.
* Code samples are short and in a few languages.

## Considered Options

* A small in-house tokenizer in `assets/js/highlight.js` (chosen)
* A highlighting library loaded from a CDN
* A highlighting library copied into the repository

## Decision Outcome

Chosen option: "A small in-house tokenizer", because it needs no dependency and no external request, and it covers the six languages the guide uses. For each language it runs one combined regular expression and wraps each match in a span with a `tok-` class. The output is HTML-escaped first.

### Consequences

* Good, because the file is about 130 lines, has no dependencies, and escapes its output by design.
* Good, because colours come from CSS variables, so light and dark themes both work.
* Bad, because only six languages are known (php, js, sql, css, json, bash); other languages render as escaped plain text.
* Bad, because regular expressions approximate the grammar, so some edge cases (for example nested strings) may be coloured wrongly.
* Bad, because the highlighter is maintained in-house, so bugs are fixed here and nowhere else.

### Confirmation

`assets/js/highlight.js` defines `SPECS` for exactly six languages, and `escapeHtml` runs before any `tok-` span is added. No library file is vendored in the repository.

## Pros and Cons of the Options

### A highlighting library loaded from a CDN

* Good, because it supports many languages and themes and is maintained by others.
* Bad, because it makes an external request, which breaks the no-CDN rule.

### A highlighting library copied into the repository

* Good, because it has full language support and makes no external request.
* Bad, because the vendored file is large and adds a dependency to maintain (inferred).

## More Information

Backfilled on 2026-12-06 from the code and its git history. Evidence: `assets/js/highlight.js` (`SPECS`, `highlight`, `escapeHtml`), first added in commit `46fb948` (2026-07-09). The original reasoning was not recorded; points marked (inferred) are reconstructed.
