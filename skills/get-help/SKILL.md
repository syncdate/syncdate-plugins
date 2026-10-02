---
name: get-help
description: Help the user reach SYNCDATE support, or find a written answer. Use when the user asks to contact support, report a bug, ask about billing or their plan, request a feature, or when a problem cannot be solved with the other SYNCDATE skills. Uses a support tool if the server offers one, otherwise gives the email and support page.
license: MIT
metadata:
  publisher: SYNCDATE (syncdate.app)
  version: "1.0.0"
---

# Get help

Goal: put the user in touch with a person at SYNCDATE with enough detail that nobody has to ask twice.

## Steps

1. Try the written answers first when the question is general. Point to the right page, then stop if it answers it:
   - Guides for symptoms (events not copying, duplicates, reminders): https://syncdate.app/guides
   - Docs for settings and plan limits: https://syncdate.app/docs
   - Account will not connect, or an employer blocks it: https://syncdate.app/support/workspace-admin
   - iCloud and CalDAV app-specific passwords: https://syncdate.app/support/caldav-app-passwords
   - Plans and prices: https://syncdate.app/pricing
2. If the user needs a person, check your tool list for a SYNCDATE support tool (a tool that sends a support request). If one is listed, use it with the details from step 3. If none is listed, do not invent one.
3. Gather the facts first, and show the user what you will send:
   - What happened and what they expected, in their own words.
   - The sync name and id, if a sync is involved (`list_syncs`).
   - The last run time, status and error text (`get_sync_health`, `list_sync_runs`).
   - The affected account's provider (Google, Outlook, iCloud, CalDAV, iCal), not its password or tokens.
   - What you already tried.
   Never include passwords, tokens or full event contents. Ask the user's permission before you include any event titles.
4. Without a support tool, give the user a short, ready-to-send message and these contacts:
   - Email: support@syncdate.app. Include the account email address the user signs in with.
   - The form on https://syncdate.app/support.
   Everyone gets a reply; paid plans are answered faster. Do not promise a time.
5. Do not send anything for the user. You cannot send email. Show the message and let them send it, unless a support tool exists and the user agrees to use it.

## Not for this skill

- Billing changes, cancelling or refunds are not available through this server today. Direct the user to https://syncdate.app/support or support@syncdate.app.
- Do not try to fix a plan or sign-in problem by connecting or removing accounts.

## Legal and policy

Privacy policy: https://syncdate.app/privacy. Terms: https://syncdate.app/terms.

## Example requests

- "I want to talk to someone at SYNCDATE about my sync."
- "Report a bug: my iCloud events show up an hour late."
- "How do I cancel my plan?"
