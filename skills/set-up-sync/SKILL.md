---
name: set-up-sync
description: Create, change, pause, resume or delete a SYNCDATE sync, which copies events between two or more calendars. Use when the user wants their work and personal calendars to show each other's busy time, wants events copied from one calendar to another, or wants to change how an existing sync behaves (titles, privacy, direction, which calendars, which events). Works on every plan, some settings need Plus or Pro.
license: MIT
metadata:
  publisher: SYNCDATE (syncdate.app)
  version: "1.0.0"
---

# Set up a sync

Goal: copy the right events between the right calendars, showing only what the user is comfortable showing.

A sync copies events from one calendar onto others. Each calendar then shows when the person is busy. It is separate from the calendar tools: nothing here needs reading or writing events yourself.

## Plan the sync with the user first

Ask for the choices that matter, in plain words, before you call anything:

1. Which calendars? Use `list_available_calendars` (it also shows which calendars are already in a sync and the plan's limits) and let the user pick at least two. Both accounts must already be connected; if not, use `connect-calendars` first.
2. Which direction?
   - `two_way`: each calendar gets the others' events, so all stay mirrored.
   - `one_way`: events flow from the source calendar(s) to the others only. With `create_sync` the first calendar in the list is the source.
3. What shows on the copy?
   - `titleMode`: `busy` (the copy says "Busy", nothing else), `original` (real title), `custom` (one fixed title), or `custom_prefix`. Set this explicitly every time; do not rely on a default, and recommend `busy` when a calendar is shared with other people.
   - `copyDescription`, `copyLocation`: whether details are copied. Default is no.
   - `copyAttendees`: `off` (default), `text` (names as plain text in the description), or `full` (real attendees; Google may then put the copy on those people's calendars). Warn the user before choosing `full`.
   - `privacy`: `default`, `private` or `public`.
4. How far back to copy on the first run? `initialSyncRange`: `now_only` (default), `past_week`, `past_month`.
5. Anything to leave out? `settings.exclusionRules` (up to 20): all-day events, titles containing a word, free or busy events, weekdays, a time-of-day window, and for Google special event types.

Summarise the plan in a few lines and wait for a yes.

## Create

Call `create_sync` with `calendars` (`{ accountId, providerCalendarId }` pairs, at least two), `direction`, `titleMode` and the other choices. `name` is optional. It returns the sync's id and name. Then call `get_sync_health` to confirm it is healthy, and tell the user the first copies can take a little while.

Plan limits. A gated setting above the user's plan returns `FORBIDDEN`: hiding SYNCDATE branding needs Plus; priority sync, per-calendar overrides (`directionalSettings`) and colouring by source calendar need Pro; a sync horizon beyond 30 days needs a higher plan. Say which plan the setting needs and link https://syncdate.app/pricing. Offer to continue without that setting.

## Change an existing sync

Call `get_sync` first to see the current state, then `update_sync` with only what changes. It can rename, pause or resume (`enabled`), change `direction`, change `settings`, and change membership.

- `calendars` is the full end state, not a list of additions. A calendar left out of it is removed. To add one, send all current members plus the new one.
- Removing a calendar, or a change of direction or settings that would delete copies, is refused the first time with a `wouldDelete` count. Show the user that count in plain words ("this would delete 42 copied events"), ask, and only on a clear yes call again with `confirmDestructive: true`.
- A one-way sync can have several sources. Use `oneWaySourceCalendarIds` for the full source set; do not send it together with `oneWaySourceCalendarId`.

## Pause, resume, delete

- `pause_sync` stops new copying and leaves existing copies in place. `resume_sync` restarts it. Both are safe to repeat.
- `delete_sync` is permanent. Ask the user a separate question: keep the copied events (`deleteEvents: false`, the default) or delete them too (`deleteEvents: true`, can take minutes on big calendars). Confirm the choice by name, then call it. It returns `scheduled`; poll `get_sync` until the sync is gone.

## Reminders for the user

- Edit the original event, never a copy. Changes to a copy do not flow back.
- A sync may take a while to catch up. See `sync-troubleshooting` if it looks stuck.

## Example requests

- "Make my work Outlook calendar show up as 'Busy' on my personal Google calendar."
- "Switch my sync to one-way, personal into work."
- "Pause my sync while I'm on holiday."
