# Install SYNCDATE (instructions for an AI agent)

For a one-time comparison or plan, add only `syncdate-planner` at https://syncdate.app/api/agents/mcp using streamable HTTP. No sign-in is needed. Use [plan-calendar-sync](skills/plan-calendar-sync/SKILL.md). The remaining steps apply to managed sync and account tools.

SYNCDATE is a remote MCP server. There is nothing to download or build, and no API key. Sign-in is OAuth in the user's browser.

- Server name: `syncdate`
- URL: `https://syncdate.app/api/mcp`
- Transport: streamable HTTP
- Auth: OAuth, completed by the user in a browser

## Steps

1. Add the URL as a remote MCP server in your own configuration. If you can edit your MCP settings, add this entry (adjust the key names to your client):

   ```json
   {
     "mcpServers": {
       "syncdate": {
         "type": "http",
         "url": "https://syncdate.app/api/mcp"
       }
     }
   }
   ```

   Gemini CLI uses `"httpUrl"` instead of `"url"`. If you cannot edit your settings, tell the user how to add a custom remote MCP server in your client's menus, one step at a time.
2. Ask the user to complete the sign-in in their browser, and wait until they say it is done.
3. Check that it works, read only: call `list_accounts`, then `list_available_calendars`. Tell the user which accounts and calendars you can see.
4. If a calendar is missing, use the `connect-calendars` skill.
5. Optional: if your client supports skills, copy the folders in `skills/` of this repository into your skills directory. Start with `skills/syncdate/SKILL.md`.

## Rules

- Do not change anything until the user says so. Ask before you create, change or delete events, syncs or accounts.
- Never ask for a password, code or token in chat. The user signs in to every calendar account on a web page.
- If a tool refuses, tell the user plainly what it said. Point them to their SYNCDATE account settings at https://syncdate.app.
- If a step fails, show the user the exact error.

Docs for agents: https://syncdate.app/mcp.md. Support: support@syncdate.app.
