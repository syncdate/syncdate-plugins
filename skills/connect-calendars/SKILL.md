---
name: connect-calendars
description: Connect a calendar account to SYNCDATE (Google, Outlook, iCloud, Fastmail, Nextcloud, other CalDAV, or an iCal feed URL), re-connect an account whose access expired, rename an account, or disconnect one. Use when the user says a calendar is missing, wants to add or remove a calendar account, or sees a "needs re-authorization" or sign-in problem.
license: MIT
metadata:
  publisher: SYNCDATE (syncdate.app)
  version: "1.0.0"
---

# Connect calendars

Goal: get every calendar the user cares about visible to SYNCDATE, with as little typing in chat as possible.

Account tools work on every plan. Start with `list_accounts` to see what is already connected, so you do not add a duplicate.

## Which route to use

| Calendar | Tool | Needs from the user |
|---|---|---|
| Google | `connect_account` with `provider: "google"` | Sign-in in their browser |
| Outlook / Microsoft 365 | `connect_account` with `provider: "outlook"` | Sign-in in their browser |
| iCloud, Fastmail, Nextcloud | `connect_caldav_account` | Username and an app-specific password |
| Any `.ics` link (read-only) | `connect_ical_feed` | The feed URL |

## Google or Outlook

1. Confirm which provider, then call `connect_account`. It returns an `authorize_url` and a `poll_token`.
2. Give the user the `authorize_url` and ask them to open it in their browser and finish signing in. Do not open or follow it yourself.
3. Call `connect_account_status` with the `poll_token`. While `status` is `pending`, wait a few seconds and poll again. Stop polling if the user says they gave up.
4. When `status` is `completed`, the result includes the new `account_id`. Call `list_calendars` and tell the user which calendars appeared.
5. If it ends in any other status, show the exact message. Common cause: a work or school administrator blocks third-party calendar apps. Point the user to https://syncdate.app/support/workspace-admin.

## iCloud, Fastmail, Nextcloud (CalDAV)

1. Ask for the server type (`icloud`, `fastmail` or `nextcloud`) and the username (the email address for iCloud and Fastmail, the login for Nextcloud).
2. The password must be an app-specific password, not the main account password. For iCloud, send the user to https://syncdate.app/support/caldav-app-passwords to create one. Tell them the password they paste will be visible in this conversation, and that they can revoke the app-specific password afterwards.
3. Nextcloud also needs `server_url`, for example `https://cloud.example.com`.
4. Call `connect_caldav_account`. It returns the new `account_id` and how many calendars it found.

## iCal feed

Call `connect_ical_feed` with the `url` (`https://` or `webcal://`). Add `name` for a readable label. If the feed needs a login, pass `username` and `password` together. The tool checks that the feed can be reached before it adds it, and re-adding the same URL does nothing new. An iCal feed is read-only: it can be read and used as a sync source, never written to.

## Expired access

When `list_accounts` or an error says an account needs re-authorization, call `reauth_account` with its `account_id`.

- Google or Outlook: it returns an `authorize_url` and `poll_token`. Follow steps 2 to 4 above.
- CalDAV: pass a new app-specific `password`. It updates the credentials directly. For iCloud it must be a newly generated app-specific password.
- iCal feed: pass both `username` and `password`.

## Rename or remove

- `rename_account` sets a nickname of up to 50 characters. Pass `null` to clear it.
- `disconnect_account` is permanent. Name the account, say that it is permanent, and wait for a yes. It is refused for the account the user signs in to SYNCDATE with, and for any account whose calendars are used by an active sync. In the second case, show which syncs use it and offer `set-up-sync` to remove them first. Do not delete syncs yourself without the user agreeing.

## Example requests

- "Add my iCloud calendar."
- "My Outlook calendar stopped showing up. Can you fix it?"
- "Subscribe to this holiday calendar: webcal://example.com/holidays.ics"
