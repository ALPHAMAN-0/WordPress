# 1. Introduction and goals

This section says what the study guide is for, what it does and which qualities matter most.

## Requirements overview

WordPress Mastery is a static, interactive study guide for WordPress developer interview topics. It has 22 sections: architecture, directory layout, database schema, template hierarchy, themes, hooks, enqueuing, plugins, custom post types, metadata, querying, security, AJAX, the REST API, caching, WP-Cron, roles, i18n, the block editor, multisite, coding standards and a rapid-fire Q&A cheat sheet. The full list of requirements is in the [RTM](../05-rtm/README.md).

Key features:

- All 22 sections on one page, with a table of contents and live search (FR-01, FR-02, FR-05).
- A "Mastered" checkbox per section and an "I can answer this" checkbox per question (FR-03).
- Progress: an overall percentage, a count of mastered sections, a tier badge and a per-section Q&A count (FR-04, FR-13).
- Flashcard mode that hides answers until revealed (FR-06).
- Dark and light themes, syntax-highlighted code with copy buttons, print styles (FR-07, FR-08, NFR-06).
- Progress and theme are saved in the browser (FR-03, NFR-04; see [ADR-0005](../04-adr/0005-progress-in-browser-local-storage.md)).

The page says it is "a personal WordPress study companion" (footer of `index.html`).

Evidence: `README.md`, `index.html`, `assets/js/data.js`, `assets/js/app.js`.

## Top quality goals

| Priority | Quality goal | Motivation | Requirement |
|----------|--------------|------------|-------------|
| 1 | Portability: easy to view and host | Opens from disk or any static host, and needs no build (see [ADR-0002](../04-adr/0002-plain-static-web-stack.md)). | [NFR-01](../05-rtm/README.md#non-functional-requirements), [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| 2 | Maintainability: easy to edit content | New sections need only an edit to one data file (see [ADR-0003](../04-adr/0003-content-in-single-data-file.md)). | [FR-12](../05-rtm/README.md#functional-requirements) |
| 3 | Usability: useful for self-testing | The checklist, flashcards and search support active recall (inferred). | [FR-02](../05-rtm/README.md#functional-requirements), [FR-05](../05-rtm/README.md#functional-requirements), [FR-06](../05-rtm/README.md#functional-requirements) |
| 4 | Privacy: learner data stays in the browser | The code makes no network call for learner data (see [ADR-0005](../04-adr/0005-progress-in-browser-local-storage.md)). | [NFR-04](../05-rtm/README.md#non-functional-requirements) |

The motivations for priorities 2 to 4 come from the README and the code, not from a written list of priorities (inferred).

## Stakeholders

| Role | Expectation |
|------|-------------|
| Learner (main user) | Studies the content, tracks progress and self-tests. |
| Maintainer | Edits the content and the code, and deploys the site. |
| Reviewer of changes | Checks content accuracy and code changes before they reach `main`. |

Roles come from the README and the footer text; the reviewer role is inferred.
