# Submi for coding agents

You shipped it with Claude Code, Codex or Cursor. This plugin gives the same agent what it needs
to help launch it: a post-launch checklist, tools to find directories to list your product on and
check where your site is already listed, and, if you choose to sign in to Submi, tools to set up a
done-for-you directory campaign from your code.

The checklist and directory tools are free and need no account.

## Install

**Claude Code plugin** (the post-launch skill and the MCP server together)

    /plugin marketplace add getsubmi/agent
    /plugin install submi@submi

**MCP server only**

- Claude Code: `claude mcp add --transport http submi https://app.submi.io/mcp`
- Codex (`~/.codex/config.toml`): `[mcp_servers.submi]` then `url = "https://app.submi.io/mcp"`
- Cursor (`.cursor/mcp.json`): `{ "mcpServers": { "submi": { "url": "https://app.submi.io/mcp" } } }`
- Any other agent: a remote (HTTP) MCP server with the URL `https://app.submi.io/mcp`

Then ask: *"I just launched this. What should I do next?"*

## What is in this plugin

- `skills/post-launch/SKILL.md`: a plain-text Agent Skill with the post-launch checklist and how
  to use the tools below. It works with or without the server.
- `.claude-plugin/plugin.json`: declares one remote MCP server, `https://app.submi.io/mcp`.

The plugin runs no code on your machine: no hooks, no scripts, no packages to install.
`.github/workflows/publish-mcp.yml` is this repository's own release job, which publishes
`server.json` to the MCP Registry. It runs on GitHub when the maintainers start it, never on your
machine, and is not part of the installed plugin's behaviour.

## Tools

Free, no account, read-only:

| Tool | What it returns |
|---|---|
| `submi_post_launch_checklist` | What to do after a product goes live, in order, with the steps an agent can do in your code |
| `submi_find_directories` | Up to 25 directories by category, with Domain Rating by [Ahrefs](https://ahrefs.com/), link type and last-verified date |
| `submi_check_listings` | Which directories already link to your site and which well-known ones do not (a few checks a day) |
| `submi_plans` | Submi's plans and prices |
| `submi_how_it_works` | What Submi's done-for-you service does and does not promise |

After you sign in to Submi in your browser (OAuth through Clerk, Submi's sign-in provider):

| Tool | What it does |
|---|---|
| `submi_whoami` | Shows your Submi account email and products |
| `submi_save_profile` | Saves your product profile (name, website, tagline, description, category, logo URL, social links) |
| `submi_checkout_link` | Returns a link to Submi's plan page. You open it and pay there; the agent cannot pay |
| `submi_order_status` | Shows whether your order is paid |
| `submi_badge` / `submi_check_badge` | Gives the badge snippet for your site and checks it is live |
| `submi_set_badge_mode` | Records whether your campaign runs with the badge or without |
| `submi_start_campaign` | Starts your directory campaign once the plan is paid |
| `submi_campaign_status` | Shows live listings, listings in review, and indexing |

## What this plugin sends, and where

Everything goes to one place: Submi's MCP server at `https://app.submi.io/mcp`. Nothing is sent
anywhere else by the plugin.

- **Free tools** send only the tool's arguments: a category, a minimum Domain Rating, or a website
  domain. They send no account details. For `submi_check_listings`, Submi looks the domain up with
  its backlink data provider (DataForSEO) and records the check with a hashed visitor address to
  enforce the daily limit.
- **Signed-in tools** send an OAuth access token from Clerk and the tool's arguments, which can
  include your product profile. Submi stores the profile and a log of each signed-in call (the
  tool, whether it worked, and the time), which you can see and disconnect under Settings →
  Connected agents at app.submi.io.
- The plugin reads nothing from your machine on its own. Your agent decides what to send, from
  what you ask it to do.

Submi's privacy policy: https://submi.io/privacy. Submi's processors are listed there.

## What an agent can't do with this

Pay for anything, refund, cancel, delete, or change your plan, and see any account but yours.
Payment always happens on Submi's checkout page, by you. See [SECURITY.md](SECURITY.md).

## About Submi

[Submi](https://submi.io) is a done-for-you directory submission service for SaaS, AI tools and
startups. It submits your product to directories and records the live URL of every listing. More
at [submi.io/agents](https://submi.io/agents). Contact: hello@submi.io.

MIT licensed.
