---
name: daily-briefing
description: Summarize what is on a person's calendars for a day or a week, across every connected account, with conflicts and tight gaps called out. Use when the user asks "what's my day", "what's on this week", "what do I have tomorrow", or wants a morning or weekly agenda. Needs a SYNCDATE Plus or Pro plan.
license: MIT
metadata:
  publisher: SYNCDATE (syncdate.app)
  version: "1.0.0"
---

# Daily briefing

Goal: one clear agenda that merges all of the user's calendars, in the order things happen.

This uses `list_events`, part of the calendar hub, which needs Plus or Pro. On a plan error, tell the user plainly and link https://syncdate.app/pricing. Stop there.

## Steps

1. Work out the range. "Today" is local midnight to the next midnight in the user's time zone, "this week" is Monday to Sunday unless they say otherwise. State the exact dates you used. Ask for the time zone if you do not know it.
2. Call `list_calendars` to get every calendar with its `accountId` and `providerCalendarId`.
3. `list_events` reads one calendar per call. Call it once for each calendar, with `start` and `end` as ISO 8601 times with an offset. Without them it defaults to the current week. Run the calls for different calendars in parallel when you can. Recurring series come back already expanded into single occurrences.
4. Skip calendars that clearly are not the user's schedule (holiday feeds, birthdays) unless asked, and say you skipped them.
5. Merge the events into one list sorted by start time. Convert to the user's time zone. Show all-day events at the top of their day.
6. Present the agenda: one line per event with time, title, and calendar name. Add location when there is one.
7. Add a short "Watch for" section only for things you can see in the data:
   - Overlaps: two events that share time, ideally on different calendars.
   - Tight gaps: under 15 minutes between events, or events at different locations with no gap.
   - Long free stretches worth protecting, if the user asked for focus time.
   Do not guess at travel times. If locations differ and the gap is short, say that and let the user judge.

## Duplicates from syncs

If the user has a sync, the same meeting can appear on two calendars: the original, and a copy that the sync wrote. Copies often show a generic title such as "Busy". When two events have the same start and end on different calendars, list them once and mention both calendars. Do not count it as a conflict.

## Weekly view

For a week, group by day with a line for each day that has no events. Keep it scannable. Offer to expand any day.

## Example requests

- "What's on my plate today?"
- "Give me my week. Flag anything that overlaps."
- "What do I have tomorrow morning, before 1pm?"
