# Flows: the n8n teardown in Swirls

Three pipelines covering n8n's flagship demos - ETL with pagination loops, web monitoring with scraping, and a tool-using AI agent - as plain text files instead of a self-hosted server and JSON workflow blobs.

## Files

| File | n8n flagship it replaces | Primitives showcased |
|---|---|---|
| `etl_sync.swirls` | Scheduled API-to-Postgres sync | `while` node paginates the CRM API until dry; `map` node upserts every row into an external `postgres` block (`ON CONFLICT` upsert); run history stream |
| `price_watch.swirls` | Competitor price monitoring template | Form-managed watchlist stream; `map` over targets; `scrape` node (Firecrawl) + AI structured extraction; diff vs last snapshot; email alert only on change |
| `ops_agent.swirls` | AI Agent with tools | `agent` block with two tool workflows: `web_research` (a `parallel` multi-query search) and `competitor_prices` (reads the price_watch stream). Ask via form, or Monday auto-brief |

The three connect: `price_watch` collects snapshots -> the agent consults them as a tool. Cross-pipeline data sharing is a stream read, not an integration.

## Setup

```sh
bunx swirls env set CRM_API_TOKEN            # source API for the ETL
bunx swirls env set WAREHOUSE_DATABASE_URL   # your Postgres (postgresql://...)
bunx swirls env set OPENROUTER_API_KEY       # agent + ai nodes
```

Scrape nodes use Firecrawl (`FIRECRAWL_API_KEY` inferred), email uses Resend. Replace `you@example.com` / `alerts@example.com` / `agent@example.com` placeholders, point the ETL `url` at your real CRM API, and create the warehouse table:

```sql
CREATE TABLE contacts (
  external_id TEXT PRIMARY KEY,
  email TEXT NOT NULL,
  name TEXT,
  company TEXT,
  updated_at TIMESTAMPTZ
);
```

Validate with `bunx swirls doctor`.

## Why this beats hosting n8n

- **Workflows are diffable text.** PR-review your automations; `git log` is your change history. n8n gives you JSON blobs in a SQLite db.
- **No server to operate.** n8n self-hosted means you own upgrades, scaling, queue mode, and worker crashes.
- **Loops are bounded by construction.** `maxIterations` / `maxItems` are required fields, not a runaway execution you discover on your invoice.
- **The agent's tools are just workflows.** Anything you can write as a workflow is LLM-callable, including reads of your own streams.

## Known simplifications

- The ETL targets a fictional CRM API shape (`data` + `has_more`); adjust `fetch_page`/`collect` for your source.
- Price extraction trusts the AI's parse of the scraped page; odd layouts may misread (the snapshot stream keeps raw history so you can audit).
- First price scan is a baseline: no alerts until the second run.
