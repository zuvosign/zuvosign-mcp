# ZuvoSign MCP server

[![Free unlimited eSign with ZuvoSign: signed PDF, audit trail and certificate](assets/free-unlimited-esign.png)](https://zuvosign.com)

**Free unlimited eSign for solo businesses and freelancers** ([fair use applies](https://zuvosign.com/pricing)), right from your AI assistant.

Send PDFs for e-signature from your AI assistant, see who has signed, send reminders, get the signed PDF and check
the signatures in any PDF, with your own ZuvoSign account.

ZuvoSign's MCP server is **remote**: `https://api.zuvosign.com/mcp` (Streamable HTTP). There is nothing to install
or run. The first time, a ZuvoSign page opens in your browser; sign in and choose Allow. No API key is needed.

## Cline

Open the Cline panel, **MCP Servers**, **Remote Servers**: Server Name `zuvosign`, Server URL
`https://api.zuvosign.com/mcp`, Transport Type **Streamable HTTP**, **Add Server**. Then authorize it when Cline asks.
Or let Cline do it: give it [llms-install.md](llms-install.md).

## Kiro

The folder [kiro-power](kiro-power) is a Kiro power. In Kiro: **Powers**, **Add Custom Power**, **Import power from
GitHub**, and give `https://github.com/zuvosign/zuvosign-mcp/tree/main/kiro-power`. Say "send this PDF for signature"
and the power starts.

## Any other app

Add a remote MCP server with the address `https://api.zuvosign.com/mcp` and the Streamable HTTP transport. The app
signs you in with OAuth (the server tells it where).

## Tools

| Tool | What it does |
|---|---|
| `create_upload_link` | A private page where you drop one PDF (30 minutes, used once) |
| `send_pdf_for_signature` | Send a PDF to one or more people to sign |
| `send_from_template` | Send one of your saved templates |
| `confirm_send` | Send a prepared request after you said yes |
| `get_request_status` | Who has signed and who has not |
| `list_requests` | Your recent requests |
| `send_reminder` | Remind whoever has not signed |
| `cancel_request` | Stop a request |
| `get_download_links` | Links to the signed PDF and the certificate of completion (15 minutes) |
| `list_templates` | Your saved templates |
| `verify_pdf` | Check the signatures in a signed PDF (the file is not kept) |

Sending needs your yes. Keep tool approval on in your app (in Cline, leave `autoApprove` empty), so it asks you
before every send, reminder or cancel. The server's tool descriptions tell the assistant to show you the title, every
signer and the message first.

## Remove the connection

In ZuvoSign, Settings, Connected apps.

## More

- Developer docs: https://zuvosign.com/developers/docs
- Privacy: https://zuvosign.com/legal/privacy
- Terms: https://zuvosign.com/legal/terms
- Security: [SECURITY.md](SECURITY.md)
- Support: hello@zuvosign.com

Signatures are simple electronic signatures with an audit trail and the ZuvoSign seal.
