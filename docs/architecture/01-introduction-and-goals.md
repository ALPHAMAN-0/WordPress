# 1. Introduction and Goals

## Purpose
WordPress Mastery is a static, interactive study guide for WordPress developer interview topics. It has 22 sections: architecture, directory layout, database schema, template hierarchy, themes, hooks, enqueuing, plugins, custom post types, meta, querying, security, AJAX, the REST API, caching, WP-Cron, roles, i18n, the block editor, multisite, coding standards and a rapid-fire Q&A cheat sheet.

The page says it is "a personal WordPress study companion" (footer of `index.html`).

## Key features
- All 22 sections on one page, with a table of contents and live search.
- A "Mastered" checkbox per section and an "I can answer this" checkbox per question.
- Progress: an overall percentage, a count of mastered sections and a tier badge.
- Flashcard mode that hides answers until revealed.
- Dark and light themes, syntax-highlighted code with copy buttons, print styles.
- Progress and theme are saved in the browser (see [ADR-0005](../adr/0005-progress-in-browser-local-storage.md)).

Source: `README.md`.

## Top quality goals

| Priority | Goal | Why it matters here |
|----------|------|---------------------|
| 1 | Easy to view and host | Opens from disk or any static host; no build (see [ADR-0002](../adr/0002-plain-static-web-stack.md)). |
| 2 | Easy to edit content | New sections need only an edit to one data file (see [ADR-0003](../adr/0003-content-in-single-data-file.md)). |
| 3 | Useful for self-testing | Checklist, flashcards and search support active recall. |
| 4 | Private by default | Progress stays in the browser; the code makes no network calls for learner data. |

These goals are inferred from the README and the code. They are not written down as priorities in the repository.

## Stakeholders

| Role | Interest |
|------|----------|
| Learner (main user) | Studies the content, tracks progress, self-tests. |
| Repository maintainer | Edits the content and the code, and deploys the site. |
| Reviewers of pull requests | Check content accuracy and code changes. |

Source for the roles: the README and the footer text (inferred for the stakeholder list).

See also: [requirements traceability matrix](../requirements/traceability-matrix.md).
