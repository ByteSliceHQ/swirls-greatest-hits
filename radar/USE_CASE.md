# Use case: brand monitoring without the enterprise quote

**Category:** Replace social listening / brand monitoring SaaS (Mention, Brand24) and upgrade Google Alerts.
**Audience:** Founders and marketers who want to know when their brand, competitor, or category gets discussed - without a per-keyword, per-mention pricing call.
**Artifact:** One `.swirls` file: keyword watchlist, 6-hourly AI-classified sweeps, instant alerts, Friday share-of-voice brief.

## The pitch

Brand monitoring tools price on keywords tracked and mentions ingested. Both are loop bounds here (`maxItems: 8`, four queries per keyword). The differentiating step is not the search - it is the AI classifier between the search and your inbox: every raw result is reduced to *distinct mentions with sentiment and a notability flag*, so the alert email contains judgment, not links. Google Alerts sends you noise; this sends you "negative review of <brand> gaining traction on reddit."

| Their feature | Here |
|---|---|
| Keyword tracking | form -> `keywords` stream |
| Mention discovery | `parallel` multi-query search per keyword, 4 angles |
| Sentiment analysis | `ai` structured extraction (positive/neutral/negative + notable flag) |
| Real-time alerts | email on notable or negative, every 6 hours |
| Reports | Friday AI-written brief over the week's `mention_log` |
| Mention archive | the stream itself - queryable, exportable |

## The demo arc

1. Track your brand and your loudest competitor.
2. Six hours later the first sweep banks a baseline to `mention_log`.
3. Someone posts "<your brand> vs <competitor>" on reddit: the next sweep emails you a [NEGATIVE] or [POSITIVE] line with a one-sentence summary.
4. Friday 09:00: the brief tells you mention volume, sentiment split, the one mention that matters, and a suggested action.
5. Bonus: the ops agent in `flows/` could take `mention_log` as a tool the same way it takes price snapshots.

## Generalizes to

Competitor launch detection, executive/founder reputation tracking, category trend monitoring ("AI agents framework" as a keyword), sales trigger events (prospect company in the news).

## Honest caveats

Search-engine coverage only - no platform firehoses; sentiment is model judgment, auditable via the logged sweeps; consecutive sweeps may re-flag the same viral thread (no cross-run dedupe yet).
