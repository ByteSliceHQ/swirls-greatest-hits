# Use case: AI support that escalates honestly, without per-resolution fees

**Category:** Replace the AI tier of support SaaS (Intercom Fin, Zendesk AI agents) for small teams.
**Audience:** Teams paying per-seat PLUS per-AI-resolution, who want grounded answers, honest escalation, and a human veto on every send.
**Artifact:** One `.swirls` file: webhook intake, KB-grounded agent with tools, escalation, human-approved replies, CSAT loop.

## The pitch

Intercom charges ~$0.99 per AI resolution on top of seats. Mechanically, an AI resolution is: search the KB, check requester history, write a grounded reply, know when to hand off. Those are two tool workflows, an `agent` block with a strict system prompt, and a switch on `ESCALATE:`. The two trust features enterprises ask for - *grounding* and *honest refusal* - are the system prompt's first two rules, and the human approval gate means the AI never speaks to a customer unsupervised.

| Their feature | Here |
|---|---|
| AI agent w/ knowledge base | `agent` block + `lookup_kb` tool over the KB stream |
| Customer context | `requester_history` tool - filtered stream read by email |
| Handoff to human | `ESCALATE:` prefix -> raw ticket + reasoning to the team inbox |
| Reply approval | `review` block with body override |
| CSAT | survey link into the `pulse/` NPS pipeline - cross-pipeline composition |

## Demo arc

Seed the KB with your pricing FAQ. Send "how does the Pro plan trial work?" - the agent cites the KB, the draft lands for approval, one click sends it. Send "I was double-charged and I am furious" - it escalates with a one-line reason instead of improvising a refund policy. Friday's pulse report shows the CSAT trend.

## Honest caveats

Keyword retrieval, not semantic search; no live-chat widget (webhook + email channel only); resolution quality is bounded by KB quality - same as the incumbents, just visible here.
