# Drip: lifecycle email sequences in one Swirls file (opted-in only)

A 3-step onboarding sequence with real time gaps: welcome on enroll, tips on day 2, check-in on day 4 - stopping instantly if the contact replies or opts out between steps. The Customer.io / Lemlist slot, built for opted-in lists.

## How it works

- Your signup flow POSTs to the token-verified `drip_enroll` webhook; the sequence workflow runs for days per contact, paused by `wait` nodes (`amount: 2, unit: "days"`).
- Before each subsequent step, filtered stream reads check `drip_replies` (fed by your inbox automation hitting `drip_reply`) and `drip_optouts` (public one-field form linked in every footer). Either one stops the sequence.
- `drip_log` records the outcome per contact: completed, or stopped after step 1/2.

## Setup

```sh
bunx swirls env set DRIP_TOKEN
```

Replace the sender identity (`sam@example.com`), the copy in the three step nodes, and the opt-out URL with your deployed form URL. Wire reply detection (e.g. an inbound-email automation) at the `drip_reply` webhook.

## Ethics gate

This is deliberately built for **opted-in** contacts: enrollment requires your authenticated webhook, every email carries an opt-out link, and replies stop the sequence. Pointing it at scraped cold lists is spam; don't.

## Caveats

- Sequence copy is static template text (personalized greeting only) - by design; sequences should be deterministic.
- Three steps hardcoded; add steps by repeating the wait/check/gate/step pattern.
- Reply detection is only as good as what you wire into the reply webhook.
