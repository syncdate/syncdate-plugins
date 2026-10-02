---
name: find-time
description: Find free time across all of a person's calendars and propose meeting or focus slots. Use when the user asks "when am I free", wants a slot of a given length, wants times to offer someone, or needs to fit something around work and personal commitments. Needs a SYNCDATE Plus or Pro plan.
license: MIT
metadata:
  publisher: SYNCDATE (syncdate.app)
  version: "1.0.0"
---

# Find time

Goal: offer slots that are really free, because the check covers every connected calendar, not just one.

This uses the calendar hub (`find_free_time`, `list_events`), which needs Plus or Pro. If a call returns a plan error, tell the user plainly which plan is needed and link https://syncdate.app/pricing. Stop there.

## Steps

1. Pin down the request. You need a length (default 30 minutes), a date range, and the user's time zone. If the user gave vague wording ("next week", "afternoon"), turn it into exact dates and say which you chose. Ask once for anything you cannot infer, such as working hours.
2. Call `find_free_time`:
   - `window.start` and `window.end`: ISO 8601 with a UTC offset, in the user's zone.
   - `minDurationMinutes`: the length wanted. Shorter gaps are dropped.
   - `calendars`: leave it out to use every writable calendar across all accounts. Pass `{ accountId, providerCalendarId }` pairs (from `list_calendars`) only if the user wants some calendars ignored. Omitting it covers writable calendars only, so a read-only calendar such as an iCal feed is not checked unless you pass it.
   - `busyTimezone`: set it to the user's IANA zone, for example `Europe/Berlin`. It only affects display; the returned times keep their original offsets.
3. Filter the results yourself. The tool has no working-hours setting, so drop slots outside the hours the user gave (for example 09:00-17:00 on weekdays) and trim slots that start or end outside them.
4. Offer a short list, usually three options, each with the weekday, date, start and end in the user's time zone. Do not book anything. Wait for the user to pick.
5. If nothing fits, say so, then widen the window or shorten the length and ask first.

## What the tool counts as busy

- Recurring events are expanded into each occurrence, so a weekly meeting blocks every week it happens.
- Google out-of-office events count as busy.
- Google working-location events usually do not count as busy.
- If the user says a slot was wrongly offered, call `list_events` on the relevant calendar for that window and look at the event that should have blocked it.

## Checking a slot before you suggest it

If the user names one specific time ("is Thursday 3pm free?"), call `find_free_time` with a window of just that time and a matching `minDurationMinutes`. If it comes back empty, call `list_events` on each calendar for that window to see what is in the way, and tell the user.

## Time zones

When the user is arranging time with people in other zones, show each option in the user's zone and add the other zone in brackets. Convert times carefully, and name the zone on each one.

## Example requests

- "Find me a 45 minute slot for a call with Anna next week, mornings only."
- "When is my next free two-hour block this week across work and personal?"
- "Is Friday at 4pm free on everything?"
