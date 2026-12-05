# Spec-Driven Development

A living reference on spec-driven development (SDD) for AI coding agents: what it is, how the workflow runs, and what Anthropic and OpenAI recommend.

- **Page:** `spec-driven-dev/index.html` (served with GitHub Pages at `/spec-driven-dev/`)
- **Part of:** [coding-agents-playbook](../README.md)
- **Author:** Manas Mukherjee
- **First published:** 29 November 2026

## Structure

```
index.html              main page
assets/css/site.css     shared styles (use for every page)
pages/                  sub-pages, added over time (copy the masthead and layout from index.html)
notes/                  Markdown notes on related posts and articles (images in notes/images/)
```

## Notes

| Date | Note | Source |
|---|---|---|
| 2026-12-05 | [The 9 parts of an AI feature PRD](notes/ai-feature-prd.md) | LinkedIn post by Aman Goyal |

## Updating

1. Edit `index.html` or add a page under `pages/` that links `../assets/css/site.css`.
2. Bump the version pill and **Last updated** date in the masthead.
3. Add a row to the **Changelog** section.
4. Add new sources to **References** and cite them inline as `[n]`.

## Publishing

Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)`. The repo root holds `.nojekyll` and a landing `index.html`; this page is served at `<pages-url>/spec-driven-dev/`.
