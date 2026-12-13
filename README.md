# AI Lead Scorer (Free Gemini) — n8n workflow

A single, importable n8n workflow that scores incoming sales leads 0–100 with Google Gemini's **free tier** — no paid API key needed. Send a lead to the webhook, get back a score, a hot/warm/cold category, a reason, and a suggested next action.

If the AI ever returns malformed output, a built-in rule-based fallback scores the lead instead, so the webhook always answers with valid JSON.

## How it works

```
POST /webhook/ai-lead-scorer
  → Normalize Lead      (name, phone, email, message, budget, timeline, source)
  → Validate Lead       (phone required, otherwise HTTP 400)
  → Prepare Prompt
  → AI Agent + Gemini Flash-Lite (free tier, temperature 0.3)
  → Parse Score         (JSON parse + clamp 0–100 + rule-based fallback)
  → Respond to Webhook  (score JSON)
```

Scoring bands: **hot** = 70–100 (ready to buy), **warm** = 40–69 (interested, unclear), **cold** = 0–39 (just browsing).

The fallback rules (used only when the AI reply can't be parsed): budget stated +30, urgent timeline +30 (timeline stated +10), detailed message +20 (some detail +10), email provided +10, WhatsApp/Telegram source +10. The response field `scored_by` tells you whether `ai` or `rule_fallback` produced the score.

## Setup (about 5 minutes)

1. Get a free Gemini API key at <https://aistudio.google.com/apikey>.
   **Do not enable billing** on that Google Cloud project — enabling billing switches you from the free tier to paid usage.
2. In n8n: **Workflows → Import from File** and pick `ai-lead-scorer-gemini-free.json`.
3. Open the **Google Gemini Flash-Lite** node and add a credential of type **Google Gemini(PaLM) Api** with your key. (The workflow ships with no credentials attached, on purpose.)
4. Activate the workflow and copy the production webhook URL.

Requirements: n8n with the LangChain nodes (any recent version; built and import-tested on n8n 2.50.9). Model used: `models/gemini-3.5-flash-lite`.

## Example

```bash
curl -X POST https://your-n8n.example.com/webhook/ai-lead-scorer \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Budi",
    "phone": "+6281200000000",
    "email": "budi@example.com",
    "message": "I need this for my shop, ready to pay today if the price fits.",
    "budget": "Rp5.000.000",
    "timeline": "today",
    "source": "whatsapp"
  }'
```

Example response (a lead like this scored ~90/hot in our tests — your exact score may vary slightly):

```json
{
  "name": "Budi",
  "phone": "+6281200000000",
  "email": "budi@example.com",
  "source": "whatsapp",
  "score": 90,
  "category": "hot",
  "reason": "Clear budget, urgent timeline, ready to pay today.",
  "next_action": "Contact immediately",
  "scored_by": "ai"
}
```

A lead without a phone number gets HTTP 400: `{"status":"invalid","message":"phone is required"}`.

## Free-tier quota

Gemini's free tier allows roughly **500 requests/day** on Flash-Lite models (per project; check AI Studio for your current limits). One lead = one request, so that's about 500 leads/day at $0. If you exceed the quota, requests fail until the daily reset — you are not billed, as long as billing stays disabled.

## Honest limits

- This scores a lead; it does not store it, message anyone, or follow up. Pipe the response into your CRM/Sheets/Telegram with your own nodes.
- Scores are model judgement, not ground truth. Tune the prompt in **Prepare Prompt** / the agent system message for your niche.
- Free-tier content may be used by Google to improve its products — don't send sensitive personal data you wouldn't put in a free AI tool.
- No authentication on the webhook by default. Add header auth in the Webhook node before exposing it publicly.

---

This is the free mini version. The full 5-workflow system (lead capture from web/Telegram/WhatsApp, CRM logging with dedup, timed auto follow-up, and human handover with approval) is available at https://flowzenstore.gumroad.com if you ever want the whole pipeline.
