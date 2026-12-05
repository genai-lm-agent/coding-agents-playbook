# Choosing a Claude Code session: local vs cloud

> **Question:** How do I decide between a local and a cloud Claude Code session?
>
> _Captured: 5 December 2026. Background: [01 · Where does Claude run?](01-where-claude-runs.md)_

## Rule of thumb

Choose by **where the things the task needs live**, and whether it must **keep running without your Mac**.

| Pick **local** when… | Pick **cloud** when… |
|---|---|
| The work needs **your Mac's tools and sign-ins**: AWS CLI profile, `aws-mcp`, Docker, kubectl, `.env` files | The work only needs **a GitHub repo** and a standard toolchain |
| It edits files in a local folder that isn't on GitHub (e.g. an Obsidian vault) | You want it to **keep running while your laptop sleeps** or is closed |
| You want to watch and approve each command in your own environment | You want **isolation**: experiments that shouldn't touch your machine |
| It needs network access only your Mac has (local servers, VPN) | You start or check work **from your phone** or another device |
| | You want several tasks running **in parallel** without slowing your Mac |

## Applied to my projects

| Project | Session type | Why |
|---|---|---|
| `aws-stack-for-agents` | **Local** | AWS sign-in, `aws-mcp`, Docker and kubectl are on the Mac |
| `agent-sandbox-experiments` | **Local** | Docker, OpenSandbox server, AWS for POC 4 |
| Obsidian vault | **Local** | The vault lives on the Mac; Obsidian syncs it |
| Repo-only work (READMEs, docs, a GitHub Actions workflow) | **Cloud** is fine | Nothing local is needed, and it can run unattended |

## How to pick it

- **Terminal:** `claude`, started inside the folder, is always local.
- **Desktop app → Code:** when starting a new session, pick the environment: a local folder, or a cloud environment with a GitHub repo. Exact labels may differ between app versions.

## Default

**Local** for anything that touches AWS, Docker or local-only files. **Cloud** for long-running, repo-only or phone-started tasks.
