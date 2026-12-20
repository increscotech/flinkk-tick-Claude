---
name: setup
description: Connect the Flinkk Tick plugin to a Tick WhatsApp workspace. Use when the user wants to set up or connect Tick, switch Tick workspace, or when a Tick tool asks to sign in, returns 401 Unauthorized or "Permission denied".
---

# Set up the Tick plugin

The plugin connects to Tick's hosted MCP server and signs in with **Sign in with Tick** (OAuth). The
person picks the workspace on the consent screen, and the connection only ever sees that workspace.

Walk the user through these steps:

1. In Claude Code open the list of MCP servers, select `tick` and choose **Authenticate**. A browser window opens.
2. Sign in to Tick, choose the workspace, and approve. Leave broadcasts and automations off unless
   they need them.
3. Back in Claude Code, call `whoami` and `get_workspace_overview` to confirm the right workspace shows up.

To switch workspace, open the list of MCP servers, select `tick`, clear the authentication, and sign in again.

- `401 Unauthorized` or a sign-in prompt: the sign-in expired or was revoked. Authenticate again (step 1).
- `Permission denied: … missing "x:y"`: the connection lacks that permission. Sign in again and tick the
  broadcasts/automations box, or ask a workspace owner or admin.
- Never ask the user to paste a password or key into the chat.
