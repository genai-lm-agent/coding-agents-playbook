# AWS MCP in Claude: hosted connector vs local stdio bridge

> **Question:** Why does Claude show two AWS MCP entries ("AWS MCP" and "Aws mcp"), are both genuinely from AWS, how does the local bridge work, and why is a local proxy needed at all?
>
> _Captured: 6 December 2026. Background: [01 · Where does Claude run?](01-where-claude-runs.md), [02 · Local vs cloud sessions](02-local-vs-cloud-sessions.md)_

## Short answer

Both entries reach the **same AWS service**: the **AWS MCP Server** at `https://aws-mcp.us-east-1.api.aws/mcp`. They differ in **how Claude connects** and **whose credentials sign the calls**.

| Entry in Claude's connector list | What it is | Transport | Auth | Configured in |
|---|---|---|---|---|
| **AWS MCP** (AWS logo) | **Hosted connector**: Claude talks to AWS's endpoint directly | HTTP (remote MCP) | OAuth sign-in to AWS, done once in the connector | Your Claude account (claude.ai → Settings → Connectors), shared by Claude Desktop and the Code tab |
| **Aws mcp** (letter "A") | **Local stdio bridge**: Claude starts a small AWS proxy on the Mac, and the proxy talks to AWS | stdio to the proxy, then HTTPS to AWS | SigV4, signed with an **AWS CLI profile** on the Mac | `~/.claude.json` (Claude Code), `~/.cursor/mcp.json` (Cursor) |

You need only one. The hosted connector is simpler; the local bridge uses the exact CLI identity and permissions you already work with.

## What the AWS MCP Server is

A **remote MCP server run by AWS**. An agent connected to it gets tools such as AWS documentation search and reading, guided "skills", and running AWS API calls (a sandboxed Python script with a `call_boto3` helper). It runs in `us-east-1` only, but can act on resources in any Region.

MCP (Model Context Protocol) is the standard way an agent discovers and calls tools. A **client** (Claude) connects to a **server** (here, AWS), lists its tools, and calls them. MCP has two common transports:

| Transport | How it works | Typical use |
|---|---|---|
| **stdio** | The client starts the server as a **local process** and exchanges JSON messages over stdin/stdout | Local tools, or a local proxy in front of a remote service |
| **HTTP** (streamable HTTP) | The client sends requests to a **URL** | Hosted, remote servers |

In a Claude Code config, an entry with `command` + `args` is **stdio**. An entry with `"type": "http"` + `"url"` is **HTTP**.

## How the local bridge works

AWS APIs need every request signed with **SigV4**, using AWS credentials. Claude itself doesn't hold your AWS credentials, and MCP over stdio knows nothing about SigV4. So AWS publishes a small proxy, **`mcp-proxy-for-aws-cli`**, that sits between the two.

```text
┌──────────── your Mac ────────────┐                    ┌──────────── AWS ────────────┐
│                                  │                    │                             │
│  Claude Code ──stdio──▶ proxy  ──┼── HTTPS + SigV4 ──▶│  AWS MCP Server (us-east-1) │
│  (MCP client)          (uvx)     │                    │      │                      │
│                          ▲       │                    │      ▼ checks your IAM      │
│        ~/.aws (profile) ─┘       │                    │      permissions, runs tool │
└──────────────────────────────────┘                    └─────────────────────────────┘
```

Step by step:

1. **Claude starts the proxy.** When the session opens, Claude Code runs the entry's command: `uvx mcp-proxy-for-aws-cli@latest https://aws-mcp.us-east-1.api.aws/mcp`. `uvx` downloads the Python package from PyPI (if not cached) and runs it as a child process.
2. **Claude speaks MCP over stdio.** It writes JSON requests (`tools/list`, `tools/call`) to the proxy's stdin and reads replies from its stdout. To Claude, the proxy *is* the MCP server.
3. **The proxy loads AWS credentials.** It uses the AWS SDK credential chain on your Mac. For this setup, `AWS_MCP_PROXY_PROFILES` in the entry's `env` names the profile (for example `aws-stack`), whose temporary credentials come from `aws login`.
4. **The proxy signs and forwards.** Each MCP message becomes an HTTPS request to the AWS endpoint, signed with SigV4 using those credentials.
5. **AWS authorizes as you.** The AWS MCP Server checks the signature, then runs the tool **with that profile's IAM permissions**. A read-only profile can only read, and every API call shows up in CloudTrail under that identity.
6. **The reply flows back** the same way: AWS → proxy → stdout → Claude.

**What the proxy adds** (beyond step 5's IAM and CloudTrail):

- **Credentials stay on the Mac.** Only signed requests leave it, and a SigV4 signature is valid for just a few minutes, so an intercepted request can't be reused later.
- **Refresh is handled.** The proxy picks up the `aws login` session's refreshed credentials the same way the CLI does, with nothing extra to configure.

### Is a local proxy a common pattern?

Yes. It's the **ambassador (sidecar) pattern**: a small local helper handles auth or transport, so the client doesn't have to. The client talks to something simple and local; the helper adds credentials and forwards to the real service.

| Example | Client speaks | Helper adds |
|---|---|---|
| `mcp-proxy-for-aws-cli` (this note) | MCP over stdio | SigV4 signing, HTTPS to AWS |
| `mcp-remote` | MCP over stdio | OAuth, HTTP to a remote MCP server (for clients that only run local servers) |
| `cloud-sql-proxy` (GCP), `kubectl proxy` | Plain local connection | Cloud or cluster credentials, then forwards |
| `aws-sigv4-proxy` | Plain HTTP | SigV4 signing (older, general purpose, often a sidecar container) |

**Why it fails with "No AWS credentials available":** step 3 found no usable credentials. Either the entry has no `env` naming a profile, or the profile's `aws login` session has expired (`aws login` credentials last up to 12 hours). Fix the `env`, run `aws login`, then choose **Reconnect**.

**The hosted connector skips steps 1-4.** Claude sends MCP over HTTP straight to the AWS endpoint, and an OAuth token from the connector's sign-in proves who you are, instead of a SigV4-signed CLI profile.

## The two configurations

Local stdio bridge (`~/.claude.json`, `mcpServers` section):

```json
"aws-mcp": {
  "command": "uvx",
  "args": [
    "mcp-proxy-for-aws-cli@latest",
    "https://aws-mcp.us-east-1.api.aws/mcp",
    "--metadata", "INSTALL_SOURCE=aws-cli"
  ],
  "env": { "AWS_MCP_PROXY_PROFILES": "aws-stack" }
}
```

To add the `env` to an existing entry without hand-editing the large `~/.claude.json`, back it up and patch it with `jq`. Then start a new session, because MCP servers connect only at session start:

```bash
cp ~/.claude.json ~/.claude.json.bak && jq '.mcpServers["aws-mcp"].env = {"AWS_MCP_PROXY_PROFILES": "aws-stack"}' ~/.claude.json > /tmp/claude.json.new && mv /tmp/claude.json.new ~/.claude.json
```

Hosted connector: added once under **claude.ai → Settings → Connectors**, where you sign in to AWS. Claude Code can also add the endpoint directly over HTTP: `claude mcp add --transport http aws-mcp https://aws-mcp.us-east-1.api.aws/mcp`.

## Which to use

| Use the **hosted connector** when… | Use the **local bridge** when… |
|---|---|
| You want zero local setup, and the same connector everywhere (Desktop, Code tab, phone) | You want calls made **as a specific CLI profile**, e.g. a read-only role, with exactly its IAM permissions |
| You mostly need documentation search and guidance | You switch profiles or accounts, or want CloudTrail to show the CLI identity |
| You're fine with Claude's platform holding an OAuth token, with access set by what you granted at sign-in | You want credentials to stay on your machine, never held by a third party |
| | You use Cursor or other MCP clients with the same setup |

**Tip:** if you run all changing commands yourself, point the bridge at a **read-only profile** (e.g. `aws-stack-ro`). The agent can then inspect anything but change nothing.

## Is it genuine? How to check

| Check | Local bridge | Hosted connector |
|---|---|---|
| Endpoint | `https://aws-mcp.us-east-1.api.aws/mcp` in the entry's `args` | Same URL in claude.ai → Settings → Connectors → AWS MCP |
| Publisher | Package `mcp-proxy-for-aws-cli` (or `mcp-proxy-for-aws`), as named in AWS's own setup guide | The endpoint AWS uses in its OAuth announcement |
| Red flag | Any other domain, or a package name that differs even slightly | Any URL that isn't on `api.aws` |

**Hardening:** `@latest` installs whatever version is newest on PyPI each time the session starts. For something that handles your AWS credentials, **pin a version** (AWS's own page shows `mcp-proxy-for-aws@1.6.3`) and update deliberately.

## References

- [Setting up the AWS MCP Server (AWS docs)](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/getting-started-aws-mcp-server.html)
- [Introducing OAuth support for AWS MCP Server (AWS Security Blog)](https://aws.amazon.com/blogs/security/introducing-oauth-support-for-aws-mcp-server/)
- [Agent Toolkit for AWS](https://aws.amazon.com/products/developer-tools/agent-toolkit-for-aws/)
- [AWS Signature Version 4](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv.html)
