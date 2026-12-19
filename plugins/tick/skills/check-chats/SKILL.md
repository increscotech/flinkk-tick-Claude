---
name: check-chats
description: Check the Tick WhatsApp inbox and help answer customers. Use when the user asks what's new on WhatsApp, who is waiting for a reply, to summarise chats or calls, or to reply to a WhatsApp customer through Tick.
---

# Check WhatsApp chats in Tick

1. Start with `get_workspace_overview` for the headline: open chats, unread messages, missed calls.
2. `list_conversations` with `status: "OPEN"` lists who is waiting (newest first). For each chat the
   user cares about, read it with `get_conversation_messages`.
3. Summarise in plain language: who wrote, what they want, how long they have waited, and a
   suggested reply. Use the contact's name, not their ID; show phone numbers only if there is no name.
4. Missed or recent calls: `list_calls` (pass `status: "MISSED"` for missed ones, `includeTranscript: true`
   only when the user wants what was said).

## Replying

- Draft the reply and **show it to the user before sending**. Send only after they say yes, with
  `send_message` (text) or `send_interactive` (buttons/list).
- WhatsApp only allows a free-text reply within 24 hours of the customer's last message. If the last
  inbound message is older than that, `send_message` fails: offer an approved template instead
  (see the send-whatsapp skill).
- Use `create_note` for internal notes the customer should not see.
- Never send to a chat the user did not pick, and never send the same message twice after an error
  without checking `get_conversation_messages` first.
