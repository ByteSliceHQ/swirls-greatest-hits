# Use case: rebuild Typefully's engine in ~1,200 lines of Swirls

**Category:** Replace a per-seat SaaS workflow with an owned automation pipeline.
**Audience:** Indie hackers, devrel teams, founders doing build-in-public, agencies managing client accounts.
**Artifact:** Five `.swirls` files (1,243 lines total), zero servers, zero database, zero custom UI.

## The pitch

Typefully is a beloved product, but strip away the editor chrome and it is five automations:

1. Draft a post, let AI polish it, get it approved.
2. Publish approved posts from a queue on a schedule, cross-posted per platform.
3. Pull engagement metrics daily and report them.
4. Auto-reply to posts that perform well (the "auto-plug").
5. Generate and capture ideas so the queue never runs dry.

Every one of those is a first-class Swirls primitive. That is the use case: **products in this category decompose into trigger -> workflow -> stream pipelines, and Swirls ships the whole runtime** — the cron, the queue, the approval inbox, the secret vault, the LLM calls, and the forms UI — so the entire build is declarative DSL.

## Primitive-by-primitive mapping

| Typefully capability | Swirls primitive | Where |
|---|---|---|
| Post editor | `form` block (Portal renders the UI from a JSON Schema) | `drafts.swirls` |
| AI rewrites + thread splitting | `ai` node, `kind: object` with a typed schema (thread array + LinkedIn variant in one call) | `drafts.swirls` |
| Approvals / team review | `review` block on a node — execution pauses, a review card appears in the Portal, downstream only runs on approval | `drafts.swirls` |
| The queue | versioned `stream` block; the publisher reads it with a `type: stream` node. No Postgres to provision, no migrations | `drafts.swirls` -> `publisher.swirls` |
| Scheduling / time slots | `schedule` block (`*/15 * * * *`) + a `switch` node deciding if anything is due | `publisher.swirls` |
| Cross-posting (X, LinkedIn) | plain `http` nodes with `secrets` from the vault and per-call `failurePolicy` retries | `publisher.swirls` |
| "Don't post twice" state | the publish log stream doubles as the dedupe set — append-only state instead of UPDATE statements | `publisher.swirls` |
| Analytics + daily report | `schedule` -> batched `http` metrics pull -> `code` node math -> `ai` digest -> `email` node | `analytics.swirls` |
| Auto-plug | hourly `schedule` reads the metrics stream, threshold check in a `switch`, AI writes the reply, `http` posts it, a log stream guarantees once-per-post | `auto_plug.swirls` |
| Idea capture from anywhere | token-verified `webhook` (one curl from a phone shortcut) feeding a stream that seeds the weekly AI brainstorm | `ideas.swirls` |

## What the builder did NOT have to build

This is the part that sells the platform:

- **No database.** Six streams hold all state (queue, publish log, metrics snapshots, plug log, idea bank). Schema-versioned, append-only, provisioned on deploy.
- **No cron infra.** Four `schedule` blocks.
- **No approval UI.** The `review` block gives a pause-and-approve inbox for free — this is usually the feature that forces people to build a web app.
- **No forms frontend.** Two `form` blocks render in the Portal and validate against JSON Schema.
- **No secret management.** `bunx swirls env set X_BEARER_TOKEN` and a `secrets:` map on the node that uses it.
- **No LLM plumbing.** `ai` nodes with structured output schemas; the vendor key is inferred.
- **No glue services.** Workflow-to-workflow hand-off is a stream write on one side and a version-pinned stream read on the other.

## The story arc (for a blog post / demo video)

1. **Minute 1:** submit a rough draft in the Portal form.
2. **Minute 2:** AI returns a polished thread + LinkedIn variant; a review card appears. Click "Queue it."
3. **Minute 15:** the queue tick posts it to X and LinkedIn. Show the publish log stream.
4. **Next morning:** the metrics digest email arrives, written by AI from real impression data.
5. **When a post pops off:** the auto-plug reply appears under it, automatically, exactly once.
6. **Monday:** an ideas email arrives, seeded by notes you tossed at a webhook all week.

Total code: 1,243 lines of declarative DSL. Things deployed by the user: one project.

## Generalizes to

The same five-file shape (compose -> approve -> queue -> publish -> measure -> react) is the skeleton for:

- Buffer/Hootsuite-style multi-account social schedulers
- Newsletter pipelines (draft -> review -> Resend broadcast -> open-rate digest)
- Changelog/release-notes publishing (webhook from CI -> AI draft -> review -> post everywhere)
- Job-board or marketplace listing syndication
- Any "human-approved outbound content on a schedule, with feedback loops" product

## Honest caveats (keep these in the writeup — credibility)

- Thread publishing posts the first segment only today; chaining reply IDs is a `while`-node follow-up.
- The queue is read via the Portal's stream view, not a drag-and-drop calendar. Swirls replaces the engine, not the editor polish.
- X/LinkedIn API access is the real onboarding friction (their credentialing, not Swirls).
