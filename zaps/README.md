# Zaps: a Zapier-style inbound webhook router in Swirls

One catch-all webhook URL in, routed automations out. Five `.swirls` files replace the core of a Zapier account: triggers, filters, paths, multi-step actions, per-item iteration, human approval steps, and task history.

## Architecture

```
                         POST /webhooks/inbound_event
                         (X-Inbound-Token verified)
                                   |
                            route_event workflow
                       normalize -> switch by event_type
                          /        |         \        \
                     lead_events payment_events support_events
                          |        |         |          \
                     zap_leads zap_payments zap_support   (all events)
                      (5 min)    (5 min)     (5 min)        |
                                                        event_log
                                                            |
                                                      daily ops digest
```

The router never knows about its consumers. Each topic stream is an append-only queue; each zap polls it, dedupes against its own processed log, and acts. Adding a new zap means adding a new file - the router is untouched.

## Files

| File | What it replaces in Zapier |
|---|---|
| `router.swirls` | Webhooks by Zapier trigger + Paths. One token-verified webhook, a switch routes by `event_type` onto four streams (`lead_events`, `payment_events`, `support_events`, `event_log`) |
| `zap_leads.swirls` | New lead -> enrich -> filter -> notify. A `map` node AI-scores EVERY new lead in the batch (hot/warm/cold); hot leads email sales with the reasoning |
| `zap_payments.swirls` | Stripe -> Paths -> Gmail + Slack. Failed payments get a dunning email and a Slack alert; successes get a Slack celebration |
| `zap_support.swirls` | The one Zapier can't do: AI triage, urgent tickets escalate instantly, normal ones get an AI-drafted reply a human approves or edits before it sends |
| `digest.swirls` | Task history. Daily AI-written summary of the last 24h of routed events, emailed, with counts persisted for trends |

## Setup

```sh
bunx swirls env set INBOUND_TOKEN       # invent a long random string
bunx swirls env set SLACK_WEBHOOK_URL   # Slack incoming webhook for the payments zap
```

AI nodes use OpenRouter (`OPENROUTER_API_KEY` inferred); email nodes use Resend (vendor-managed). Replace the placeholder addresses (`sales@example.com`, `oncall@example.com`, `billing@example.com`, `you@example.com`) and the billing URL in `zap_payments.swirls`.

Deploy, then point any app at the webhook:

```sh
curl -X POST <webhook-url> \
  -H "Content-Type: application/json" \
  -H "X-Inbound-Token: <your token>" \
  -d '{
    "event_type": "lead",
    "source": "landing_page",
    "payload": {
      "email": "jane@acme.com",
      "name": "Jane Doe",
      "company": "Acme",
      "website": "https://acme.com",
      "message": "We need this for a team of 40, what does enterprise pricing look like?"
    }
  }'
```

Within 5 minutes the lead is AI-scored and, if hot, sales has an email explaining why.

Event types recognized by the router:

- lead: `lead`, `contact`, `signup`, `form_submission`, `demo_request`
- payment: `payment`, `invoice`, `charge`, `subscription`, `refund` (payload `status`/`kind` decides failed vs succeeded)
- support: `support`, `ticket`, `message`, `complaint`, `feedback`
- anything else -> logged to `event_log` as `other` (the digest will tell you when these pile up)

Validate any change with:

```sh
bunx swirls doctor
```

## Design notes

- **Streams are the queues.** Topic streams decouple intake from processing exactly like Zapier's internal task queue, except you can read yours.
- **Exactly-once per zap.** Each consumer persists processed event ids to its own stream and filters against it. Append-only dedupe, no UPDATE statements.
- **Polling cadence is the latency.** 5-minute ticks match Zapier's non-instant plans. Crank the cron if you want faster.
- **The approval step is native.** `zap_support` pauses mid-automation for a human review with an editable reply field. In Zapier this requires duct tape (Slack reactions + a second zap) or doesn't exist.
- **Batch handling is one node.** The `map` node in `zap_leads` processes up to 10 leads per tick with concurrency 2. Zapier bills each of those as a task.

## Known simplifications

- Payments and support handle one event per 5-minute tick (leads handle 10 via `map`). Mirror the `map` pattern if your volume needs it.
- The router trusts `event_type` from the sender. A hardened version would add per-source tokens (one secret var per sender) or signature verification (e.g. Stripe's `Stripe-Signature`) in an upstream `code` node.
- `event_log` stores the raw payload as an untyped object - by design, it is the audit trail.
