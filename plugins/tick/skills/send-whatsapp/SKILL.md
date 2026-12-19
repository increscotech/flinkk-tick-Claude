---
name: send-whatsapp
description: Send a WhatsApp message or approved template to one customer through Tick. Use when the user asks to message, notify, follow up with or send a template to a specific WhatsApp contact.
---

# Send a WhatsApp message with Tick

1. Find the person: `list_contacts` with `search` (name or number), then `get_contact` for their
   recent conversations. If there is no contact yet, `create_contact` with their WhatsApp number in
   international format without `+` (for example `919876543210`), after the user confirms.
2. Decide what can be sent:
   - The customer wrote in the last 24 hours: free text is fine (`send_message`).
   - Otherwise WhatsApp requires an **approved template**. `list_templates` with `status: "APPROVED"`,
     then `get_template` to see its text and which `{{1}}`, `{{2}}`… slots need values.
3. Show the user exactly what will go out (the filled-in template text or the message) and to whom.
   **Send only after they confirm.**
4. Send with `send_template` (pass `components` only when the template has variables) or
   `send_message`. Both need the contact's `conversationId` from `get_contact`. A brand-new contact
   has no conversation yet: send the first template as a one-person broadcast
   (`trigger_broadcast` with `type: "template"`, `templateName`, `templateLanguage` and their contact id),
   which needs the broadcasts permission. Broadcasts send templates without variables only, so pick a template
   with no `{{1}}` slots for this. Report the result; if Meta returns an error, explain it in plain words
   (for example "outside the 24-hour window" or "template paused") rather than retrying blindly.
