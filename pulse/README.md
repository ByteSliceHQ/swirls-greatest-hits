# Pulse: Delighted / AskNicely, covered in one Swirls file

A public one-question NPS survey, every valid response banked to a stream, and a Monday report that computes the score and AI-extracts the themes behind it.

## How it works

- `nps_survey` is a **public** form (`visibility: public`): score 0-10, optional comment and email. Link it from your app, receipts, or onboarding emails.
- `record_response` validates the score and buckets it (promoter / passive / detractor) before it can persist.
- `nps_report` every Monday: reads the week's responses, computes NPS in a code node, has AI cluster the comments into named themes (and whether each drives promoters or detractors), and emails the report. Weekly scores persist to `nps_history` for trend tracking.

## Setup

Replace `you@example.com` / `pulse@example.com`. Email via Resend, AI via OpenRouter (both vendor-managed). Share the public form URL from the Portal.

## Caveats

- One survey, one question - by design; clone the file per product or audience segment.
- No per-customer send scheduling (Delighted's drip timing); trigger distribution from your own app or the mailer pipeline.
- Theme extraction needs a handful of comments to be meaningful; thin weeks fall back to the raw numbers.
