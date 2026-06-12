# Radar: Mention / Brand24 / Google Alerts, covered in one Swirls file

Track keywords via a form, sweep the web every 6 hours with multi-query search, AI-classify sentiment per mention, alert instantly on notable or negative ones, and get a weekly share-of-voice brief every Friday.

## How it works

- `add_keyword` form -> `keywords` stream.
- `scan_mentions` every 6h: `map` over up to 8 keywords, each running a `parallel` search node (4 query angles: bare term, review, reddit, alternative) and an AI classifier that extracts distinct mentions with sentiment and a notability flag.
- Notable or negative mentions trigger an immediate alert email; every sweep is banked to `mention_log`.
- `radar_brief` on Fridays: AI narrates the week - volume, sentiment balance, top mention, one recommended action.

## Setup

AI and search vendor keys are inferred (OpenRouter; parallel search vendor). Replace `you@example.com` / `radar@example.com`. Add 2-3 keywords in the Portal: your brand, your top competitor, your category term.

## Caveats

- Mentions are identified per-sweep without cross-run dedupe, so a viral thread may be flagged in consecutive sweeps (arguably correct behavior).
- Coverage is what web search surfaces - no firehose access to X or private communities.
- `source_hint` is the AI's best naming of where the mention appeared, not a guaranteed canonical URL.
