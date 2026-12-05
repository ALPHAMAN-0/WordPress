# ADR-0003: Keep all study content in one JavaScript data file

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is unknown.

## Context
The guide has 22 sections, each with prose blocks, code samples, tables and question-and-answer cards. The README and `ARCHITECTURE.md` say that `assets/js/data.js` is the single source of truth. The header of `assets/js/app.js` builds the table of contents, progress counts and search index from that data. The site must also work from the file scheme, where browsers block `fetch` of local JSON files.

## Decision
We store all guide content as one object assigned to a global in `assets/js/data.js`. The rendering code in `assets/js/app.js` derives the table of contents, progress and search from this object, so adding a section needs no other edit.

## Alternatives Considered
### Alternative 1: One Markdown file per section, parsed at runtime
- **Pros**: Content is easier to write and review as Markdown.
- **Cons**: Needs a Markdown parser, which breaks the no-dependency rule (ADR-0002).
- **Why not**: (inferred)

### Alternative 2: A JSON file loaded with fetch
- **Pros**: Data is separate from code.
- **Cons**: `fetch` of a local file fails under the file scheme, which the README promises works.
- **Why not**: (inferred from the README's `file://` promise)

### Alternative 3: Hard-code the content in `index.html`
- **Pros**: One file, no script.
- **Cons**: The HTML would be very large and hard to search or edit.
- **Why not**: (inferred)

## Consequences
### Positive
- One place to edit content. New sections appear in the table of contents, checklist, progress and search automatically.
- Works from `file://`.
### Negative
- `assets/js/data.js` is about 940 lines and will keep growing. Merge conflicts are likely if two people edit it at once.
- Content is JavaScript, so a missing comma breaks the whole site.
### Risks
- A malformed section stops rendering for every section, since the file is loaded as a single object. No validation step exists.
