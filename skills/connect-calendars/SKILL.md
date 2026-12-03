---
name: connect-calendars
description: Connect a calendar account to SYNCDATE (Google, Outlook, iCloud, Fastmail, Nextcloud or an iCal feed URL), reconnect an account that lost access, rename an account, show or hide calendars, or disconnect an account. Use when a calendar is missing, the user wants to add or remove an account, or an account needs re-authorization. Sign-in always happens in the browser, never in chat.
license: MIT
metadata:
  publisher: SYNCDATE (syncdate.app)
  version: "1.1.0"
---

# Connect calendars

Goal: SYNCDATE can see every calendar the user cares about. The user never types a password in chat.

Start with `list_accounts`. It shows what is already connected, so you do not add a duplicate.

## No passwords in chat

Never ask for a password, app-specific password, code or token. Never accept one in chat. Every route below gives the user a web page. The user signs in on that page. If the user pastes a secret into the chat, tell them not to. Tell them to change that password.

## Which route to use

| Calendar | Tool | What the user does |
|---|---|---|
| Google | `connect_account` with `provider: "google"` | Signs in on the link |
| Outlook or Microsoft 365 | `connect_account` with `provider: "outlook"` | Signs in on the link |
| iCloud, Fastmail, Nextcloud | `connect_caldav_account` | Signs in on the SYNCDATE page |
| A `.ics` feed link | `connect_ical_feed` | Gives the feed link; signs in on the SYNCDATE page only if the feed needs a login |

## Google or Outlook

1. Ask which provider. Call `connect_account`. It returns an `authorize_url` and a `poll_token`.
2. Give the user the `authorize_url`. Ask them to open it in their browser and sign in. Do not open it yourself.
3. Call `connect_account_status` with the `poll_token`. While `status` is `pending`, wait a few seconds and call it again. Stop if the user gives up.
4. When `status` is `completed`, the answer has the new `account_id`. Call `list_calendars` and tell the user which calendars appeared.
5. If it ends with a different status, show the exact message. A Microsoft administrator can block the connection. Then the message names Outlook via Power Automate (Beta). The user sets that up in the SYNCDATE app, not through you.

## iCloud, Fastmail, Nextcloud

1. Ask which service: `icloud`, `fastmail` or `nextcloud`.
2. Call `connect_caldav_account` with `server_type`. You can add `name` to fill in a display name.
3. The tool returns a `connect_url`. Give it to the user.
4. The user enters the username and password on that SYNCDATE page. iCloud needs an app-specific password. Nextcloud also needs the server address.
5. When the user says it is done, call `list_accounts` to confirm the new account.

## iCal feed

1. Call `connect_ical_feed` with the `url` (`https://` or `webcal://`). Add `name` for a readable label.
2. A public feed connects at once and returns the new `account_id`. Adding the same URL again does nothing new.
3. If the feed needs a login, nothing is connected yet. The answer has `status: "needs_login"` and a `connect_url`. Give the user the `connect_url`. The user enters the feed link and its login on the SYNCDATE page.
4. Call `list_accounts` afterwards to confirm.

An iCal feed is read-only. SYNCDATE can read it and copy from it. It cannot write to it.

## Lost access

When `list_accounts` or an error says an account needs attention, call `reauth_account` with its `account_id`.

- Google or Outlook: it returns an `authorize_url` and a `poll_token`. Do steps 2 to 4 of "Google or Outlook".
- CalDAV or iCal: it returns a `connect_url`. Give it to the user. The user enters the new login on that page. For iCloud, the user makes a new app-specific password first.

Afterwards, `list_accounts` shows the account status.

## Rename, show or hide

- `rename_account` sets a nickname of up to 50 characters. Pass `null` to clear it.
- `set_calendar_visibility` shows or hides calendars in the SYNCDATE calendar view. Send `entries` with `accountId`, `providerCalendarId` and `hidden`.

## Disconnect

`disconnect_account` is permanent.

1. Name the account and say that the change is permanent.
2. Wait for an explicit yes.
3. Call it with `account_id`.

The tool refuses two cases:

- The account the user signs in to SYNCDATE with.
- An account whose calendars are in an active sync. Call `list_syncs` and show which syncs use it. The user must delete those syncs first (see `set-up-sync`). Do not delete a sync without the user's yes.

## Example requests

- "Add my iCloud calendar."
- "My Outlook calendar stopped showing up. Can you fix it?"
- "Subscribe to this holiday calendar: webcal://example.com/holidays.ics"
