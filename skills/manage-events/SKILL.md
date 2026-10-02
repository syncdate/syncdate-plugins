---
name: manage-events
description: Create, change, move or cancel calendar events on any connected calendar. Use when the user wants to add something to a calendar, reschedule or rename an event, change its time, location or reminders, or delete it. Always edits the original event, never a synced copy. Needs a SYNCDATE Plus or Pro plan.
license: MIT
metadata:
  publisher: SYNCDATE (syncdate.app)
  version: "1.0.0"
---

# Manage events

Goal: make exactly the change the user asked for, on the right calendar, at the right time.

This uses `create_event`, `update_event`, `delete_event` and `get_event`, which need Plus or Pro. On a plan error, tell the user plainly and link https://syncdate.app/pricing. Stop there.

## Before any change

1. Call `list_calendars` and pick the target calendar. If the user did not say which, and more than one could fit, ask. Never pick one silently.
2. Check the calendar is writable. iCal feeds are read-only and cannot take new events. If the user picks one, say so and offer a writable calendar.
3. Say what you will do in one sentence (title, calendar, date, start and end in the user's time zone) and wait for a yes.

## Create

Call `create_event` with `accountId`, `providerCalendarId` and an `event` that has `summary`, `start`, `end` and `isAllDay`. Optional: `description`, `location`, `reminders`, `visibility`, `recurrence` (RRULE strings).

Time rules. The server accepts only these shapes and rejects everything else:
- All-day: `start` and `end` as `YYYY-MM-DD` with `isAllDay: true`.
- A UTC time with `Z`, such as `2026-08-05T12:00:00Z`.
- A time with an offset, such as `2026-08-05T14:00:00+02:00`.
- A local time with no offset, plus `startTimeZone` and `endTimeZone` as IANA names, such as `2026-08-05T14:00:00` with `Europe/Berlin`.

A bare local time with no zone is rejected, so always send the zone. Use IANA names (`Europe/Berlin`, `America/New_York`), not Windows names or labels like `GMT+2`. `end` must be after `start`.

`eventType` (`outOfOffice`, `focusTime`, `workingLocation`) is Google-only. On Outlook or CalDAV it returns `EVENT_TYPE_NOT_SUPPORTED`; if that happens, create a plain event instead and tell the user.

## Change or move

1. Find the event: `list_events` for the calendar and a narrow date range, then `get_event` if you need the full detail. Confirm with the user that you found the right one.
2. Check it is the original, not a synced copy (next section).
3. Call `update_event` with only the fields to change, in `patch`. Rules:
   - Leave out both `start` and `end` and the times stay as they are.
   - If `start` or `end` is in the patch, `isAllDay` must be in the same patch. It is never inferred.
   - `startTimeZone` or `endTimeZone` must come with their `start` or `end`.
   To move an event, send both `start` and `end`, keep the duration unless told otherwise, and send the zone.

## Always edit the original

A sync writes copies of events onto other calendars. Changes to a copy do not flow back to the original, and the next sync may replace them. If the user wants to change an event that sits on a calendar that receives a sync, find the original on the source calendar and change that; the copy follows.

How to check: call `list_syncs` and see whether the event's calendar is a target of a sync. If it is, and the event has a generic title such as "Busy" or matches an event on a source calendar at the same time, treat it as a copy. When you cannot tell, ask the user which calendar the event really belongs to. Never delete or edit the copy as a shortcut.

## Delete

`delete_event` is permanent and cannot be undone. Show the title, date, time and calendar, say it is permanent, and wait for an explicit yes. Delete one event per confirmation unless the user clearly approved a list. For a recurring event, say whether you are removing the whole series; the tool takes one event ID, so tell the user what you did and check the result with `list_events`.

## After the change

Report what happened using the data returned: title, time in the user's zone, calendar. If a call failed, show the exact error.

## Example requests

- "Put 'Dentist' on my personal calendar next Tuesday 9 to 10, Berlin time."
- "Move my 2pm with Sam to Thursday, same time."
- "Cancel the team lunch on Friday."
