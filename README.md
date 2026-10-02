# SYNCDATE plugins

Skills and a ready-made connection to the [SYNCDATE](https://syncdate.app) MCP server, for assistants that support them.

SYNCDATE puts your calendars in one place: Google Calendar, Outlook, iCloud, Fastmail, Nextcloud, other CalDAV accounts and iCal feeds. With this plugin your assistant can look across all of them, find free time, create and move events, and set up and check calendar syncs.

This repository holds no server code. It has manifests, skills and docs. The server runs at `https://syncdate.app/api/mcp` (streamable HTTP). You sign in with OAuth in your browser. There is no API key.

## Install

| Client | Command or step |
|---|---|
| Claude Code | `/plugin marketplace add syncdate/syncdate-plugins`, then `/plugin install syncdate@syncdate` |
| Codex | `codex plugin marketplace add syncdate/syncdate-plugins`, then install SYNCDATE from the Plugins Directory |
| Cursor | Install from the Cursor marketplace once listed, or add this repository's `.cursor-plugin/plugin.json` as a local plugin |
| Gemini CLI | `gemini extensions install https://github.com/syncdate/syncdate-plugins` |
| ChatGPT, Claude.ai, Grok, Perplexity, Mistral | Add a custom connector (remote MCP server) with the URL `https://syncdate.app/api/mcp`, then sign in |
| Any other MCP client | Add `https://syncdate.app/api/mcp` as a remote HTTP server |

An agent can also install it by following [llms-install.md](llms-install.md). Setup help for each assistant: https://syncdate.app/mcp.

## Plans

- Account controls work on every plan: list accounts and calendars, connect accounts, and all sync tools.
- The calendar hub, which reads and changes events and finds free time, needs a Plus or Pro plan. See https://syncdate.app/pricing.

## Skills

| Skill | Use it to |
|---|---|
| `syncdate` | Learn what SYNCDATE does, pick the right skill, and follow the safety rules |
| `connect-calendars` | Add, re-connect, rename or remove a calendar account |
| `find-time` | Find free time across all your calendars |
| `daily-briefing` | See your day or week across every calendar |
| `manage-events` | Create, move, change or cancel events |
| `set-up-sync` | Copy events between calendars and choose what is shown |
| `sync-troubleshooting` | Find out why an event is missing, duplicated or late |
| `get-help` | Contact SYNCDATE support |

The skills follow the [Agent Skills](https://agentskills.io) format, so any client that reads `SKILL.md` files can use them.

## What the assistant can and cannot do

The skills tell the assistant to ask before it changes anything, to confirm every delete, and to edit the original event rather than a synced copy. The approval screen on SYNCDATE's side gives the assistant full access today, so these rules live in the instructions, not in a permission switch. You can revoke an assistant's access from your SYNCDATE account at any time.

## Repository layout

```
.claude-plugin/       Claude Code marketplace and plugin manifest
.agents/plugins/      Codex marketplace
.cursor-plugin/       Cursor manifest
plugin.json, mcp.json Portable manifest and MCP config (OpenAI)
.mcp.json             Claude Code MCP config
gemini-extension.json, GEMINI.md   Gemini CLI
server.json           Official MCP Registry entry (app.syncdate/mcp)
skills/               The eight skills
```

## Privacy, terms, support

- Privacy policy: https://syncdate.app/privacy
- Terms of service: https://syncdate.app/terms
- Support: support@syncdate.app, https://syncdate.app/support
- Docs: https://syncdate.app/mcp

Published by SYNCDATE (https://syncdate.app). Licensed under the [MIT License](LICENSE).
