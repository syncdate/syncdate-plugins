---
name: get-help
description: Contact SYNCDATE support and follow up on support requests, or change SYNCDATE account settings - email preferences, connected AI assistants, the account activity log, the billing page link and account deletion. Use when the user wants to talk to a person, report a bug, request a feature, read a reply from support, or manage their SYNCDATE account rather than their calendars.
license: MIT
metadata:
  publisher: SYNCDATE (syncdate.app)
  version: "1.1.0"
---

# Get help

Goal: put the user in touch with a person at SYNCDATE, with enough detail that nobody has to ask twice.

## File a support request

1. Collect the facts:
   - What happened, and what the user expected, in their own words.
   - The sync name and id, if a sync is involved (`list_syncs`).
   - The last run time, status and error text (`get_sync_health`, `list_sync_runs`).
   - The provider of the affected account (Google, Outlook, iCloud, CalDAV, iCal).
   - What you already tried.
2. Never include passwords, codes, tokens or booking link URLs. Ask the user before you include event titles.
3. Show the user the subject and the text you will send. Wait for a yes.
4. Call `file_support_case` with `subject`, `body`, `requestType` (`bug`, `feature`, `help` or `other`) and a new UUID as `idempotencyKey`. Use the same key only to retry the same request.
5. Tell the user that the request is filed. Do not promise a reply time.

## Follow up

- `list_support_cases` lists the user's requests and the unread count.
- `get_support_case` reads one request and its messages.
- `reply_to_support_case` sends a reply. Send `caseId`, `body`, the `expectedVersion` from your last `get_support_case`, and a new UUID as `idempotencyKey`. Show the reply text to the user and wait for a yes first.
- `mark_support_case_read` marks a request as read.

If the tools are not available, give the user these contacts:

- Email: support@syncdate.app. Include the email address the user signs in with.
- The form on https://syncdate.app/support.

You cannot send email. Show a short message that the user can send.

## Account settings

- Email preferences: `get_email_preferences` reads them. `set_email_preferences` changes `lifecycleEmails`, `monthlyDigest`, `productUpdates` or `unsubscribed`. Say the change and wait for a yes.
- Connected AI assistants: `list_mcp_connections` lists them. `revoke_mcp_connection` removes one. Name the assistant and wait for an explicit yes. If it is the connection you use, say that you then lose access.
- What happened in the account: `list_account_activity` lists actions in the user's own account, newest first. Examples: syncs created or deleted, and accounts connected or lost. It shows who did each action and when.
- Billing: `get_billing_link` returns a link to the billing page on the SYNCDATE website. Use `intent` `portal`, `cancel` or `resume`. Give the link to the user. All billing actions happen on that page.
- Delete the SYNCDATE account: `request_account_deletion` emails the account owner a link. It deletes nothing by itself. The owner signs in and confirms on the website. Ask whether to delete copied events too (`delete_events`). Wait for an explicit yes before the call.

## Other questions

For questions about settings or limits of the account, point the user to their SYNCDATE account settings at https://syncdate.app.

Privacy policy: https://syncdate.app/privacy. Terms: https://syncdate.app/terms.

## Example requests

- "I want to talk to someone at SYNCDATE about my sync."
- "Did support reply to my request?"
- "Stop the product update emails."
- "Which AI assistants can access my SYNCDATE account?"
