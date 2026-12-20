---
name: whatsapp-flows
description: Build, check, preview and publish WhatsApp Flows (Meta's in-chat forms such as booking, feedback or lead forms) from Tick without opening Meta's dashboard. Use when the user wants to create or fix a WhatsApp Flow, or has Flow JSON to validate.
---

# Build a WhatsApp Flow

A WhatsApp Flow is a form that opens inside the chat. You write it as JSON, Tick checks it, saves it as a **draft** on the
business's WhatsApp account, gives a **preview link**, and only goes live when the user says so.

These tools are separate from `list_flows` / `trigger_flow`, which are Tick's automation workflows.

## The loop

1. **Write the JSON** in Meta's Flow format (`version`, `screens`, each with `id`, `title`, `layout.children`; the last screen
   has `"terminal": true` and a Footer whose action is `complete`). Keep it to what the user asked for: a form of 2 to 4 screens
   is normal. Do not invent a backend: use only screens, inputs and Footer actions unless the user has an endpoint.
2. **`validate_whatsapp_flow`** with `flowJson`. It changes nothing. Fix every error (each has a `path` and often a `hint`)
   and run it again until `valid` is true. Warnings are limits that usually bite (text too long); fix them when cheap.
   Common slips it catches: `RadioButtons` (Meta calls it `RadioButtonsGroup`), a `navigate` to a screen that does not exist,
   two inputs with the same `name`, a screen id of `SUCCESS`, no terminal screen, a Footer missing on the last screen.
3. **`save_whatsapp_flow`** with a `name` and the JSON. It re-checks, saves a draft, uploads it to Meta and returns Meta's own
   `validation_errors` plus a `preview_url`. If `meta.validation_errors` is not empty, fix those and save again (same name
   updates the same draft). If `meta.skipped_reason` says no WhatsApp account is connected, tell the user to connect one in
   Tick (Settings, then WhatsApp); the draft is kept meanwhile.
4. **Show the user the `preview_url`** and ask them to click through it. Do not call a flow finished before they have seen it.
5. **Publish only when asked.** `publish_whatsapp_flow` makes it live and **Meta then freezes it**: it cannot be edited, only
   replaced. Say that in one sentence, wait for a clear yes, then pass `confirm: true`. If Meta keeps it as a draft, read
   `validation_errors`, fix, save and publish again.
6. **Try it on a phone** (after publishing): `send_interactive` with `kind: "flow"`, `flowId` set to the flow's Tick id (the
   `id` returned by save, not Meta's), and a `flowCta` button label. This sends a real WhatsApp message to the chat you pick,
   so ask the user which chat first; it only works inside the 24-hour window.

## Rules

- A **published** flow cannot be changed. To change it, save under a new name (for example "Table booking v2") and publish that.
- Before publishing, `get_whatsapp_flow` shows what is saved. Never publish JSON the user has not seen in the preview.
- Flows that call a server (`data_exchange`) need `"data_api_version": "3.0"` and a `routing_model`; the validator tells you
  when they are missing. Do not add `data_exchange` unless the user has a backend for it.
- The key needs `flows:read` to check and preview and `flows:write` to save and publish. With the Claude connector that means
  the "Read, reply and bulk" level. If a tool says permission denied, tell the user which one.
- Never put customers' personal data in Flow JSON examples. Use made-up values.

## Order of fields Meta likes (so first saves pass)

```json
{
  "version": "6.0",
  "screens": [
    {
      "id": "DETAILS",
      "title": "Book a table",
      "layout": {
        "type": "SingleColumnLayout",
        "children": [
          { "type": "TextHeading", "text": "Reserve your table" },
          { "type": "TextInput", "name": "guest_name", "label": "Your name", "input-type": "text", "required": true },
          { "type": "Dropdown", "name": "party_size", "label": "Guests", "required": true,
            "data-source": [{ "id": "2", "title": "2 people" }, { "id": "4", "title": "4 people" }] },
          { "type": "DatePicker", "name": "day", "label": "Date" },
          { "type": "Footer", "label": "Continue",
            "on-click-action": { "name": "navigate", "next": { "type": "screen", "name": "THANKS" },
              "payload": {} } }
        ]
      }
    },
    {
      "id": "THANKS",
      "title": "Done",
      "terminal": true,
      "success": true,
      "layout": {
        "type": "SingleColumnLayout",
        "children": [
          { "type": "TextBody", "text": "We have your request." },
          { "type": "Footer", "label": "Close", "on-click-action": { "name": "complete", "payload": {} } }
        ]
      }
    }
  ]
}
```

To pass an input on to the next screen, put Meta's form reference for that input's name in the payload; the
validator says when the format is wrong. Text over about 80 characters in a heading, 35 in a
button, or 30 in an option title will be cut or refused.
