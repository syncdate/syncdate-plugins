---
name: manage-events
description: Create, change, move or delete events on any connected writable calendar (Google, Outlook, iCloud, Fastmail, Nextcloud). Use when the user wants to add something to a calendar, reschedule or rename an event, change its time, location or reminders, or delete it. Checks whether the event is a synced copy before it changes anything.
license: MIT
metadata:
  publisher: SYNCDATE (syncdate.app)
  version: "1.1.0"
---

# Manage events

Goal: make exactly the change the user asked for, on the correct calendar, at the correct time.

Tools: `list_calendars`, `list_events`, `get_event`, `create_event`, `update_event`, `delete_event`. If a tool refuses, tell the user plainly what it said. Point them to their SYNCDATE account settings at https://syncdate.app. Then stop.

## Before any change

1. Call `list_calendars` and pick the target calendar. If more than one calendar can fit, ask. Never pick one silently.
2. Make sure the calendar is writable. iCal feeds are read-only. If the user picks one, say so and offer a writable calendar.
3. Say the change in one sentence: title, calendar, date, start and end in the user's time zone.
4. Wait for a yes.

## Create

Call `create_event` with `accountId`, `providerCalendarId` and an `event`. The `event` needs `summary`, `start`, `end` and `isAllDay`. Optional fields: `description`, `location`, `reminders`, `visibility`, `recurrence` (RRULE strings), `colorId`, `eventType`.

Time rules. The server accepts only these four shapes:

- All-day: `start` and `end` as `YYYY-MM-DD`, with `isAllDay: true`.
- A UTC time with `Z`, for example `2026-08-05T12:00:00Z`.
- A time with an offset, for example `2026-08-05T14:00:00+02:00`.
- A local time with no offset, with `startTimeZone` and `endTimeZone`, for example `2026-08-05T14:00:00` with `Europe/Berlin`.

The server rejects a local time with no zone. Always send the zone. Use IANA names such as `Europe/Berlin`. Do not use Windows names or labels such as `GMT+2`. `end` must be after `start`.

`eventType` (`outOfOffice`, `focusTime`, `workingLocation`) works on Google only. On Outlook or CalDAV it returns `EVENT_TYPE_NOT_SUPPORTED`. Then create a plain event and tell the user.

## Change or move

1. Find the event. Call `list_events` for the calendar and a narrow date range. Call `get_event` if you need all details.
2. Confirm with the user that you found the correct event.
3. Check whether it is a synced copy (next section).
4. Say the change and wait for a yes. `update_event` can remove data, so name the event.
5. Call `update_event` with only the changed fields in `patch`.

Patch rules:

- If you leave out both `start` and `end`, the times stay the same.
- If `start` or `end` is in the patch, `isAllDay` must be in the same patch.
- `startTimeZone` or `endTimeZone` must come with its `start` or `end`.

To move an event, send `start`, `end`, `isAllDay` and the zone. Keep the length unless the user says otherwise.

## Copies and originals

A sync writes copies of events onto other calendars. What happens to an edit on a copy depends on the sync mode.

1. Call `list_syncs`. Find out whether the event's calendar is in a sync.
2. If it is, call `get_sync` and read `direction` and `behaviorMode`.
3. Linked sync (`direction: two_way` with `behaviorMode: edits_update_original`): an edit on a copy goes to the original event. This applies only to events the user organizes. It applies only to the title, time, description and location. Tell the user this before you edit.
4. Any other sync: edit the original event on its own calendar. A two-way sync without Linked mode undoes edits on copies.

How to spot a copy: the calendar is a target of a sync, and the event matches an event on another calendar in that sync at the same time. A copy can show a fixed title such as "Busy". `scan_mirrored_events` can show events that appear on more than one calendar. If you cannot tell, ask the user which calendar the event belongs to.

## Delete

`delete_event` is permanent. It cannot be undone.

1. Show the title, date, time and calendar.
2. Say that the delete is permanent.
3. Wait for an explicit yes.
4. Delete one event for each yes, unless the user clearly approved a list.

If the event is part of a series, tell the user. The tool takes one event ID. After the call, check the result with `list_events` and tell the user what was removed.

If the event is an original in a sync, SYNCDATE can then remove its copies on the other calendars. Tell the user before you delete.

## After the change

Report the result from the tool's answer: title, time in the user's zone, calendar. If a call failed, show the exact error.

## Example requests

- "Put 'Dentist' on my personal calendar next Tuesday 9 to 10, Berlin time."
- "Move my 2pm with Sam to Thursday, same time."
- "Delete the team lunch on Friday."
