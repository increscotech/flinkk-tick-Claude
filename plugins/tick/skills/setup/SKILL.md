---
name: setup
description: Connect the Flinkk Tick plugin to a Tick WhatsApp workspace. Use when the user wants to set up or connect Tick, switch Tick workspace, or when a Tick tool returns 401 Unauthorized or "Permission denied".
---

# Set up the Tick plugin

The plugin talks to Tick with a **Tick key** (it starts with `flkk_`). One key belongs to one
workspace and only ever sees that workspace.

Walk the user through these steps:

1. Open https://tick.flinkk.io/settings/mcp and pick the workspace in the sidebar's workspace switcher.
2. Under **Connect to Claude**, leave "Also let Claude send broadcasts and run automations" off unless
   they need it, and click **Connect to Claude**. Copy the key (shown once).
3. In Claude Code run `/plugin`, open **tick**, and paste the key into **Tick key**.
4. Run `/mcp` and reconnect `tick` (or restart Claude Code), then call `whoami` and
   `get_workspace_overview` to confirm the right workspace shows up.

Never ask the user to paste the key into the chat. It goes in the plugin settings, which keep it in
the system's secure storage.

- `401 Unauthorized`: the key was revoked, expired or mistyped. Make a new one (step 2) and update the plugin setting.
- `Permission denied: … missing "x:y"`: the key lacks that permission. Make a new key with the
  broadcasts/automations box ticked if they need those, or ask a workspace owner to make one.
- Only workspace owners and admins can make keys.
