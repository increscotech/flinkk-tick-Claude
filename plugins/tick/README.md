# Flinkk Tick plugin for Claude Code

Use your Tick WhatsApp workspace from Claude: read and answer chats, send approved templates, look
up contacts and calls, run small broadcasts, and get a plain-language report. Anything that sends a
message asks you first.

## Get started

1. Add the Flinkk Tick plugin from the Claude plugin directory. Nothing to copy: it signs in with your Tick account.
2. When Claude asks you to sign in to Tick (or from Claude Code's list of MCP servers, pick `tick` and choose
   **Authenticate**), sign in, pick the workspace and approve.
3. Ask "what's new on WhatsApp?".

This repository is public. It holds only the plugin; the Tick app itself is closed source.

## What's inside

- MCP server: Tick's hosted MCP server, signed in with your Tick account (OAuth). The tool list comes from
  Tick, so new tools appear without updating the plugin.
- Skills: `setup`, `check-chats`, `send-whatsapp`, `broadcast`, `daily-report`, `whatsapp-flows` (build, preview and publish WhatsApp Flows).

## What it can do in your name

The `tick` server acts on your Tick workspace as you. Besides reading, its tools can:

- **Send WhatsApp messages** to your customers from your business number: text replies (`send_message`),
  approved templates (`send_template`), buttons, lists and form launchers (`send_interactive`),
  and messages to WhatsApp groups (`send_group_message`).
- **Send to many people at once**: a broadcast to up to 50 contacts per call (`trigger_broadcast`), group invites
  (`create_group`, `invite_to_group`), an automation workflow that may message a contact (`trigger_flow`)
  and an AI agent run that may message contacts (`run_agent`, which has a dry run that sends nothing).
- **Publish**: put a WhatsApp Flow (an in-chat form) live on Meta (`publish_whatsapp_flow`). This cannot
  be undone; the flow can only be replaced. Saving a draft (`save_whatsapp_flow`) uploads it to Meta but
  does not make it live.
- **Change and remove records**: create and edit contacts, add and remove tags, add internal notes,
  create bookings and cancel bookings (`cancel_booking` frees the slot and does not message the customer).
- **Read calls**: list your WhatsApp calls and, if asked, their transcripts (`list_calls`).

It cannot delete contacts, chats or messages, take or move money, or change who has access to your
workspace. When you sign in you choose read only, reply (send and edit contacts) or full access;
broadcasts, automations and AI agent runs need full access. To change it, clear the authentication for `tick` in
Claude Code's MCP server list and sign in again. Claude Code asks before it runs any of these tools unless
you have allowed the tool, and the plugin's skills confirm the exact message and recipients before sending.

## Calls and the people on them

Tick can answer your WhatsApp calls with an AI receptionist and keeps a transcript. Every caller the AI
answers hears, right after the greeting, that they are talking to an AI assistant and that the business
keeps a written transcript of the call (in English, Tamil, Telugu or Hindi). When a teammate answers or
places a call in Tick, the caller first hears a recorded notice, "Just so you know, this call is recorded
so our team has a written transcript", and only then does recording start. If the notice cannot play,
the call is not recorded. Through this plugin Claude can only read these call logs and transcripts.

A connection sees one workspace only. To use another workspace, clear the authentication for `tick` in Claude Code's MCP server list and sign in again.
