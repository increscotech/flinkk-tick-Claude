---
name: daily-report
description: Give a plain-language report on how the Tick WhatsApp workspace is doing. Use when the user asks for a WhatsApp summary, daily or weekly report, delivery problems, or "how are our messages doing".
---

# WhatsApp report from Tick

Only read; this report never sends anything.

1. `get_workspace_overview`: numbers connected, open and unread chats, contacts, approved templates,
   calls this week.
2. `list_phone_numbers`: flag any number whose status is not connected, whose quality rating is
   YELLOW or RED, or whose messaging limit is low. A RED rating means WhatsApp may restrict the number.
3. `get_message_stats` (default 7 days, or the period the user asks for): received, sent, delivered,
   read, failed. Turn the top failure reasons into plain advice (for example, error 131047 means the
   customer has not written in 24 hours, so a template is needed).
4. `list_calls` with `status: "MISSED"` for calls nobody answered.

Write it as a short report: what's good, what needs attention, and the one or two things to do next.
Avoid IDs and jargon; say "WhatsApp approval" instead of "template status", "number health" instead of
"quality rating".
