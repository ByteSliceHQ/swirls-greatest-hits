# Use case: review response ops without the reputation-management retainer

**Category:** Replace review management SaaS (Birdeye, Podium, Trustpilot's response tooling tiers).
**Audience:** SMBs and SaaS teams whose negative reviews sit unanswered for weeks because responding is a chore nobody owns.
**Artifact:** One `.swirls` file: page watchlist, daily extraction with exactly-once dedupe, AI response drafts, human-approved batch to the team.

## The pitch

Reputation platforms charge hundreds monthly to do three things: notice new reviews, draft responses, nag you to post them. Noticing is a scrape + AI extraction + seen-key dedupe. Drafting is a per-review AI call with a tight brief (acknowledge, no excuses, one remedy). The nag is replaced by something better: a human approval gate, so responses ship same-day with editorial control intact.

| Their feature | Here |
|---|---|
| Review monitoring | daily `map` scrape + AI extraction per page |
| New-review detection | seen-keys stream - append-only dedupe |
| AI response suggestions | per-negative `ai` draft, max 5/day |
| Approval workflow | `review` block on the batch, notes passed to the team |
| Multi-location/multi-platform | it is just more rows in the watchlist stream |

## Demo arc

Watch your Trustpilot page. Tomorrow 08:00: nothing new, silence. A 2-star review lands that evening; next morning a review card shows the drafted response - specific to the complaint, no corporate mush. Approve; the team has copy-paste-ready text before standup. Average response latency drops from weeks to hours.

## Honest caveats

Manual posting step (platform reply APIs are partner-gated); page-one extraction only; AI drafts need the human gate precisely because public responses are high-stakes - that gate is the product.
