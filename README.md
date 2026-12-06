# Coding Agents Playbook

Knowledge, tips, references and small POCs for working with AI coding agents: Claude Code, Codex and friends.

- **Author:** Manas Mukherjee
- **Last updated:** 6 December 2026

## POCs and explorations

Newest first.

| Project | Type | Status | Started | Summary |
|---|---|---|---|---|
| [claude-concepts](claude-concepts/) | Notes | Ongoing | 2026-12-06 | Q&A notes on Claude surfaces and sessions: where Claude runs, local vs cloud sessions, AWS MCP hosted vs local bridge. [Index](claude-concepts/README.md) |
| [spec-driven-dev](spec-driven-dev/) | Reference page (GitHub Pages) | v1.0 published | 2026-11-29 | What spec-driven development is, the workflow, and what Anthropic and OpenAI recommend. Plus notes, e.g. [9 parts of an AI feature PRD](spec-driven-dev/notes/ai-feature-prd.md). [README](spec-driven-dev/README.md) |

**Status values:** Idea · In progress · Published / Done · Ongoing (notes that keep growing) · Parked

## Ideas / backlog

- _Add ideas here before they become a folder._

## Layout

```
README.md            this tracker
index.html           GitHub Pages landing page (links to each published page)
.nojekyll            serve files as-is
spec-driven-dev/     SDD reference page + its assets
claude-concepts/     numbered Q&A notes on Claude / Claude Code
```

## Adding a new POC

1. Create a top-level folder with its own `README.md` (goal, setup, findings).
2. Add a row at the **top** of the table above (newest first) with status and start date.
3. If it has a web page, link it from `index.html`.
