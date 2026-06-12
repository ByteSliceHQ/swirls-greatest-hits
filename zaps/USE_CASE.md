# Use case: retire your per-task automation bill with one webhook and five Swirls files

**Category:** Replace per-task automation SaaS with an owned event router.
**Audience:** Anyone paying Zapier/Make per task: startups gluing Stripe + CRM + Slack + support together, agencies running client automations, ops people who outgrew the free tier.
**Artifact:** Five `.swirls` files. One inbound webhook URL. Zero servers, zero queues to operate, zero per-task billing.

## The pitch

Zapier's product is four things: a webhook that catches events, a router that branches on them, actions that call other APIs, and a task history page. Its business model is metering every event that passes through.

Swirls has all four as language primitives. The build in this directory is a **hub-and-spoke event router**: one token-verified webhook ingests everything, a switch routes events onto topic streams, and independent "zap" files consume those streams on their own schedules. The router doesn't know its consumers exist - shipping a new automation is adding a file, not editing the hub.

The kicker is the economics. The lead zap AI-scores ten leads per tick with a `map` node. On Zapier, every one of those is a billed task, and the AI step is another product tier. Here it is a node with `maxItems: 10, concurrency: 2`.

## Primitive-by-primitive mapping

| Zapier concept | Swirls primitive | Where |
|---|---|---|
| Webhooks by Zapier (trigger) | `webhook` block with shared-secret header verification baked into the declaration | `router.swirls` |
| Paths (branching) | `switch` node with labeled edges | `router.swirls`, every zap |
| Filters ("only continue if...") | `switch` -> a no-op `code` leaf on the skip branch, or a stream `condition` | every zap |
| Formatter (data mapping) | `code` nodes - real TypeScript, not a dropdown DSL | `router.swirls` branch nodes |
| Internal task queue | versioned `stream` blocks as append-only topics; consumers poll with `type: stream` nodes | `router.swirls` -> all zaps |
| Looping (paid add-on) | `map` node: per-item subgraph with its own AI call, branch, and email | `zap_leads.swirls` |
| Multi-step zaps | a `flow` DAG: triage -> branch -> draft -> approve -> send | `zap_support.swirls` |
| AI by Zapier | `ai` nodes with structured-output schemas, mid-pipeline | leads + support zaps |
| Human-in-the-loop (barely exists) | `review` block: pause mid-automation, approve / edit / reject in the Portal | `zap_support.swirls` |
| App actions (Gmail, Slack) | `email` node, `http` node to any API, secrets from the vault | payments + support zaps |
| Task history page | `event_log` stream + a daily AI-written digest email | `router.swirls`, `digest.swirls` |
| Deduplication (DIY with Storage) | each zap's processed-ids stream; exactly-once without a database | every zap |

## What the builder did NOT have to operate

- **No queue infrastructure.** Topic streams are provisioned on deploy, schema-versioned, append-only.
- **No retry logic.** `failurePolicy: { strategy: "retry" }` on the flaky HTTP calls.
- **No approval app.** The support zap's pause-edit-approve flow is a `review` block; the inbox is the Portal.
- **No per-connector pricing.** An action is an `http` node; any API with a URL is an "integration."
- **No task metering anxiety.** Run the ticks every minute if you like.

## The demo arc

1. `curl` a fake lead at the webhook. Show it land in `event_log` and `lead_events`.
2. Five minutes later: sales has an email - "Score 88 (hot)" - with the AI's reasoning.
3. `curl` a failed payment. Customer gets a dunning email; Slack gets the red alert.
4. `curl` an angry support message. It escalates instantly. Send a calm one: an AI-drafted reply appears in the Portal waiting for approval, with an edit box. Approve it; the customer gets the email.
5. Next morning: the ops digest summarizes all of it, flags the spike in unrecognized events, and suggests a fix.
6. Add a brand-new automation (say, churn alerts) by dropping in a sixth file. The router never changed.

## Generalizes to

Hub-and-spoke event routing is the skeleton for:

- Stripe/Paddle billing event handling (dunning, win-back, revenue alerts)
- Product-led-growth signal routing (signup -> enrich -> score -> CRM + Slack)
- Form intake for agencies (one URL per client, topic stream per client)
- Alert fan-out from monitoring tools with AI summarization and on-call escalation
- Any "when X happens anywhere, do Y in three other systems" glue currently rented from Zapier

## Honest caveats (credibility section)

- 5-minute polling matches Zapier's standard plans, not its "instant" triggers; the webhook intake itself IS instant - only cross-zap hand-off polls.
- The router trusts the sender's `event_type`; production hardening means per-source tokens or signature verification upstream.
- Zapier's 7,000-app catalog is real value if you can't write an `http` node. This use case targets people who can.
