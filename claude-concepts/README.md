# Claude concepts

Short Q&A-style notes on how Claude and Claude Code work: surfaces, sessions, setup and gotchas. One topic per file, numbered in the order they were written.

| # | Note | Question it answers |
|---|---|---|
| 01 | [Where does Claude run?](01-where-claude-runs.md) | Which surfaces run locally vs on Anthropic's backend; is the desktop Code tab the same as terminal Claude Code |
| 02 | [Local vs cloud sessions](02-local-vs-cloud-sessions.md) | When to pick a local or a cloud Claude Code session |
| 03 | [AWS MCP: hosted connector vs local stdio bridge](03-aws-mcp-hosted-vs-local.md) | Why Claude lists two AWS MCP entries, whether both are genuine, how the local SigV4 bridge works, and why a local proxy is a common pattern |

## Adding a note

1. Create `NN-short-slug.md` with the next number.
2. Start with the question and a _Captured: <date>_ line (these products change fast).
3. Add a row to the table above and bump the **Last updated** date in the [top-level README](../README.md).
