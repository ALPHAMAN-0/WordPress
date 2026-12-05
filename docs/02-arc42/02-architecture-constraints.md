# 2. Architecture constraints

This section lists the limits that the design must respect.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Plain HTML, CSS and browser JavaScript only. No framework, no build step, no package manifest. | `README.md`, `ARCHITECTURE.md`, no `package.json` in the repository |
| No runtime dependencies and no external CDNs. Every asset is a local file. | `README.md`, `index.html`, `assets/css/styles.css` |
| Must work when `index.html` is opened from disk (file scheme). Content is inlined in a script, not fetched. | `README.md`, `assets/js/data.js` |
| Hosted on GitHub Pages. `.nojekyll` must stay so that `assets/` is served unchanged. | `README.md`, `.nojekyll`, `CLAUDE.md` |
| Progress is stored in the browser only (`localStorage`). There is no backend. | `assets/js/app.js`, `index.html` |
| Scripts load in a fixed order: data, highlighter, then app. | `index.html` |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| One repository, public on GitHub, maintained by one owner. | Repository settings are outside the files (inferred from the single history). |
| Deploys run from pushes to `main`. | `.github/workflows/deploy-pages.yml` |
| No test suite or lint configuration exists. | No such files in the repository. |

## Conventions

| Convention | Background / evidence |
|------------|-----------------------|
| All study content goes in `assets/js/data.js` as section objects with `blocks` and `qa` arrays. | `README.md`, `CLAUDE.md` |
| Section `id` values are kebab-case and unique. Sections are numbered 1 to 22. | `assets/js/data.js` |
| Prose fields support inline `` `code` ``, `**bold**` and `*italic*` only. | `assets/js/data.js` header, `assets/js/app.js` (`fmt`) |
| Code fields are template literals. Backslashes are doubled. | `assets/js/data.js` header |
| Do not add a build step or new dependencies. | `CLAUDE.md` |
| Do not remove `.nojekyll`. | `CLAUDE.md` |

Related: [§4 solution strategy](04-solution-strategy.md), [§8 crosscutting concepts](08-crosscutting-concepts.md), [ADR-0002](../04-adr/0002-plain-static-web-stack.md).

**Evidence:** `README.md`, `CLAUDE.md`, `index.html`, `assets/js/data.js`, `.nojekyll`, `.github/workflows/deploy-pages.yml`
