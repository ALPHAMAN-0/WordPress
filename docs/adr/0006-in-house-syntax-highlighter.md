# ADR-0006: Use a small in-house syntax highlighter instead of a library

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is unknown.

## Context
The guide has many code samples in PHP, JavaScript, SQL, CSS, JSON, Bash and plain text. The README promises no dependencies and no external CDNs (see ADR-0002). The header of `assets/js/highlight.js` describes it as a "Tiny dependency-free syntax highlighter".

## Decision
We use `assets/js/highlight.js`, a short tokenizer. For each language it runs one combined regular expression and wraps each match in a span with a `tok-` class. The output is HTML-escaped first.

## Alternatives Considered
### Alternative 1: A highlighting library loaded from a CDN
- **Pros**: Many languages and themes, maintained by others.
- **Cons**: An external request, which breaks the no-CDN rule.
- **Why not**: The README rules out external CDNs.

### Alternative 2: A highlighting library copied into the repository
- **Pros**: Full language support, no external request.
- **Cons**: Large vendored file, and it adds a dependency to maintain.
- **Why not**: (inferred) The repository has no vendored code.

## Consequences
### Positive
- About 130 lines, no dependencies, and output is escaped by design.
- Colours come from CSS variables, so light and dark themes both work.
### Negative
- Only six languages are known (php, js, sql, css, json, bash). Other languages render as escaped plain text.
- Regular expressions approximate the grammar. Some edge cases (for example nested strings) may colour wrongly.
### Risks
- The highlighter is maintained in-house, so bugs are fixed here and nowhere else.
