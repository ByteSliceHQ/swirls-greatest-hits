# Synthetics: DataDog-synthetic-checks-lite in one Swirls file

Define API/content checks in a form (URL + must-contain assertion), run them every 10 minutes with transition-only alerting, plus a chained two-step API journey (authenticate, then use the session) as the multi-step pattern to copy.

## How it works

- `define_check` form -> `synth_checks` stream. Every 10 minutes a `map` probes up to 20 checks (concurrency 5); `failurePolicy: fallback` converts hard failures into clean verdicts; the assert node checks the response contains your expected string.
- Like `uptime/`, alerts fire only on pass/fail **transitions** against the last `synth_state` record - no alert storms.
- `api_journey` runs twice hourly: step 1 POSTs for a session using a vaulted key, step 2 uses the returned token, the assert validates the chained result. Copy the pattern for longer journeys.

## Setup

```sh
bunx swirls env set JOURNEY_API_KEY
```

Point the journey URLs at your real API, replace `you@example.com`, and define your first checks (e.g. `name: pricing API, url: https://api.you.com/v1/plans, expect_contains: "pro"`).

## Caveats

- GET-only for form-defined checks (the `http` node's method is static config); journeys handle POST flows.
- Assertions are body-content based; raw status codes are approximated by request success/failure.
- No latency percentiles or multi-region probes - this is correctness monitoring, not performance monitoring.
