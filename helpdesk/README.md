# Helpdesk: an Intercom-lite in one Swirls file

Tickets arrive via a token-verified webhook. A KB-grounded agent drafts the answer using two tools - knowledge-base search and requester history - escalates anything it cannot resolve confidently, and every outbound reply is human-approved and carries a CSAT link feeding the `pulse/` NPS pipeline.

## How it works

- `add_kb_article` form -> `kb_articles` stream. The `lookup_kb` tool ranks articles by keyword overlap; `requester_history` pulls the requester's past tickets from `ticket_log` (note the filtered stream read: `from_email: { eq: ... }`).
- The `support_brain` agent must ground answers in KB results; for uncovered questions, anger, billing disputes, security, or data loss it replies `ESCALATE: <reason>`, which routes the raw ticket plus the agent's reasoning to a human inbox.
- Confident drafts pause at a `review` block (approve / edit / drop) before the reply email is sent with a CSAT survey link.

## Setup

```sh
bunx swirls env set TICKET_TOKEN        # webhook shared secret
bunx swirls env set OPENROUTER_API_KEY  # agent + tools
```

Seed 5-10 KB articles, point your contact form or inbox automation at the webhook, replace the `@example.com` addresses and the CSAT URL (use your deployed `pulse/` survey URL).

## Caveats

- Keyword KB ranking, not embeddings - fine to ~100 articles; swap `rank` for an `ai` embed pipeline beyond that.
- One review per reply is deliberate; loosen to auto-send by removing the review block once trust is earned.
- No shared-inbox UI: the Portal review queue IS the inbox.
