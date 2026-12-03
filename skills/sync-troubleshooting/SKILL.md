---
name: sync-troubleshooting
description: Find out why a SYNCDATE sync does not work as expected, and fix what can be fixed. Use when an event is missing, duplicated, late or shows the wrong details, a copy was removed, a sync seems stuck, or the user asks "is my sync healthy", "did it run this morning" or "what happened to this event". Reads health, runs, activity and event history before it changes anything.
license: MIT
metadata:
  publisher: SYNCDATE (syncdate.app)
  version: "1.1.0"
---

# Sync troubleshooting

Goal: say what is wrong in plain words. Fix it if you can. Hand over to support if you cannot.

Read first. Change nothing until you know the cause.

## Steps

1. Identify the sync. Call `list_syncs`. If there are several, ask which one, or use the calendars the user named.
2. Call `get_sync_health` with the `syncId`. Read `customerHealth.class`, `customerHealth.customerAction`, `alerts`, `suggestedFixes` and `recoveryAccessLost`. One failed check that SYNCDATE retries by itself does not mean the sync stopped.
3. If it is not healthy, call `list_sync_runs` (newest first) and `get_sync_run` on a failed run. A run has counts of created, updated, deleted, skipped and reconciled events, and error codes. Explain them in plain words.
4. For one event, call `get_event_history`. Use `q` to search by title, or `eventKey` from an earlier answer. It shows changes at the original, copies SYNCDATE made, changed or removed, and events it did not copy. `visibleDays` in the answer says how many days you can read.
5. For recent activity across syncs, call `list_activity`. You can filter by `syncIds`, `types` and `range` (`today`, `7d`, `30d` or `custom`).

## Match the symptom

"An event is missing":

- It was not meant to copy. Check `get_sync` for exclusion rules, filter rules, the response-status filter and the sync horizon. `get_event_history` can show that the event was not copied.
- A copy was removed from the target. If a history entry has `canPutBack: true` and a `mappingId`, offer `put_back_copy` (see below).
- It has not arrived yet. Google and Outlook report changes quickly. Other calendars can take longer. Wait before you call it a fault.
- An account lost access. `recoveryAccessLost` is true, or `list_accounts` shows the account needs attention. Use `reauth_account` (see `connect-calendars`).

"An event shows twice":

- Call `scan_mirrored_events` with the calendars involved. It finds events that appear on more than one calendar.
- Ask which event is the original. The same event on two source calendars can appear twice.
- Do not delete an event to fix it before the user agrees. Use `manage-events` for the delete.

"The details are wrong":

- A title that shows "Busy" is the `titleMode` setting, not a fault. Offer to change it through `set-up-sync`.
- Check the sync mode with `get_sync`. In a Linked sync, an edit on a copy goes to the original. In other two-way syncs, SYNCDATE undoes edits on copies. Tell the user to edit the original.

## Fixes you can offer

Each fix changes data. Name the sync or event, say what will happen, and wait for a yes.

- `put_back_copy` with `syncId` and `mappingId` from a history entry with `canPutBack: true`. The copy comes back in the next sync pass, not at once. `created: false` means a request for that copy is already open. The tool refuses when the original is gone (`ORIGINAL_GONE`) or the copy cannot come back (`NOT_RESTORABLE`).
- `trigger_sync` starts a run now. It returns at once with a job ID, or a reason it was held back: a back-off, merged with a queued run, or a rate limit. Tell the user which. Wait a short time, then call `list_sync_runs` again. Do not trigger again and again.
- `reauth_account` when an account lost access.
- `pause_sync` and `resume_sync` only when the user asks, or to stop a sync that causes damage. Say what you did.
- A settings change only through `update_sync`, with the user's yes (see `set-up-sync`).

## When to stop and hand over

Stop when one of these is true:

- Health stays bad after a reconnect and a new run.
- Errors repeat with no clear cause.
- Data looks lost.

Summarize what you found: sync name and id, last run time, error text, what you tried. Then use the `get-help` skill. Do not delete a sync or an account to "start again" unless the user asks for it.

## How to answer

Give the answer first, for example: "The sync is healthy. That event is excluded by your all-day rule." Then give the evidence, then the fix. Show times in the user's zone.

## Example requests

- "My meeting from work isn't showing on my personal calendar."
- "Is my Google to Outlook sync still running?"
- "I see every event twice."
- "I deleted a copy by mistake. Can you bring it back?"
