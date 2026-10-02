---
name: syncdate
description: Overview of SYNCDATE and how to use its tools. Use first whenever the user mentions SYNCDATE, wants to see or manage several calendars (Google, Outlook, iCloud, CalDAV, iCal) in one place, or asks about calendar sync, and you need to choose the right SYNCDATE skill, understand plan limits, or follow the safety rules.
license: MIT
metadata:
  publisher: SYNCDATE (syncdate.app)
  version: "1.0.0"
---

# SYNCDATE

SYNCDATE puts a person's calendars in one place. It connects Google Calendar, Outlook, iCloud, Fastmail, Nextcloud and other CalDAV accounts, plus read-only iCal feeds. It can copy events between calendars (a "sync") so each calendar shows when the person is busy. Through this server you can look across all of those calendars, find free time, create and change events, and set up and check syncs.

## Pick the skill for the task

| The user wants to | Use |
|---|---|
| Add a calendar account, re-connect an expired one, rename or remove one | `connect-calendars` |
| Find a free slot, or propose meeting times, across calendars | `find-time` |
| Know what is on today, tomorrow or this week | `daily-briefing` |
| Add, move, change or cancel an event | `manage-events` |
| Copy events between calendars, or change how a sync behaves | `set-up-sync` |
| Find out why an event is missing, duplicated or late, or why a sync is not working | `sync-troubleshooting` |
| Talk to a person at SYNCDATE, report a bug, ask about billing | `get-help` |

If a request spans two skills (for example "connect my iCloud and sync it with work"), do them in order and tell the user which step you are on.

## First call in any session

Call `list_accounts` and `list_calendars` to see what is connected. Use the account IDs and calendar IDs from those results in every later call. Never guess an ID. If nothing is connected, go to `connect-calendars`.

## Plans

- Account controls work on every plan: listing accounts and calendars, connecting accounts, and all sync tools (`list_syncs`, `get_sync`, `create_sync`, `update_sync`, `delete_sync`, `pause_sync`, `resume_sync`, `trigger_sync`, `list_sync_runs`, `get_sync_run`, `get_sync_health`).
- The calendar hub needs Plus or Pro: `list_events`, `get_event`, `find_free_time`, `create_event`, `update_event`, `delete_event`.
- Some sync settings are gated by plan. For example, hiding SYNCDATE branding needs Plus, priority sync and per-calendar overrides need Pro, and the sync horizon grows with the plan.
- If a tool answers with a plan or permission error, say so plainly: name the action, say which plan it needs, and link https://syncdate.app/pricing. Do not retry, and do not try to work around it with other tools.

## Safety rules

1. Ask before changing anything. Before you create, move, edit or delete an event, or create, change, pause or delete a sync, or connect or remove an account, say what you will do and wait for a yes. Reading needs no confirmation.
2. Confirm every delete by name. Deleting an event, a sync or an account cannot be undone from here. Show what will be removed, then wait for an explicit yes.
3. Never edit a synced copy. A sync writes copies of events onto other calendars. A change made to a copy does not flow back to the original and may be replaced the next time the sync runs. Find the original event on its own calendar and edit that.
4. Use the user's time zone. Ask once if you do not know it. Show times in it, and send it with every event you create or move (see `manage-events`).
5. Never ask for a main account password. For iCloud and similar CalDAV accounts the user needs an app-specific password.
6. If a call fails, show the exact error message instead of guessing a cause.

## Limits to remember

- iCal feeds are read-only. You can read them and sync from them, but never write to them.
- A sync is not required to use the calendar tools. Do not create one unless the user asks to copy events between calendars.
- Each connection allows 10,000 tool calls per 24 hours. Prefer one broad call to many small ones.

## Example requests

- "What do I have on across all my calendars this week?" -> `daily-briefing`
- "Put my dentist appointment on my personal calendar next Tuesday at 9." -> `manage-events`
- "I just got a new Outlook account. Can SYNCDATE see it?" -> `connect-calendars`
