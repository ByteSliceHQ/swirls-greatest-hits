# Use case: replace your self-hosted n8n with text files

**Category:** Developer workflow automation - the self-hosted tier.
**Audience:** Teams running n8n (or considering it) because Zapier was too expensive or too closed: data/ops engineers, platform teams, AI tinkerers.
**Artifact:** Three `.swirls` files covering n8n's three flagship demos: API-to-Postgres ETL, web monitoring, and an AI agent with tools.

## The pitch

n8n's whole appeal over Zapier is "developer-grade: self-host it, loop properly, write real code, build AI agents." Swirls concedes none of that and removes the part n8n makes you do: running the server.

The deeper difference is the artifact. An n8n workflow is a JSON blob you edit through a GUI and back up out of a database. A Swirls workflow is a text file: you PR it, diff it, review it, and - increasingly relevant - have an LLM write it. This entire directory was authored by an AI agent against the language spec and validated with `swirls doctor` before any human ran it. Try that with a drag-and-drop canvas.

## Primitive-by-primitive mapping

| n8n concept | Swirls primitive | Where |
|---|---|---|
| Schedule trigger | `schedule` block + trigger binding | all three files |
| HTTP Request node + pagination loop | `while` node: paginate until `has_more` is false, state carried between iterations, hard `maxIterations` cap | `etl_sync.swirls` |
| Loop Over Items / SplitInBatches | `map` node with `maxItems` and `concurrency` | `etl_sync.swirls`, `price_watch.swirls` |
| Postgres node | top-level `postgres` block (connection from the secret vault, per-table row schemas) + parameterized `{{...}}` SQL with ON CONFLICT upsert - injection-proof by construction | `etl_sync.swirls` |
| HTML Extract / Firecrawl community node | `scrape` node + `ai` structured extraction with a typed schema | `price_watch.swirls` |
| IF node | `switch` node with labeled edges | `price_watch.swirls` |
| Code node | `code` nodes - sandboxed TypeScript with typed upstream access | everywhere |
| AI Agent node + tool sub-workflows | `agent` block; tools are ordinary workflows, including one that reads internal stream data | `ops_agent.swirls` |
| Execution history | streams: `sync_runs`, `price_snapshots`, `ops_answers` - queryable data, not a UI page | all three |
| Workflow-to-workflow data | stream write on one side, version-pinned stream read on the other | price_watch -> ops_agent |

## What you stop operating

Self-hosted n8n means: a server (plus Postgres for queue mode), version upgrades, worker scaling, credential encryption keys, and backup of the workflow database. The Swirls equivalent of all of that is `git push`. Workflow state (run history, snapshots, agent answers) lives in provisioned, schema-versioned streams.

## The demo arc

1. Add two competitor pricing pages via the form.
2. Six hours later: nothing. (First scan is the baseline - show the snapshot stream instead.)
3. Next scan after a competitor edits their pricing: an email lands - "Acme / Pro: 49 -> 59 USD."
4. Open the ops agent form: "Are we still cheaper than Acme, and did they announce anything this week?" The agent reads the snapshot stream, runs three web searches, and emails back a sourced answer naming the tools it used.
5. Meanwhile the hourly ETL has been quietly paginating the CRM and upserting contacts into your warehouse; `sync_runs` shows every run's row count.
6. `git log flows/` - that's the audit trail for all of it.

## Generalizes to

- Any SaaS-to-warehouse sync (Stripe, HubSpot, Airtable -> Postgres)
- Changelog/job-board/inventory monitoring (anything scrapeable + diffable)
- Internal AI assistants whose tools are your own pipelines and data
- Replacing the "n8n + cron + a VPS" stack agencies run for clients

## Honest caveats

- n8n's node catalog and visual debugging are real conveniences; this targets people who prefer text and PRs to a canvas.
- The ETL's API shape is fictional; you adapt two `@ts` blocks to your source.
- AI price extraction can misparse exotic pricing pages; the raw snapshot history makes errors auditable.
