# Changelog

## 1.2.0 - 2026-12-16

- Use `plan-calendar-sync` to compare Busy times or plan a one-time copy with your existing calendar connections. No SYNCDATE sign-in is required.
- The planner translates Google Calendar and Outlook repeat rules, including moved and cancelled occurrences. Your assistant applies approved changes through your connectors and checks the result.
- The plugin includes a separate `syncdate-planner` connection. Managed sync and account tools still use the signed-in `syncdate` connection.

## 1.1.0 - 2026-12-03

- The skills now match the live SYNCDATE MCP tools. Every tool name and argument was checked against the current tool list.
- Seven skills instead of eight. `daily-briefing` is now part of `find-time`.
- The skills no longer name plans or prices. When a tool refuses, the assistant tells the user what the tool said and points to the SYNCDATE account settings.
- The assistant never asks for a password, code or token in chat. iCloud, Fastmail, Nextcloud and protected iCal feeds connect on a SYNCDATE web page.
- New in `find-time`: booking links (create, change, end, and book a time on a link).
- New in `set-up-sync`: Linked syncs, and a preview before filter rules change.
- New in `sync-troubleshooting`: event history, the activity feed, a scan for events that show twice, and putting back a removed copy.
- New in `get-help`: support requests through the tools, email preferences, connected assistants, account activity, the billing page link and account deletion requests.
- Every change, delete or sync run now needs the user's explicit yes, by name.
- The text no longer says that SYNCDATE leaves events unchanged. A two-way sync changes events on every calendar in it.

## 1.0.0

First release.

- Remote MCP server entry for https://syncdate.app/api/mcp in the formats used by Claude Code, Codex, Cursor and Gemini CLI, and `server.json` for the official MCP Registry.
- Eight skills: `syncdate`, `connect-calendars`, `find-time`, `daily-briefing`, `manage-events`, `set-up-sync`, `sync-troubleshooting`, `get-help`.
