---
name: set-up-sync
description: Create, change, pause, resume or delete a SYNCDATE sync, which copies events between two or more calendars. Use when the user wants work and personal calendars to show each other's time, wants events copied from one calendar to another, wants a Linked sync, or wants to change how a sync works (titles, privacy, direction, calendars, which events copy).
license: MIT
metadata:
  publisher: SYNCDATE (syncdate.app)
  version: "1.1.0"
---

# Set up a sync

For a one-time copy or planning with the user’s existing connectors, use `plan-calendar-sync` first. Continue here only for managed sync.

Goal: copy the correct events between the correct calendars, and show only what the user agrees to show.

A sync copies events from one calendar onto others. You do not read or write events yourself for this task.

If a tool refuses, tell the user plainly what it said. Point them to their SYNCDATE account settings at https://syncdate.app. Offer to continue without the refused setting.

## Agree on the sync with the user first

Ask these questions in plain words before you call a tool that changes data.

1. Which calendars? Call `list_available_calendars`. It shows every calendar, which calendars are already in a sync, and the account's limits. The user picks at least two. If an account is not connected, use `connect-calendars` first.
2. Which direction?
   - `two_way`: each calendar gets the events of the others. A change on one calendar goes to the others.
   - `one_way`: events go from the source calendar to the others only. In `create_sync`, the first calendar in the list is the source.
3. Should edits on copies change the original? Only for two-way. Add `behaviorMode: "edits_update_original"` for a Linked sync. In a Linked sync, an edit on a copy changes the original. This applies only to events the user organizes, and only to the title, time, description and location. Guests get the normal update from their provider. The mode cannot change later. Without it, a two-way sync undoes edits on copies.
4. What shows on the copy?
   - `titleMode`: `busy` (the copy says "Busy"), `original` (the real title), `custom` (one fixed title, set in `customTitle`) or `custom_prefix`. Set it every time. Recommend `busy` when other people can see a calendar.
   - `copyDescription`: copy the description or not.
   - `copyAttendees`: `off`, `text` (names as text in the description) or `full` (real attendees). Warn the user before `full`. Google can then put the copy on those people's calendars.
   - `privacy`: `default`, `private`, `public` or `copy`.
5. How far back on the first run? `initialSyncRange`: `now_only` (the default), `past_week` or `past_month`.
6. Which events to leave out? `settings` holds `exclusionRules` and `filterRules`.

Before you create a sync, you can call `scan_mirrored_events` with the chosen calendars. It shows events that already appear on more than one of them. Tell the user if it finds any.

Summarize the choices in a few lines. Wait for an explicit yes.

## Create

Call `create_sync` with `calendars` (`{ accountId, providerCalendarId }` pairs, two or more), `direction`, `titleMode` and the other choices. `name` is optional. Defaults: `two_way`, `busy`, privacy `default`, `now_only`.

It returns the sync's id and name. Then call `get_sync_health`. Tell the user that the first copies can take some time.

Some settings can be refused for the account. Examples: priority sync, hiding the SYNCDATE line, a sync horizon longer than 30 days, per-calendar overrides, and colour by source calendar. A Linked sync can also be refused, by the account or by a policy of the user's organization.

## Change an existing sync

1. Call `get_sync` to see the current state.
2. Say what will change. Wait for a yes that names the sync.
3. Call `update_sync` with only the changed fields.

`update_sync` can rename, pause or resume (`enabled`), change `direction`, change `settings` and change the calendars.

Rules:

- `calendars` is the full end state. A calendar that you leave out is removed. To add a calendar, send all current calendars and the new one.
- Removing a calendar can delete copied events. The first call then fails with a `wouldDelete` count. Tell the user the count in plain words, for example "this deletes 42 copied events". Only after a clear yes, call again with `confirmDestructive: true`.
- Before you change `settings.filterRules`, call `preview_sync_edit` with the proposed rules. It checks up to 100 upcoming events in the next seven days. Tell the user how many would copy, be skipped or could not be checked. Say that these are sample results. If the answer has an `impactToken`, pass it unchanged to `update_sync`. `confirmDestructive` does not replace that token.
- A one-way sync can have more than one source. Use `oneWaySourceCalendarIds` for the full source set. Do not send it together with `oneWaySourceCalendarId`.

## Pause, resume, delete

- `pause_sync` stops new copying. Existing copies stay. `resume_sync` starts the sync again. You can call each one again safely.
- `delete_sync` removes the sync. Ask a separate question first: keep the copied events (`deleteEvents: false`) or delete them too (`deleteEvents: true`). Deleting copies can take minutes on large calendars. Confirm the choice and the sync by name. The tool returns `status: "scheduled"`. Call `get_sync` until the sync is gone.
- `finish_sync_delete` ends a held deletion and keeps the remaining copies. Use it only when the user wants that. Confirm by name first.

## Tell the user

- In a two-way sync, SYNCDATE changes events on every calendar in the sync. Do not say that it leaves events unchanged.
- A sync can take some time to catch up. Use `sync-troubleshooting` if it looks stuck.

## Example requests

- "Make my work Outlook calendar show up as 'Busy' on my personal Google calendar."
- "Switch my sync to one-way, personal into work."
- "Pause my sync while I'm on holiday."
