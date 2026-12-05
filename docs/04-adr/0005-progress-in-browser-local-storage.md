---
status: accepted
date: 2026-07-09
decision-makers: project maintainers
---

# Store learner progress in the browser's local storage

## Context and Problem Statement

The learner ticks off sections and questions, and chooses a theme and a flashcard mode. The site has no login and no server. The footer of `index.html` says "Progress is saved only in this browser", and the README says progress "persists across visits on that device". Where should this state be kept?

## Decision Drivers

* No personal data should leave the browser.
* The site has no backend.
* The site should keep working if storage is blocked.

## Considered Options

* Browser `localStorage` under one versioned key (chosen)
* Accounts with a server-side store
* Cookies

## Decision Outcome

Chosen option: "Browser `localStorage` under one versioned key", because the site has no server, and local storage keeps the data on the learner's device. The state holds the checkmarks, the theme and the flashcard flag. Reads and writes are wrapped in `try`/`catch`, so the app still works in memory if storage is blocked.

### Consequences

* Good, because no learner data leaves the browser, and the code makes no network call for it.
* Good, because the saved state works offline once the page is loaded (inferred).
* Bad, because progress is per browser and per device; clearing site data erases it, and there is no export.
* Bad, because a future change to the state shape needs a new storage key version, or old saved data may be read wrongly.

### Confirmation

`assets/js/app.js` defines one key (`wp-mastery:v1`) and calls `localStorage` only in `load` and `save`, both inside `try`/`catch`. No `fetch` or `XMLHttpRequest` call exists in the code.

## Pros and Cons of the Options

### Accounts with a server-side store

* Good, because progress follows the learner across devices.
* Bad, because it needs a backend, authentication and data protection (inferred). No backend exists and the site is static.

### Cookies

* Good, because they are available in the browser without a server.
* Bad, because they are sent with every request and are limited in size (inferred).

## More Information

Backfilled on 2026-12-06 from the code and its git history. Evidence: `assets/js/app.js` (the `KEY` constant and the `load` and `save` functions), `index.html` (footer), `README.md`, first added in commit `46fb948` (2026-07-09). The original reasoning was not recorded; points marked (inferred) are reconstructed.
