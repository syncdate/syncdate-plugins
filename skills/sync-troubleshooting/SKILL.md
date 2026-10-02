---
name: sync-troubleshooting
description: Diagnose a SYNCDATE sync that is not working. Use when the user says an event is missing, duplicated, late, shows the wrong details or time, a sync seems stuck or failing, or asks "is my sync healthy" or "did it run this morning". Reads sync health and recent runs, explains the cause in plain words, and fixes what can be fixed. Works on every plan.
license: MIT
metadata:
  publisher: SYNCDATE (syncdate.app)
  version: "1.0.0"
---

# Sync troubleshooting

Goal: say what is wrong in plain words, fix it if it is fixable from here, and hand over to support if it is not. Start by reading, change nothing until you know the cause.

## Steps

1. Identify the sync. Call `list_syncs`. If the user has several, ask which one, or infer it from the calendars they named.
2. Call `get_sync_health` with the `syncId`. It gives a healthy flag, the last run status, the 24-hour error rate, active alerts and suggested fixes. If it says healthy and the user's problem is one missing event, go to step 4.
3. If it is not healthy, call `list_sync_runs` (newest first; `limit` up to 100) and `get_sync_run` on the failed or odd run. A run has counts of created, updated, deleted, skipped and reconciled events, plus error codes. Report what you see in plain words, without quoting codes alone.
4. For "this event is missing", check the cause that matches, in this order:
   - It was never meant to copy. Look at the sync's settings in `get_sync`: exclusion rules (all-day events, a title word, free or busy events, weekdays, time window), the response-status filter (events the user has not accepted may be skipped), and the sync horizon (events too far in the past or future are outside it).
   - It was deleted on the target. A copy the user deleted by hand is re-created only if `recreateDeletedCopies` is on.
   - It is a Google special event (out-of-office, focus time, working location, birthday). These are skipped unless the rule lets them in, and the option only applies to Google.
   - It has not arrived yet. Google and Outlook calendars report changes quickly. Other CalDAV calendars and iCal feeds are checked about every 15 minutes, so wait before calling it a fault.
   - The source calendar is read-only or the account lost access. Call `list_accounts` for an account that needs re-authorization and use `reauth_account` (see `connect-calendars`).
5. For "it is duplicated" or "the details are wrong": ask whether one copy is the original. Edit the original, never the copy; a copy's changes do not flow back. If the same event sits on two source calendars, say it may appear twice and ask what they prefer.
6. For a title that shows "Busy" instead of the real name, that is a setting (`titleMode`), not a fault. Offer to change it through `set-up-sync` after the user agrees.

## Fixes you can offer

- `trigger_sync`: start a run now. It returns straight away with a job id, or a reason it was held back (a back-off, merged with a run already queued, or a rate limit). Say which. Wait a short while, then check `list_sync_runs` again. Do not trigger repeatedly.
- `reauth_account`: when an account's access has expired.
- `pause_sync` and `resume_sync`: only if the user asks, or to stop a sync from causing damage. Say what you did.
- A settings change: only through `update_sync`, with the user's agreement (see `set-up-sync`).

## When to stop and hand over

If health stays bad after a re-connect and a run, if the errors repeat without a clear cause, or if data looks lost, stop trying. Summarise what you found (sync name and id, last run time, the error text) and move to the `get-help` skill. Do not delete a sync or an account to "start fresh" unless the user asks for that.

## How to answer

Lead with the answer ("The sync is healthy; that event is excluded by your 'all-day events' rule"), then the evidence, then the fix. Times in the user's zone.

## Example requests

- "My meeting from work isn't showing on my personal calendar."
- "Is my Google to Outlook sync still running?"
- "I see every event twice."
