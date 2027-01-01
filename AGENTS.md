# AGENTS.md

Static recreation of the cgit web interface. Pure HTML/CSS — no build system, package manager, tests, linter, typecheck, or CI.

## Running locally

Any HTTP server works; no build step required:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
# or: npx http-server
# or: php -S localhost:8000
```

Open the generated URL in a browser. No services, env vars, or install steps needed.

## Structure

- All pages share one stylesheet: `style.css` (referenced as `style.css?v=3`).
- cgit-styled pages (`index.html`, `about.html`, `blog.html`, `refs.html`) use `<div id='cgit'>` + `<table class='tabs'>` navigation.
- `drift.html` uses a separate doc layout: `#main-wrapper`, `#navigation` (sticky sidebar), `#content-column`, `#contents`, `.code-box`.
- Active nav tab carries `class='active'`.
- Images: `cgit.png`, `logo.png`, `bitmap.svg` (root). `images/` dir is empty.
- No JavaScript is used; avoid adding it or any backend (the point is a static, Git-less interface).

## Conventions

- Derived from cgit (GPL v2). `LICENSE` is present; keep attribution intact. Do not add Git functionality — content is static placeholders.
- HTML style: single-quoted attributes, no trailing slash on void elements, `<div id='cgit'>` wrapper on pages.
- CSS: Gruvbox theme; edit `style.css` for visual changes.

## Git

- Branch: `master`. Remote: `origin` = `https://github.com/Patient1012/website`.
- Commit after any change; push when done (per repo git rules).

## Notes

- README references `ATTRIBUTION.md` and `COPYING.cgit`, but those files do not exist in the repo. Do not create them unless asked.
- No test/lint/CI tooling exists; there is no `npm test`, `make`, or equivalent command to run.
