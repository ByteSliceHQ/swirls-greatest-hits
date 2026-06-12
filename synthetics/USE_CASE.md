# Use case: API correctness checks without per-10k-run synthetics pricing

**Category:** Replace the synthetics tier of observability SaaS (DataDog synthetic tests, Checkly).
**Audience:** Teams who want "tell me when the API stops returning what it should" without metering every probe run against an invoice.
**Artifact:** One `.swirls` file: form-defined assertion checks, 10-minute sweeps, transition-only alerts, a chained auth journey.

## The pitch

Synthetics vendors meter by test run - 20 checks at 10-minute intervals is ~86k runs/month, priced accordingly. Here that is `maxItems: 20` and a cron string. The qualitative difference from plain uptime monitoring is the assertion: a 200 from a broken deploy that returns `[]` is *up but wrong*, and `expect_contains` catches it. The journey workflow covers the other failure class: auth works, the authenticated call doesn't.

| Their feature | Here |
|---|---|
| Browser/API test definitions | form -> stream; assertions as data |
| Scheduled runs | cron + `map`, concurrency 5 |
| Multi-step API tests | chained `http` nodes passing tokens via `context.nodes` |
| Alert conditions | pass/fail transition diff vs last state record |
| Run history | `synth_state` stream, every verdict with its reason |

## Demo arc

Define a check on your pricing endpoint expecting the string `pro`. Deploy a bug that empties the plans array: within 10 minutes - "FAILING: pricing API - missing expected content: pro" - while your uptime monitor still shows green. Fix it; one "recovered" email, not forty.

## Honest caveats

GET-only form checks; content assertions, not schema validation (add a `code` node parsing JSON for stricter asserts); no latency SLOs or geographic distribution.
