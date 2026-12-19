---
name: tick-api
description: Write code or run commands that send WhatsApp messages through Tick's REST API, the @flinkk/tick Node SDK or CLI, or the flinkk-tick Python SDK. Use when a developer wants to integrate WhatsApp sending, webhooks or contacts into their own app or script.
---

# Build with the Tick API, CLI and SDKs

Auth is one workspace API key (`flkk_…`, Tick → Settings → API keys), read from `TICK_API_KEY`. Never put it in client-side code or commit it.

1. **Check readiness:** `npx @flinkk/tick doctor` (key valid, WhatsApp number connected, approved templates). Fix what it lists first.
2. **Send:**
   - Template (works any time): `npx @flinkk/tick send +919876543210 --template NAME --lang en --var A --var B`
   - Text (only if the person wrote in the last 24 hours): `npx @flinkk/tick send +919876543210 "Hello"`
3. **In code:**
   - Node: `npm i @flinkk/tick`, then `new Tick().messages.sendTemplate({ to, template: { name, language, body_variables } })`
   - Python: `pip install flinkk-tick`, then `Tick().messages.send_template(to=..., name=..., body_variables=[...])`
4. **Webhooks:** verify `X-Flinkk-Signature` with `verifyWebhook(secret, rawBody, header)` (Node) or `verify_webhook(...)` (Python) using the RAW request body.
5. **Errors:** `TickError` has `code`: `TEMPLATE_NOT_APPROVED` (use an approved template), `NOT_CONFIGURED` (no number connected), `PLAN_LIMIT` (Free plan limit), `RATE_LIMITED` (100/min per key).

Never retry a failed send automatically: it can message the person twice. Docs: https://tick.flinkk.io/docs/api
