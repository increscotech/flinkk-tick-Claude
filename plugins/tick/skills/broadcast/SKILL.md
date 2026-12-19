---
name: broadcast
description: Send one WhatsApp message to a small group of Tick contacts (a broadcast). Use when the user wants to message several customers at once, announce something, or run a small campaign through Tick.
---

# Send a small WhatsApp broadcast

Broadcasts reach many people and cannot be taken back, so be careful.

1. Check the key can do it: if `trigger_broadcast` says permission denied, tell the user to make a
   key with "Also let Claude send broadcasts and run automations" ticked (setup skill).
2. Build the list with the user: `list_contacts` (use `search` for names or numbers; `get_contact` shows a contact's tags). Tick takes at
   most **50 contacts per call**; split larger lists and say so.
3. Marketing to people who have not written in the last 24 hours needs an **approved template**
   (`list_templates` with `status: "APPROVED"`, then `get_template`); pass `type: "template"`,
   `templateName` and `templateLanguage`. Broadcasts send templates without variables only, so pick a template
   with no `{{1}}` slots for this. Free text only reaches people
   inside the 24-hour window.
4. Show the user: the message or template, the number of recipients, and a few names from the list.
   **Ask for an explicit yes before calling `trigger_broadcast`.** Never send a broadcast the user did
   not ask for.
5. After sending, report what Tick returned. `get_message_stats` a little later shows delivered, read
   and failed counts.
