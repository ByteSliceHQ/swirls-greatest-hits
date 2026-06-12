# Use case: AI search visibility without the enterprise AEO platform

**Category:** Replace AI visibility / answer-engine-optimization SaaS (Hall, Profound, Peec, Scrunch).
**Audience:** Marketers and founders who just realized buyers ask ChatGPT instead of Google, and that an entire funnel now exists they cannot see - plus agencies who want to sell "AI visibility" as a service without paying platform rent per client.
**Artifact:** Two `.swirls` files: a daily multi-engine visibility sweep with scoring, drop alerts, and weekly recommendations; plus AI crawler analytics from your own logs.

## The pitch

AEO platforms do something structurally simple at a premium price: ask AI engines the questions your buyers ask, check whether you are in the answer, and tell you what to do about it. The asking is an `ai` node per engine inside a `map` over prompts. The checking is a structured-output AI call. The "what to do about it" is a weekly AI report grounded in your own sweep history. The entire category is, mechanically, a prompt loop with bookkeeping - which is exactly what a workflow language is for.

This is also the most *meta* cover in the catalog: it uses AI workflows to measure your visibility inside AI, and it was written by an AI against a language spec. The demo tells that story by itself.

| Hall feature | Here |
|---|---|
| Prompt discovery | AI generates 10 neutral buyer prompts at brand setup; add your own via form |
| Generative answer insights | daily `map`: 2 engines per prompt via OpenRouter, third AI call scores recommended/mentioned/absent + sentiment |
| Competitor share of voice | counted from every answer, ranked weekly |
| Citation insights | cited domains tallied per sweep - see whose content the engines trust |
| Alerts | 15-point score drop emails you the prompts you vanished from |
| Recommendations | weekly AI report: which content to create, per missing prompt, informed by cited domains |
| Agent analytics | webhook-ingested log hits, classified to GPTBot/ClaudeBot/PerplexityBot etc. by operator and purpose |

## The demo arc

1. Fill in the brand form. Thirty seconds later the AI has generated your 10 buyer prompts - review them in the `brand_config` stream.
2. Tomorrow 06:00: first sweep. Score 38/100. You appear in 5 of 12 prompts; your competitor appears in 9.
3. Tuesday: the report names the seven prompts you are absent from and prescribes the comparison page and integration docs most likely to fix it, citing the domains the engines currently lean on.
4. You ship the content. Two weeks later the score series in the email reads 38 -> 41 -> 55.
5. Meanwhile Wednesday's crawler report shows GPTBot hitting `/pricing` forty times - your pages are being read into the next model.

## Generalizes to

- Agencies: clone the file per client; each gets its own brand config, prompts, and reports.
- Reputation monitoring for executives or products ("what does AI say about X").
- Category research before naming/positioning a new product.
- Feeding the visibility gaps into the `socials/` or `mailer/` pipelines: content ideas sourced from prompts you are losing.

## Honest caveats

- Engine sampling runs through OpenRouter model families, not the consumer ChatGPT/Perplexity surfaces with their live retrieval - the score is a consistent relative index, and adding engines is one node per model. Hall's panel breadth (Copilot, Meta AI, AI Overviews) is real product depth.
- Position scoring is model judgment; the raw answers are persisted per sweep so every score is auditable.
- Agent analytics requires you to ship log lines; Hall's hosted pixel/integration is less setup.
