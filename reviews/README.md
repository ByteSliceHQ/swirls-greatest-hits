# Reviews: review-ops (Trustpilot/G2 response management) in one Swirls file

Watch your public review pages; every morning AI extracts the reviews, finds the new ones, drafts a response to every negative, a human approves the batch, and the team receives ready-to-post responses.

## How it works

- `add_review_page` form -> `review_pages` stream (Trustpilot, G2, Google Maps - anything scrapeable).
- Daily at 08:00: `map` scrapes each page and AI-extracts `{author, rating, text}` per review; `sift` dedupes against `review_log` seen-keys (author + rating + text prefix) so each review is handled once.
- Negatives (rating <= 3, max 5/day) get a second `map`: per-review AI response drafts - acknowledge, one concrete remedy, invite to support.
- The batch pauses at a `review` block; on approval the team gets one email with each review and its ready-to-post response.

## Setup

Firecrawl/OpenRouter keys vendor-inferred; replace `team@example.com`, `reviews@example.com`, and the `support@example.com` address baked into the response prompt. Add 1-5 review page URLs.

## Caveats

- Responses are emailed for manual posting - most review platforms gate their reply APIs behind paid partner programs; an `http` node slots in where you have API access.
- Extraction sees what the public page renders (pagination beyond page one is not followed).
- Seen-key dedupe is text-prefix based; an edited review may reappear as new (arguably correct).
