# ADR-0005: Store learner progress in the browser's local storage

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is unknown.

## Context
The learner ticks off sections and questions, and chooses a theme and a flashcard mode. The site has no login and no server. The footer of `index.html` says "Progress is saved only in this browser", and the README says progress "persists across visits on that device".

## Decision
We keep all learner state in `localStorage` under one versioned key. The state holds the checkmarks, the theme and the flashcard flag. Reads and writes are wrapped in `try`/`catch`, so the app still works in memory if storage is blocked.

## Alternatives Considered
### Alternative 1: Accounts with a server-side store
- **Pros**: Progress follows the learner across devices.
- **Cons**: Needs a backend, authentication and data protection.
- **Why not**: No backend exists and the site is static (inferred).

### Alternative 2: Cookies
- **Pros**: Also available in the browser without a server.
- **Cons**: Sent with every request and limited in size.
- **Why not**: Not stated (inferred). Storage is only read by the page's own script.

## Consequences
### Positive
- No personal data leaves the browser. The code makes no network calls for progress.
- Works offline once the page is loaded.
### Negative
- Progress is per browser and per device. Clearing site data erases it, and there is no export.
### Risks
- A future change to the state shape needs a new storage key version, or old saved data may be read wrongly.
