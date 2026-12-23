# ZuvoSign

This power connects Kiro to ZuvoSign, an e-signature service, through ZuvoSign's remote MCP server. It works with the
person's own ZuvoSign account: the first time, a ZuvoSign page opens in the browser, they sign in and choose Allow.

## What it covers

- Send a PDF to one or more people to sign by email, or send a saved template.
- See who has signed, send a reminder, cancel a request.
- Get links to the signed PDF and its certificate of completion.
- Check the signatures in any signed PDF.

## Where to start

The `zuvosign` skill has the steps. The one rule that matters most: nothing is sent until the person has seen the
title, every signer and the message, and said yes.
