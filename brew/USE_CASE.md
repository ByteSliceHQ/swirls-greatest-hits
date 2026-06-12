# Use case: the personal morning digest that keeps dying as a startup

**Category:** Replace personal digest tools (Mailbrew - acquired and frozen; Feedly AI tiers; "newsletterize my feeds" apps).
**Audience:** Anyone who has watched a beloved digest tool shut down or get acquired, and wants one that cannot die because they own it.
**Artifact:** One small `.swirls` file: source watchlist, daily scrape + AI summarize, single email.

## The pitch

The personal-digest category has a graveyard problem: the products are loved, cheap, and unprofitable, so they fold. The entire product is a fan-out scrape with AI compression and an email - roughly 250 lines of declarative DSL. The GTM story is sovereignty: this digest survives because there is no company between you and it.

| Their feature | Here |
|---|---|
| Source list UI | Portal form -> stream |
| Daily schedule | cron `0 7 * * *` |
| Per-source summaries | `map` -> `scrape` -> `ai` (70-word cap) |
| The digest | one plain-text email, sections per source |

## Demo arc

Add Hacker News, a competitor changelog, and an industry blog. Tomorrow 07:00: one email, three tight sections, zero tabs. Add a fourth source any time; nothing else changes.

## Honest caveats

No read-later integration or per-item links list (the summary names items; click through the source URL); page-snapshot summarization can repeat slow-moving content; very JS-heavy sources depend on Firecrawl's rendering.
