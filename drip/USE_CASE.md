# Use case: onboarding sequences without the marketing-automation platform

**Category:** Replace lifecycle email SaaS (Customer.io, the sequence engines in Lemlist/Instantly - for opted-in lists).
**Audience:** Product teams who want a welcome -> tips -> check-in sequence that respects replies and opt-outs, without adopting a marketing-automation platform priced on contacts.
**Artifact:** One `.swirls` file: enrollment webhook, 3 steps spaced by `wait` nodes, reply/opt-out kill switches, outcome log.

## The pitch

A drip sequence is a long-running state machine: send, sleep two days, check engagement, branch. Most automation tools fake the sleep with scheduled scans; Swirls `wait` nodes just suspend the workflow mid-graph for days, so each contact's sequence is one execution you can watch in the Portal. The kill switches are filtered stream reads - `email eq <contact>` against replies and opt-outs - evaluated at each gate.

| Their feature | Here |
|---|---|
| Enrollment API | token-verified webhook from your signup flow |
| Delays | `wait` nodes, days-level, mid-workflow |
| Exit on reply | reply webhook -> stream -> per-step gate |
| Unsubscribe compliance | public form -> stream -> same gate, plus footer link |
| Sequence analytics | `drip_log`: completed vs stopped-at-step |

## Demo arc

POST an enrollment -> welcome arrives instantly. Two days later, tips arrive. Reply to the tips email (your inbox automation hits the reply webhook) -> day 4's check-in never sends, and `drip_log` shows `stopped_step2`. The contact experienced a human-feeling sequence; you ran zero marketing platforms.

## Honest caveats

No visual sequence builder or A/B splits; contact-level analytics are outcome-grade, not open/click-grade; deliberately hostile to cold-outreach use - enrollment is gated on your authenticated webhook.
