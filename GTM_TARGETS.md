# Swirls Greatest Hits: the setlist

Covers of beloved SaaS products, recorded in a tiny workflow language. Each entry rebuilds the engine of a product people love as declarative `.swirls` files - homage, not diss track. "Recorded" entries have working, `swirls doctor`-clean implementations in this repo with a README (setup) and USE_CASE.md (the GTM story).

**The repeating pitch skeleton:** the original decomposes into trigger -> workflow -> stream pipelines; its pricing axis (tasks, subscribers, monitors, keywords, seats, runs, resolutions) is just a loop bound or a stream in Swirls; the features gated behind premium tiers (AI analysis, approvals, reports) are native primitives. The wedge is always the invoice, never the team that built the original - every cover's honest-caveats section credits what the original still does better.

## The setlist - 14 covers recorded

| # | Target | Dir | The wedge (their pricing pain) | Hero primitives |
|---|--------|-----|-------------------------------|-----------------|
| 1 | **Zapier / Make** | `zaps/` | Per-task billing; AI steps cost extra; HITL barely exists | webhook hub, topic streams, `map` batch, `review` approval |
| 2 | **n8n (self-hosted)** | `flows/` | You operate the server; workflows are GUI JSON blobs | `while` pagination, `postgres` upsert, `scrape`, `agent` with tools |
| 3 | **Typefully / Buffer** | `socials/` | Per-seat for what is a queue + cron + approval | `review` gate, streams as queue, scheduled cross-post |
| 4 | **Mailchimp / ConvertKit** | `mailer/` | Per-subscriber rent on your own audience | public forms, AI draft + `review` override, `map` broadcast, suppression stream |
| 5 | **UptimeRobot / Pingdom** | `uptime/` | Per-monitor, per-frequency pricing | `map` probes, `failurePolicy: fallback`, transition diffing, SLA report |
| 6 | **Mention / Brand24** | `radar/` | Per-keyword, per-mention enterprise quotes | `parallel` multi-query search, AI sentiment, weekly AI brief |
| 7 | **Delighted / AskNicely** | `pulse/` | Platform fee for a form + a formula | public form, code-node NPS math, AI theme clustering |
| 8 | **Hall / Profound (AEO)** | `aeo/` | Enterprise pricing for a prompt loop with bookkeeping | multi-engine `ai` panel in a `map`, structured scoring, drop alerts, crawler-classifier webhook |
| 9 | **PagerDuty (lite)** | `oncall/` | Per-responder incident-platform pricing | weekly rotation in code, escalation via `page_log` stream state machine, public ack form, composes on `uptime/` incidents |
| 10 | **Mailbrew / Feedly AI** | `brew/` | Beloved digest tools keep dying under their own pricing | `map` scrape + AI compression -> one morning email |
| 11 | **Intercom (support tier)** | `helpdesk/` | Per-seat PLUS ~$1 per AI resolution | `agent` with KB + history tools, `ESCALATE:` honesty contract, `review`-gated replies, CSAT into `pulse/` |
| 12 | **Customer.io / Lemlist (opted-in)** | `drip/` | Contact-count platform pricing for a send-sleep-branch state machine | `wait` nodes (days), filtered stream reads as kill switches, outcome log; spam-hostile by construction |
| 13 | **Birdeye / Podium (review ops)** | `reviews/` | Hundreds/month to notice, draft, and nag | scrape + AI extraction, seen-key dedupe, per-negative AI drafts, batch `review` approval |
| 14 | **DataDog synthetics (lite)** | `synthetics/` | Metered per test run (~86k runs/mo for 20 checks @ 10min) | form-defined assertions, `map` probes, transition alerts, chained-token API journey |

## Up next - researched 2026-06-12, strong fits, not yet recorded

| Target | Wedge (sourced) | Sketch | Effort |
|--------|-----------------|--------|--------|
| **Clay-lite (enrichment waterfall)** | Credit burn is the #1 documented complaint: top-ups ~50% over plan rates, 13 credits (~$1) for one phone lookup, charges on failed lookups eating 20-30% of allocations; plans now $185-$495/mo ([Clay pricing teardowns](https://www.cleanlist.ai/blog/2026-03-12-clay-pricing-changes-2026), [warmly.ai](https://www.warmly.ai/p/blog/clay-pricing)) | webhook/form intake -> `map` waterfall per contact: `http` provider A, fallback provider B (`failurePolicy`), `parallel` search fill-in, `ai` normalize -> `postgres` upsert + enriched stream. You pay providers directly, zero markup, no charge on misses | M |
| **UserGems / Champify-lite (job-change signals)** | $33k-$120k/yr plus $3k-$10k implementation fees; headcount-based pricing past $80k for larger orgs ([Salesmotion pricing guide](https://salesmotion.io/blog/usergems-pricing), [Vendr](https://www.vendr.com/marketplace/usergems)) | champions stream (form/CSV webhook) -> weekly `parallel` findall/search per contact for role changes -> AI verdict (moved? where?) -> alert + CRM `http` push. The `parallel` `findall` operation is purpose-built for this | M |
| **Cronitor / Healthchecks.io (dead-man switch)** | Per-monitor pricing for cron heartbeats; the failure mode it catches (job silently stopped) is invisible to uptime checks | jobs ping a webhook on completion -> `heartbeats` stream; 5-min sweep compares `last ping per job` vs each job's expected interval -> transition alerts. Inverse of `uptime/`: silence IS the incident | S |
| **Databox / scheduled BI reports** | Per-dashboard, per-datasource pricing to email a chart; Metabase subscriptions require running Metabase | `postgres` block -> scheduled `select:` queries -> code-node KPI math vs last period -> AI narrative ("revenue up 12%, driven by...") -> email/Slack. The `postgres` node has no consumer in the catalog's report layer yet | S |
| **Chili Piper / Default (lead routing)** | Per-seat pricing ($30-45/user/mo class) for routing rules + round-robin | lead webhook -> enrich (`http`/`parallel`) -> AI fit-score -> territory/segment `switch` -> round-robin via assignment-log stream (rotation = count % reps) -> rep notification + CRM write. Skips only the calendar-booking UI (the poor-fit part) | M |

Replaced backlog v1 (all six recorded): PagerDuty-lite, Mailbrew, Intercom-lite, opted-in outreach, Trustpilot review ops, DataDog synthetics-lite.

## Songs we won't cover (yet)

- **Calendly / Chili Piper's booking page**: the product IS the interactive scheduling UI; Swirls replaces engines, not frontends.
- **Notion / Airtable**: collaborative editing surfaces, not pipelines.
- **Retool**: internal UI builder; same reason.
- **Full Mailchimp enterprise**: deliverability consulting and template designers are services, not workflows.
- **Status pages / dashboards as products**: need hosted public UI; pair Swirls with any static-site generator instead.

## GTM notes

- **Lead with the demo arc, not the feature table.** Every USE_CASE.md has a minute-by-minute arc; they convert better than capability lists.
- **The `review` block is the recurring differentiator.** Human-in-the-loop is the signature moment in 8 of 14 covers. "AI does the work, you approve it" is the message.
- **Composition is the moat.** oncall pages from uptime's incidents; helpdesk CSAT feeds pulse; the ops agent reads price snapshots. Incumbents cannot compose across product boundaries; here it is a stream read.
- **The market tailwind is documented:** 2026 commentary converges on per-seat/per-task pricing breaking under AI agents (the "seat apocalypse" - [Taskade](https://www.taskade.com/blog/great-saas-unbundling), [TechCrunch on the SaaSpocalypse](https://techcrunch.com/2026/03/01/saas-in-saas-out-heres-whats-driving-the-saaspocalypse/)). The catalog is that thesis made executable.
- **"Validated by `swirls doctor`, written by an AI agent"** is itself a story: every file in this repo was authored by an LLM against the language skill and machine-validated before a human ran it.
- **Honest caveats sections are load-bearing.** Each writeup names what the incumbent still does better; that is why the rest reads as credible.

## Repo conventions

Every cover ships three artifacts:
1. `*.swirls` - working pipelines, doctor-clean, new dialect (`workflow`, versioned streams, `email`/`scrape` types).
2. `README.md` - how to deploy and use it.
3. `USE_CASE.md` - the GTM story: pitch, primitive mapping, demo arc, generalizations, honest caveats.
