---
name: syncdate
description: Overview of SYNCDATE and its MCP tools, with the safety rules for every task. Use first when the user mentions SYNCDATE, wants to see or manage several calendars (Google, Outlook, iCloud, Fastmail, Nextcloud, CalDAV, iCal) in one place, or asks about calendar sync. It tells you which SYNCDATE skill to use and how to handle a tool that refuses.
license: MIT
metadata:
  publisher: SYNCDATE (syncdate.app)
  version: "1.1.0"
---

# SYNCDATE

SYNCDATE connects a person's calendar accounts in one place. It supports Google Calendar, Outlook, iCloud, Fastmail, Nextcloud and read-only iCal feeds. A "sync" copies events between calendars, so each calendar shows the person's time. With these tools you can read all connected calendars, find free time, change events, and set up and check syncs.

## Pick the skill for the task

| The user wants to | Use |
|---|---|
| Compare Busy times, translate a series or plan a one-time copy with existing connections | `plan-calendar-sync` |
| Add, reconnect, rename, hide or remove a calendar account | `connect-calendars` |
| See the day or week, find free time, or share or use a booking link | `find-time` |
| Add, move, change or delete an event | `manage-events` |
| Copy events between calendars, or change, pause or delete a sync | `set-up-sync` |
| Find out why an event is missing, duplicated, late or wrong | `sync-troubleshooting` |
| Contact support, or change account settings such as emails or connected assistants | `get-help` |

If a request needs two skills, do them in order. Tell the user which step you are on.

## First calls

For a one-time comparison or plan, use `plan-calendar-sync` on the anonymous planner and skip the account calls below. For managed calendar tasks, use the signed-in server.

1. Call `list_accounts` to see the connected accounts.
2. For event work, call `list_calendars`. For sync work, call `list_available_calendars`.
3. Use the IDs from those answers in every later call. Never guess an ID.

If no account is connected, go to `connect-calendars`.

## When a tool refuses

A tool can refuse an action for this account. Then:

1. Tell the user plainly what the tool said.
2. Point the user to their SYNCDATE account settings at https://syncdate.app.
3. Do not retry the same call.
4. Do not try to get the same result with other tools.

If a call fails for another reason, show the exact error message. Do not guess a cause.

## Safety rules

1. Ask before you change anything. Say what you will do, then wait for a yes. Reading needs no confirmation.
2. Get an explicit yes, by name, before each of these tools: `create_sync`, `update_sync`, `delete_sync`, `finish_sync_delete`, `trigger_sync`, `update_event`, `delete_event`, `disconnect_account`, `publish_booking_link`, `update_booking_link`, `end_booking_link`, `book_scheduling_link`, `revoke_mcp_connection`, `request_account_deletion`. Name the sync, event, account or link, and say what will change.
3. Never ask for a password in chat. Never accept a password, app-specific password, code or token in chat. If the user pastes one, tell them not to, and tell them to change it. Sign-in always happens on a SYNCDATE or provider web page.
4. Use the user's time zone. Ask once if you do not know it. Send it with every event you create or move.
5. Check the sync mode before you change a copied event. See "Copies and originals" in `manage-events`.

## Limits to remember

- iCal feeds are read-only. You can read them and sync from them. You cannot write to them.
- A sync is not necessary to use the calendar tools. Do not create one unless the user asks to copy events between calendars.
- A sync can change events on every calendar in it. In a two-way sync, a change on one calendar goes to the others. Do not tell the user that SYNCDATE never changes their events.

## Example requests

- "What do I have on across all my calendars this week?" -> `find-time`
- "Put my dentist appointment on my personal calendar next Tuesday at 9." -> `manage-events`
- "I just got a new Outlook account. Can SYNCDATE see it?" -> `connect-calendars`
- "My work meeting is not on my personal calendar." -> `sync-troubleshooting`
