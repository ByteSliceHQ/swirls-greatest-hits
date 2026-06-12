# swirls-greatest-hits

Covers of famous SaaS, recorded in [Swirls](https://swirls.ai) - a tiny declarative workflow language. Not diss tracks: each directory rebuilds the *engine* of a product people love (the queue, the cron, the approval flow, the AI step), as a few hundred lines of text you can read, diff, and PR. The originals keep their editors, dashboards, and polish; the covers keep your data, your keys, and your bill.

Every cover here was written by an AI agent against the Swirls language skill and validated with `swirls doctor` before a human ran any of it.

## The setlist

| Track | Original artist | What the cover plays |
|---|---|---|
| `socials/` | Typefully / Buffer | Draft -> AI polish -> human approval -> scheduled cross-post -> analytics -> auto-plug |
| `zaps/` | Zapier / Make | One inbound webhook, topic-stream routing, per-event automations, task-history digest |
| `flows/` | n8n | Paginated ETL into Postgres, scrape-and-diff price watch, tool-using agent |
| `mailer/` | Mailchimp / ConvertKit | Public signup, AI campaigns with approval, exactly-once broadcast |
| `uptime/` | UptimeRobot / Pingdom | Transition-only alerting, daily SLA report |
| `radar/` | Mention / Brand24 | Keyword sweeps, AI sentiment, weekly share-of-voice brief |
| `pulse/` | Delighted / AskNicely | Public NPS survey, weekly score + AI themes |
| `aeo/` | Hall / Profound | AI answer visibility scoring, drop alerts, crawler analytics |
| `oncall/` | PagerDuty | Rotation, escalation chain, public ack - composed on `uptime/` |
| `brew/` | Mailbrew | Morning digest from your own watchlist |
| `helpdesk/` | Intercom | KB-grounded agent, honest escalation, approved replies, CSAT into `pulse/` |
| `drip/` | Customer.io | Opted-in lifecycle sequences with real multi-day waits |
| `reviews/` | Birdeye / Podium | Review extraction, AI response drafts, batch approval |
| `synthetics/` | DataDog synthetics | Assertion checks, chained API journeys, transition alerts |

Full catalog with wedges, demo arcs, and the research-backed "up next" list: [`GTM_TARGETS.md`](GTM_TARGETS.md).

## Liner notes

- Each directory ships the working `.swirls` files, a `README.md` (setup), and a `USE_CASE.md` (the story: pitch, primitive mapping, minute-by-minute demo arc, honest caveats crediting the original).
- Covers compose: on-call pages from uptime's incident stream, helpdesk CSAT feeds the NPS pipeline, the ops agent reads the price watcher's snapshots. That cross-pollination is the part no original can play.
- Validate everything: `bunx swirls doctor`.
