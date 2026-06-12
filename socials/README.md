# Socials: a Typefully clone in Swirls

Five `.swirls` pipelines that replicate the core of [Typefully](https://typefully.com): write once, polish with AI, approve, schedule, cross-post, measure, auto-plug, and never run out of ideas.

## Feature map

| Typefully feature | File | How it works here |
|---|---|---|
| Composer + AI rewrites / thread splitting | `drafts.swirls` | `draft_composer` form -> AI polishes into an X thread + LinkedIn variant -> human review approves it into the `draft_queue` stream |
| Approvals / collaboration | `drafts.swirls` | Review block on the `assemble` node; only approved drafts are persisted to the queue |
| Queue + scheduling | `publisher.swirls` | `publish_tick` schedule (every 15 min) picks the oldest due draft (`scheduled_at` passed, or no time set) |
| Cross-posting (X, LinkedIn) | `publisher.swirls` | Per-platform switch nodes route to `http` nodes calling the X and LinkedIn APIs |
| Analytics + reports | `analytics.swirls` | Daily batched pull of X public metrics, engagement computed, snapshot persisted to `post_metrics`, AI-written digest emailed |
| Auto-plug | `auto_plug.swirls` | Hourly check of the latest metrics snapshot; the best post over 5000 impressions gets one AI-written reply plugging your newsletter |
| AI ideas / inspiration | `ideas.swirls` | On-demand form or Monday schedule; brainstorm is seeded by raw ideas captured via the `idea_capture` webhook |

## Data flow between pipelines

Streams are the hand-off mechanism (append-only, read with `type: stream` nodes):

```
compose_draft  --writes-->  draft_queue      --read by-->  publish_due
publish_due    --writes-->  published_posts  --read by-->  publish_due (dedupe), collect_metrics
collect_metrics --writes--> post_metrics     --read by-->  auto_plug
auto_plug      --writes-->  plugged_log      --read by-->  auto_plug (plug once per post)
save_idea      --writes-->  captured_ideas   --read by-->  generate_ideas
generate_ideas --writes-->  idea_bank
```

## Setup

Set secrets (flat by var name in the vault):

```sh
bunx swirls env set X_BEARER_TOKEN          # X API v2, write scope for posting
bunx swirls env set LINKEDIN_ACCESS_TOKEN   # LinkedIn member token with w_member_social
bunx swirls env set LINKEDIN_AUTHOR_URN     # e.g. urn:li:person:xxxx
bunx swirls env set IDEA_CAPTURE_TOKEN      # shared secret for the idea_capture webhook (sent as X-Capture-Token)
```

AI nodes use OpenRouter (`OPENROUTER_API_KEY` is inferred), and email nodes use Resend (vendor-managed key).

Replace the placeholder email addresses in `analytics.swirls` and `ideas.swirls` (`reports@example.com`, `ideas@example.com`, `you@example.com`) and the newsletter URL in `auto_plug.swirls`.

Validate:

```sh
bunx swirls doctor
```

## Known simplifications

- **Threads**: `publish_x` posts only the first segment of a thread. Chaining the remaining segments requires reply ids from each prior post; model it later as a subgraph per segment (the DSL has no loops).
- **Publish log = dedupe list**: a draft is attempted once. If both platform calls fail, the attempt is still logged and not retried on later ticks (per-call retries are handled by `failurePolicy`).
- **One draft per tick**: the publisher posts at most one draft every 15 minutes, which doubles as natural queue spacing, like Typefully's slots.
- **Metrics**: X only (one batched lookup of up to 100 posts). LinkedIn's stats APIs need extra permissions.
