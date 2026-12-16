# SYNCDATE plugins

Skills and a ready-made connection to the [SYNCDATE](https://syncdate.app) MCP server, for assistants that support them.

SYNCDATE puts your calendars in one place: Google Calendar, Outlook, iCloud, Fastmail, Nextcloud and iCal feeds. With this plugin your assistant can look across all of them, find free time, create and move events, and set up and check calendar syncs.

This repository holds no server code. It has manifests, skills and docs. The managed server runs at `https://syncdate.app/api/mcp` (streamable HTTP). Account tools use OAuth in your browser. There is no API key.

## Plan with existing connections

Use [plan-calendar-sync](skills/plan-calendar-sync/SKILL.md) with the free [remote planner](https://syncdate.app/api/agents/mcp) or [HTTP API](https://syncdate.app/api/agents/v1). No SYNCDATE sign-in is required for planning. Your assistant sends authorized timing fields, reviews the returned operations and uses your connectors for approved changes. [Read the guide](https://syncdate.app/agents.md).

## Install

| Client | Command or step |
|---|---|
| Claude Code | `/plugin marketplace add syncdate/syncdate-plugins`, then `/plugin install syncdate@syncdate` |
| Codex | `codex plugin marketplace add syncdate/syncdate-plugins`, then install SYNCDATE from the Plugins Directory |
| Cursor | Install from the Cursor marketplace once listed, or add this repository's `.cursor-plugin/plugin.json` as a local plugin |
| Gemini CLI | `gemini extensions install https://github.com/syncdate/syncdate-plugins` |
| ChatGPT, Claude.ai, Grok, Perplexity, Mistral | Add a custom connector (remote MCP server) at `https://syncdate.app/api/agents/mcp` for planning or `https://syncdate.app/api/mcp` for signed-in tools |
| Any other MCP client | Add the planner or signed-in URL as a remote HTTP server |

An agent can also install it by following [llms-install.md](llms-install.md). Setup help for each assistant: https://syncdate.app/mcp.

## Skills

| Skill | Use it to |
|---|---|
| `syncdate` | Learn what SYNCDATE does, pick the right skill, and follow the safety rules |
| `plan-calendar-sync` | Compare Busy times or plan native recurring copies using existing calendar connections |
| `connect-calendars` | Add, reconnect, rename, hide or remove a calendar account |
| `find-time` | See your day or week, find free time, and manage booking links |
| `manage-events` | Create, move, change or delete events |
| `set-up-sync` | Copy events between calendars and choose what is shown |
| `sync-troubleshooting` | Find out why an event is missing, duplicated or late, and put back a removed copy |
| `get-help` | Contact SYNCDATE support and change account settings |

The skills follow the [Agent Skills](https://agentskills.io) format, so any client that reads `SKILL.md` files can use them.

## What the assistant can and cannot do

The skills tell the assistant to ask before it changes anything, and to confirm every delete by name. The assistant never asks for a password in chat. You sign in to Google, Outlook, iCloud, Fastmail, Nextcloud and protected iCal feeds on a web page, not in the conversation.

A sync changes events on the calendars in it. In a two-way sync, a change on one calendar goes to the others.

The assistant sees only the tools that its connection may use. You can see and revoke connected assistants in your SYNCDATE account at https://syncdate.app.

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
