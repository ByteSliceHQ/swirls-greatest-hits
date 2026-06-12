# AEO: Hall (usehall.com), covered in two Swirls files

AI search visibility monitoring: know whether ChatGPT-class assistants recommend you, who they recommend instead, which sources they cite, and which AI crawlers are reading your site.

## Pillar 1: answer visibility (`visibility.swirls`)

- **Configure once.** The `configure_brand` form takes brand, domain, competitors; AI discovers 10 neutral buyer prompts ("best X for Y") worth ranking in. Add your own via `track_prompt`.
- **Daily sweep at 06:00 UTC.** A `map` node runs each prompt (up to 12) through two engines via OpenRouter (Gemini and GPT families), then a third AI call scores each answer: brand `recommended / mentioned / absent`, sentiment, competitors named, domains cited.
- **Scoring.** Visibility score = mean position points across prompt x engine samples (recommended 100, mentioned 50, absent 0). A drop of 15+ points vs the previous run emails you immediately with the prompts you vanished from.
- **Tuesday report.** Trend line, competitor share of voice, cited-domain leaderboard, and AI-written content recommendations targeted at the prompts you are absent from.

## Pillar 2: agent analytics (`agent_traffic.swirls`)

POST request log lines (user agent + path) to a token-verified webhook from your edge middleware. A classifier keeps only known AI crawlers - GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot, Google-Extended, Meta-ExternalAgent, Bytespider, CCBot, and friends - tagged by operator and purpose (training / search / live answer). Wednesday rollup: who reads you, what they read, training-vs-answer split.

Example shipper (Cloudflare worker, Vercel middleware, nginx mirror - anything):

```sh
curl -X POST <webhook-url> \
  -H "Content-Type: application/json" -H "X-Traffic-Token: <token>" \
  -d '{"user_agent": "Mozilla/5.0 ... GPTBot/1.0", "path": "/pricing"}'
```

## Setup

```sh
bunx swirls env set TRAFFIC_TOKEN   # invent a long random string
```

OpenRouter key inferred for all AI nodes; email via Resend. Replace `you@example.com` / `aeo@example.com`. Fill in the brand form, optionally add prompts, wait for the 06:00 sweep.

## Caveats

- Engines are sampled via OpenRouter model families, not the consumer ChatGPT/Perplexity/Gemini surfaces with their retrieval layers - treat scores as a consistent relative index, not absolute parity with Hall's panel. Add engines by cloning one `ai` node per model.
- Two engines x 12 prompts x daily = ~75 LLM calls/day. Tune `maxItems`, engine count, or cron to taste.
- Agent analytics sees only what you ship to the webhook.
