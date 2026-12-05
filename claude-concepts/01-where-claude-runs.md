# Where does Claude run? Local vs Anthropic's backend

> **Question:** Which Claude surfaces run on my machine and which run on Anthropic's backend? Is the desktop app's Code tab the same as Claude Code in the terminal?
>
> _Captured: 5 December 2026. Product surfaces change often; re-check against the [Claude Code docs](https://code.claude.com/docs) when in doubt._

## Correction first

**Cowork was merged into Chat, not into Code.** Code stayed a separate tab.

## The key idea

**The model always runs on Anthropic's servers.** None of these surfaces runs Claude on your Mac.

What differs is **where the work happens**: where files are read, commands run and tools execute.

## Comparison

| Surface | Where the model runs | Where the work runs (files, commands, tools) | Access to your Mac |
|---|---|---|---|
| **claude.ai in a browser (Chat)** | Anthropic's servers | Anthropic's cloud (its own sandbox for code and files) | None, except files you upload |
| **Desktop app → Chat** (includes the former Cowork) | Anthropic's servers | Anthropic's cloud, **plus your Mac through the desktop app** for folders you add and the browser | Yes, for folders you connect |
| **Desktop app → Code, local session** | Anthropic's servers | **Your Mac:** reads and edits files, runs commands in your folders | Yes, the folder you open |
| **Desktop app → Code, cloud session** | Anthropic's servers | **A cloud workspace** (a Linux container at Anthropic) working on a clone of your GitHub repo | No direct access to local files; changes come back as a branch / PR |
| **`claude` in your terminal** (Claude Code CLI) | Anthropic's servers | **Your Mac,** in the folder where you start it | Yes, that folder, with your terminal's permissions |

## Is the desktop Code tab the same as terminal Claude Code?

**Yes.** It is the same Claude Code agent with a different window around it.

- The **terminal** version always works on your Mac.
- The **desktop app** can run a session either **locally** (on your Mac) or in a **cloud workspace**.

## Takeaway

- "Local" never means the model is local. It means the **tools, files and commands** are local.
- If a task needs your machine's sign-ins, CLIs or un-pushed files, it needs a local session. See [02 · Local vs cloud sessions](02-local-vs-cloud-sessions.md).
