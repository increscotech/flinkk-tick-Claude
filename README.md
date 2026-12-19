# Flinkk Tick plugin for Claude Code

Use your [Flinkk Tick](https://tick.flinkk.io) WhatsApp workspace from Claude: read and answer chats,
send approved templates, look up contacts and calls, run small broadcasts, build WhatsApp Flows and
call the Tick API. Anything that sends a message asks you first.

```
/plugin marketplace add increscotech/flinkk-tick-claude
/plugin install tick@flinkk-tick
```

Get your key in Tick under **Settings → MCP Server → Connect to Claude**, and paste it when Claude Code
asks for **Tick key**. Details: [plugins/tick/README.md](plugins/tick/README.md) and https://tick.flinkk.io/docs/mcp.

This repository is generated from the Tick app's `plugins/tick`; it holds no application code or secrets.
