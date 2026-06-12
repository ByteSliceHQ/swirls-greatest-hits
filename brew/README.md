# Brew: Mailbrew / Feedly AI, covered in one Swirls file

Add the sites you care about via a form; every morning at 07:00 UTC a `map` node scrapes each one, AI summarizes what's new in 2-3 bullets, and one calm digest email replaces twenty open tabs.

## How it works

`add_brew_source` form -> `brew_sources` stream -> daily `build_brew`: dedupe (cap 8), scrape each source (Firecrawl, markdown, main content only), per-source AI summary capped at ~70 words, sections joined into a single plain-text email.

## Setup

Replace `you@example.com` / `brew@example.com`. Firecrawl and OpenRouter keys are vendor-inferred; email is Resend. Add 3-8 sources in the Portal form.

## Caveats

- Summaries are page-snapshot based, not RSS-diff based - a slow-moving page may repeat items on consecutive days (add a seen-items stream like `reviews/` uses if that bothers you).
- 8-source cap keeps the brew readable and the scrape bill small; raise `maxItems` to taste.
