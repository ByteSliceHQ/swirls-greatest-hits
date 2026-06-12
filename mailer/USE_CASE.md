# Use case: email marketing without the per-subscriber tax

**Category:** Replace email marketing SaaS (Mailchimp, ConvertKit, MailerLite).
**Audience:** Newsletters and product lists between 500 and 50k subscribers - the band where per-subscriber pricing gets painful but needs stay simple: collect, compose, approve, broadcast.
**Artifact:** One `.swirls` file: public signup, AI drafting, human approval with edit overrides, compliant broadcast.

## The pitch

Mailchimp's pricing axis is list size; your list lives in their database, so you pay rent on your own audience. Here the list is a stream you own, sending costs whatever Resend charges per email, and the workflow is a text file.

| Their feature | Here |
|---|---|
| Hosted signup page | `visibility: public` form - the Portal serves it, schema-validated |
| Audience database | `subscribers` stream (append-only; dedupe at send time) |
| Unsubscribe compliance | public one-field form -> suppression stream checked on every send |
| Campaign editor + AI assistant | `ai` node drafts from a brief; `review` block lets a human approve, or override subject/body inline |
| Send queue | approved campaigns stream + 15-minute tick; `sent_log` guarantees exactly-once |
| Merge tags | `{name}` substitution in a `map` over 500 recipients |

The approval step deserves emphasis: nothing reaches the list without a human clicking "Queue it" on the AI's draft. That is the control most teams actually want from an AI-written newsletter and the thing template-based tools bolt on awkwardly.

## The demo arc

1. Submit the public signup form from your phone - no login.
2. In the Portal: "Compose Campaign" with a two-line brief.
3. A review card appears with the drafted subject and body; tweak the subject in the override field; approve.
4. Within 15 minutes every subscriber has a personalized email with an unsubscribe footer.
5. Unsubscribe via the public form; the next campaign skips you automatically.

## Generalizes to

Product changelogs, onboarding drip (add a `wait`-node sequence), internal company newsletters, paid-community announcements.

## Honest caveats

No open/click analytics yet (Resend webhooks -> a stream is the natural extension); no visual template editor - plain text is a feature for deliverability, but designers will disagree; deliverability reputation is on your sending domain, as with any provider.
