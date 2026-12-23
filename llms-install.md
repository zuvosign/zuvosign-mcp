# Installing the ZuvoSign MCP server (for Cline and other AI agents)

ZuvoSign's MCP server is a **remote** server. There is nothing to clone, build or run on this computer, and no API key
to paste: the person signs in to their own ZuvoSign account in the browser.

## Steps

1. Add this entry under `mcpServers` in Cline's MCP settings file (Cline panel, MCP Servers, Configure, "Configure MCP
   Servers"; for the Cline CLI the file is `~/.cline/data/settings/cline_mcp_settings.json`). Keep any servers that are
   already there.

   ```json
   {
     "mcpServers": {
       "zuvosign": {
         "type": "streamableHttp",
         "url": "https://api.zuvosign.com/mcp",
         "disabled": false,
         "autoApprove": []
       }
     }
   }
   ```

   `"type": "streamableHttp"` must be written: without it Cline uses the older SSE transport, which this server does
   not offer.

2. Start the sign in. In the Cline CLI run `cline mcp`, choose the `zuvosign` server and "Authorize OAuth". In the
   editor, Cline shows an authorize button for the server. A ZuvoSign page opens in the browser: the person signs in
   (or makes a free account) and chooses **Allow**.

3. Check: the server shows 11 tools, among them `send_pdf_for_signature`, `confirm_send`, `get_request_status` and
   `verify_pdf`. Call `list_requests` once to see that the connection works.

## Rules for the agent

- Keep `autoApprove` empty. Every call that sends, reminds or cancels must be approved by the person.
- When a send tool answers "Ready to send", nothing has been emailed yet: show the person the title, every signer and
  the message, and call `confirm_send` only after they say yes.
- Never put a ZuvoSign API key into the settings file. The browser sign in is the only step needed.
- If the person has no ZuvoSign account, they can make one on the sign in page.

## Remove it

Delete the `zuvosign` entry from the settings file, and remove the connection in ZuvoSign under Settings, Connected
apps.
