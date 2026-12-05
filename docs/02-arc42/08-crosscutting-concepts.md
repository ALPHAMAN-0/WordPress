# 8. Crosscutting concepts

This section describes the ideas that apply across the code: the content model, output escaping, persistence, state, theme and accessibility.

## Content model

Each section in `assets/js/data.js` is an object with these fields: `id`, `number`, `title`, `blocks` and `qa`.

| Block `type` | Fields | Rendered as |
|--------------|--------|-------------|
| `p` | `text` | Paragraph |
| `subhead` | `text` | Smaller heading |
| `list` | `items`, optional `ordered` | Bulleted or numbered list |
| `code` | `lang`, `code` | Highlighted code block with Copy button |
| `callout` | `variant` (`warn` or `tip`), `text` | Coloured box |
| `table` | `headers`, `rows` | Table |

Each `qa` entry has `q` and `a`. Section ids are used as anchors and as keys in saved state. The file holds 22 sections and about 100 Q&A cards.

## Rendering and escaping

- Text goes through `fmt` in `assets/js/app.js`, which escapes HTML first and then adds bold, italic and code markup.
- Code goes through `escapeHtml` in `assets/js/highlight.js`, which escapes `&`, `<` and `>` before adding token spans.
- Section titles and the intro use the same escaping function.
- The content is written by the maintainer, so it is trusted. There is no user-generated content. See R-11 in [§11](11-risks-and-technical-debt.md).

## Persistence

- One key in local storage (`wp-mastery:v1`) holds a JSON object with checks, theme and flashcard flag. The key name carries a version suffix.
- Every read and write is wrapped in `try`/`catch`. If storage is blocked, the app keeps the state in memory for the page session.
- Saved checks are keys of the form `sec:<section id>` or `qa:<section id>:<index>`. A removed section leaves orphan keys that are never read again.

## State and events

- One state object in the app. Each change saves the whole object, then updates the affected DOM nodes.
- Events are attached once to the sections container (delegation), so re-rendering does not need new listeners.

## Theme

- The root element's `data-theme` attribute selects the colour variables in `assets/css/styles.css`.
- The first visit follows the operating system's dark-mode setting. After that, the saved choice wins.

## Authentication and authorisation

Not applicable: the site has no users, logins or protected pages.

## Validation

Not applicable for user input: the only inputs are checkboxes, buttons and the search box. The search box is trimmed and lowercased. No form is submitted.

## Error handling and logging

- Storage and clipboard failures are caught and ignored, with a fallback where one exists.
- There is no logging. The app exposes one debugging object on `window` (`__WPM`) that holds the state.

## Internationalisation

Not applicable as a feature: the page language is `en` (`index.html`) and all text is English. The interface strings are written directly in `app.js`.

## Accessibility hooks

- A skip link, labelled buttons and checkboxes, a `progressbar` role with values, and an `aria-live` region for copy feedback (`index.html`, `assets/js/app.js`).
- The reduced-motion preference is respected in CSS: scroll behaviour and transitions are switched off. Print styles hide controls and show answers.
- No automated accessibility check exists.

## Styling

Colours, radii and fonts are CSS custom properties in `:root` and `html[data-theme="dark"]` in `assets/css/styles.css`. Fonts are system fonts; no web fonts are loaded.

Related: [§10 quality requirements](10-quality-requirements.md), [ADR-0003](../04-adr/0003-content-in-single-data-file.md), [ADR-0005](../04-adr/0005-progress-in-browser-local-storage.md).

**Evidence:** `assets/js/app.js`, `assets/js/data.js`, `assets/js/highlight.js`, `assets/css/styles.css`, `index.html`
