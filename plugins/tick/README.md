# Flinkk Tick plugin for Claude Code

Use your Tick WhatsApp workspace from Claude: read and answer chats, send approved templates, look
up contacts and calls, run small broadcasts, and get a plain-language report. Anything that sends a
message asks you first.

## Install

1. Nothing to copy: the plugin signs in with your Tick account.
2. In Claude Code run:
   ```
   /plugin marketplace add increscotech/flinkk-tick-claude
   /plugin install tick@flinkk-tick
   ```
3. Run `/mcp`, select `tick` and choose **Authenticate**: sign in to Tick, pick the workspace and approve.
4. Ask "what's new on WhatsApp?".

This repository is public. It holds only the plugin; the Tick app itself is closed source.

## What's inside

- MCP server: Tick's hosted `/api/mcp` (HTTP), signed in with your Tick account (OAuth). The tool list comes from
  Tick, so new tools appear without updating the plugin.
- Skills: `setup`, `check-chats`, `send-whatsapp`, `broadcast`, `daily-report`, `whatsapp-flows` (build, preview and publish WhatsApp Flows).

A connection sees one workspace only. To use another workspace, clear the authentication in `/mcp` and sign in again.
