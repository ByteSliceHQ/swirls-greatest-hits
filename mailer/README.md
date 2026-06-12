# Mailer: Mailchimp / ConvertKit, covered in one Swirls file

Public signup form grows the list, campaigns are AI-drafted from a brief and human-approved (with edit overrides) before they can send, and a 15-minute tick broadcasts each approved campaign to every active subscriber exactly once.

## How it works

- `signup_form` and `unsubscribe_form` are **public** forms (`visibility: public`) - link them from anywhere, no auth needed.
- `compose_campaign` form -> AI writes subject + body -> `review` block pauses for approval; the reviewer can override subject/body inline. Only approved campaigns reach the `campaign_queue` stream.
- `send_campaigns` every 15 min: picks the oldest unsent campaign, builds the recipient list (subscribers, deduped, minus unsubscribes), and a `map` node delivers up to 500 personalized emails (`Hi {name},`) with an unsubscribe footer.
- `sent_log` doubles as the exactly-once guard.

## Setup

Email is Resend (vendor-managed key; verify your sending domain there). AI is OpenRouter (inferred). Replace `news@example.com`, the unsubscribe URL footer, and point real traffic at the public form URLs shown in the Portal.

## Caveats

- No open/click tracking (that needs pixel + redirect infrastructure; Resend webhooks could feed a stream later).
- One campaign per tick is deliberate send pacing.
- List hygiene is dedupe + unsubscribe suppression; no double opt-in flow yet (add a confirmation email + token webhook if you need it).
