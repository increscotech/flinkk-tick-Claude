# Flinkk Tick plugin for Claude Code

Use your Tick WhatsApp workspace from Claude: read and answer chats, send approved templates, look
up contacts and calls, run small broadcasts, and get a plain-language report. Anything that sends a
message asks you first.

## Install

1. In Tick, open **Settings → MCP Server** and click **Connect to Claude**. Copy the key.
2. In Claude Code:
   ```
   /plugin marketplace add increscotech/flinkk-tick-claude
   /plugin install tick@flinkk-tick
   ```
   Paste the key when Claude Code asks for **Tick key**.
3. Run `/mcp` to check `tick` is connected, then ask "what's new on WhatsApp?".

This repository is public. It holds only the plugin; the Tick app itself is closed source.

## What's inside

- MCP server: Tick's hosted `/api/mcp` (HTTP), authenticated with your key. The tool list comes from
  Tick, so new tools appear without updating the plugin.
- Skills: `setup`, `check-chats`, `send-whatsapp`, `broadcast`, `daily-report`, `whatsapp-flows` (build, preview and publish WhatsApp Flows).

A key sees one workspace only. To use another workspace, make a key there and update the plugin
setting (`/plugin` → tick).
