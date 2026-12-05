# 12. Glossary

## Study guide terms

| Term | Meaning in this repository |
|------|----------------------------|
| Section | One of 22 topics. Has a number, a title, blocks and Q&A cards. |
| Block | One piece of section content: paragraph, subheading, list, code, callout or table. |
| Q&A card | A question and answer pair. Can be ticked as "I can answer this". |
| Mastered | A section checkbox the learner ticks when they feel ready on the whole section. |
| Progress | The share of all sections and cards that are ticked, shown as a percentage. |
| Tier badge | The label that goes with the progress percentage: Novice, Apprentice, Intermediate, Advanced or WordPress Master. |
| Flashcard mode | A mode where answers are hidden until the learner reveals them. |
| Table of contents | The sidebar list of sections. It is also the mobile navigation drawer. |
| Scroll-spy | Highlighting of the table-of-contents entry for the section on screen. |
| Checklist | The set of section and card checkboxes, taken together. |

## Technical terms

| Term | Meaning |
|------|---------|
| arc42 | The architecture documentation template used in `docs/architecture/`. |
| ADR | Architecture decision record. A numbered file in `docs/adr/`. |
| RTM | Requirements traceability matrix. See `docs/requirements/traceability-matrix.md`. |
| Mermaid | Diagram text format that GitHub renders inside Markdown. |
| Local storage | Browser storage that keeps key-value text per site on one device. |
| Clipboard API | Browser interface used to copy text. |
| IntersectionObserver | Browser interface that reports when an element enters the screen. Used by scroll-spy. |
| GitHub Pages | GitHub hosting for static files. |
| GitHub Actions | GitHub's automation service. Runs the deploy workflow. |
| File scheme | Opening a page straight from disk, without a server. |
| Tokenizer | A function that splits code into labelled pieces for colouring. |
| `.nojekyll` | An empty file that tells GitHub Pages not to run Jekyll on the site. |

## WordPress terms used in the content

| Term | Meaning |
|------|---------|
| Hook (action, filter) | Points where WordPress runs your code. An action does something; a filter changes and returns a value. |
| The Loop | The PHP pattern that runs through the posts of the main query. |
| Template hierarchy | The order in which WordPress picks a theme template file. |
| Custom post type (CPT) | A content type beyond posts and pages. |
| Nonce | A token that proves a request came from a legitimate page. |
| Capability | A permission such as `edit_posts`, checked with a user-capability function. |
| Transient | A cached value with an expiry time. |
| WP-Cron | WordPress's scheduler, which runs on page visits. |
| Multisite | One WordPress install that runs several sites. |
| Block editor (Gutenberg) | The default block-based content editor. |
