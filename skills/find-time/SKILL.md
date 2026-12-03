---
name: find-time
description: Show the user's agenda and find free time across all connected calendars, and manage SYNCDATE booking links. Use when the user asks "what's my day", "what's on this week", "when am I free", wants a slot of a given length, wants times to offer someone, or wants to create, change, end or book a time on a booking link.
license: MIT
metadata:
  publisher: SYNCDATE (syncdate.app)
  version: "1.1.0"
---

# Find time

Goal: one clear view of the user's time across every connected calendar, and free slots that are really free.

Tools: `list_calendars`, `list_events`, `find_free_time`, and the booking link tools. If a tool refuses, tell the user plainly what it said. Point them to their SYNCDATE account settings at https://syncdate.app. Then stop.

## Agenda for a day or a week

1. Find the range. "Today" is local midnight to the next midnight. "This week" is Monday to Sunday, unless the user says otherwise. Tell the user the exact dates. Ask for the time zone if you do not know it.
2. Call `list_calendars` to get each calendar's `accountId` and `providerCalendarId`.
3. Call `list_events` once for each calendar, with `start` and `end` as ISO 8601 times with an offset. Without them, it uses the current week. Run calls for different calendars in parallel when you can. Recurring series come back as single occurrences.
4. Skip calendars that are not the user's schedule, such as holiday or birthday feeds, unless the user asks. Say which ones you skipped.
5. Merge all events into one list, sorted by start time, in the user's time zone. Put all-day events at the top of their day.
6. Show one line per event: time, title, calendar. Add the location when there is one.
7. Add a short "Watch for" part only for facts in the data: events that overlap, gaps under 15 minutes, and events at different places with no gap. Do not guess travel times.

For a week, group by day. Show a line for each day with no events.

Copies from a sync: the same event can appear on two calendars, as the original and as a copy. A copy can show a fixed title such as "Busy". When two events have the same start and end on different calendars, list them once and name both calendars. Do not call it a conflict.

## Free time

1. Get the length (default 30 minutes), the date range and the user's time zone. Turn vague words such as "next week" into exact dates, and tell the user. Ask once for what you cannot infer, such as working hours.
2. Call `find_free_time`:
   - `window.start` and `window.end`: ISO 8601 with an offset.
   - `minDurationMinutes`: the length. Shorter gaps are dropped.
   - `calendars`: leave it out to use every writable calendar. Pass `{ accountId, providerCalendarId }` pairs to choose calendars. A read-only calendar, such as an iCal feed, is checked only if you pass it.
   - `busyTimezone`: the user's IANA zone, for example `Europe/Berlin`. It is for display only.
3. The tool has no working-hours setting. Remove or trim slots outside the hours the user gave.
4. Offer about three options, each with weekday, date, start and end in the user's zone. Do not book anything. Wait for the user to pick.
5. If nothing fits, say so. Ask before you widen the window or shorten the length.

To check one time ("is Thursday 3pm free?"), call `find_free_time` with a window of just that time. If it is not free, call `list_events` on each calendar for that window and say what is in the way.

What counts as busy:

- Each occurrence of a recurring event.
- Google out-of-office events.
- Google working-location events usually do not count as busy.

When the user arranges time with people in other zones, show each option in the user's zone. Add the other zone in brackets.

## Booking links

A booking link lets other people book time on one of the user's calendars.

- `list_booking_links` shows the user's links, their `revision` and how many links the account can have.
- `publish_booking_link` creates a link. The booking calendar must be a Google or Outlook calendar. It needs:
  - `idempotencyKey`: a new UUID for each new link. Use the same key only to retry the same request.
  - `bookingCalendar`: `{ accountId, calendarId }` from `list_calendars`.
  - `settings`: `title`, `durationMinutes` (15 to 120, in steps of 5), `timeZone`, `weekdays` (ISO numbers: 1 is Monday, 7 is Sunday), `startMinute` and `endMinute` (minutes after midnight), and `availabilityCalendars`.
  - `availabilityCalendars` lists only the other Google or Outlook calendars to check. The booking calendar is always checked. Use `[]` to check only the booking calendar.
- `update_booking_link` changes a link's settings. Send `linkId`, the `revision` from `list_booking_links`, and the full `settings`. The booking calendar cannot change.
- `end_booking_link` ends a link for good. Guests can then no longer use it.

Before `publish_booking_link`, `update_booking_link` or `end_booking_link`: name the link, say what will change, and wait for an explicit yes.

## Book a time on someone's booking link

1. Call `get_booking_availability` with the `bookingUrl` and show the open slots.
2. The user picks a slot and gives the guest name and email.
3. Say what you will book. Wait for a yes. The booking sends an invitation to that email.
4. Call `book_scheduling_link` with `bookingUrl`, `revision` (from the availability answer), `start`, `guestName`, `guestEmail` and an `attemptKey`. Make the `attemptKey` from 32 random bytes as base64url with no padding. Use a new key for each new booking. Send `start` in UTC with milliseconds, for example `2026-12-10T09:00:00.000Z`.
5. If the answer is lost or unclear, call `get_booking_status` with the same `attemptKey`. "Confirmed" means the event exists. The guest must still accept the invitation.

Keep the `bookingUrl` and the `attemptKey` private. Do not share them outside this booking.

## Example requests

- "What's on my plate today?"
- "Find me a 45 minute slot for a call with Anna next week, mornings only."
- "Is Friday at 4pm free on everything?"
- "Make a 30 minute booking link on my work calendar, weekdays 9 to 5."
