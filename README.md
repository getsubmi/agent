# Submi for coding agents

You shipped it with Claude Code, Codex or Cursor. This repository gives the same agent what it
needs to help launch it: a post-launch checklist, and tools to find directories to list on and
check where your site is already listed.

Everything here is free, read-only and needs no account.

## Connect the MCP server

**Claude Code**

    claude mcp add --transport http submi https://app.submi.io/mcp

**Codex** (`~/.codex/config.toml`)

    [mcp_servers.submi]
    url = "https://app.submi.io/mcp"

**Cursor** (`.cursor/mcp.json`)

    { "mcpServers": { "submi": { "url": "https://app.submi.io/mcp" } } }

**Any other agent:** add a remote (HTTP) MCP server with the URL `https://app.submi.io/mcp`.

Then ask: *"I just launched this. What should I do next?"*

## Or install the Claude Code plugin

The plugin adds the post-launch skill and connects the server in one step.

    /plugin marketplace add getsubmi/agent
    /plugin install submi@submi

## Tools

| Tool | What it returns |
|---|---|
| `submi_post_launch_checklist` | What to do after a product goes live, in order, with the steps an agent can do in your code |
| `submi_find_directories` | Up to 25 directories by category, with Domain Rating by [Ahrefs](https://ahrefs.com/), link type and last-verified date |
| `submi_check_listings` | Which directories already link to your site and which well-known ones do not (a few checks a day) |
| `submi_plans` | Submi's plans and prices |
| `submi_how_it_works` | What Submi's done-for-you service does and does not promise |

## The skill

[`skills/post-launch/SKILL.md`](skills/post-launch/SKILL.md) is a plain-text Agent Skill. It
works on its own, with or without the server.

## What an agent can't do with this

Pay for anything, create or change an account, or write anything at Submi. See
[SECURITY.md](SECURITY.md).

## About Submi

[Submi](https://submi.io) is a done-for-you directory submission service for SaaS, AI tools and
startups. It submits your product to directories and records the live URL of every listing.
More at [submi.io/agents](https://submi.io/agents).

MIT licensed.
