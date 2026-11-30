# Spec-Driven Development

A living reference on spec-driven development (SDD) for AI coding agents: what it is, how the workflow runs, and what Anthropic and OpenAI recommend.

- **Page:** `index.html` (served with GitHub Pages)
- **Author:** Manas Mukherjee
- **First published:** 29 November 2026

## Structure

```
index.html              main page
assets/css/site.css     shared styles (use for every page)
pages/                  sub-pages, added over time (copy the masthead and layout from index.html)
.nojekyll               serve files as-is (no Jekyll build)
```

## Updating

1. Edit `index.html` or add a page under `pages/` that links `../assets/css/site.css`.
2. Bump the version pill and **Last updated** date in the masthead.
3. Add a row to the **Changelog** section.
4. Add new sources to **References** and cite them inline as `[n]`.

## Publishing

Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)`.
