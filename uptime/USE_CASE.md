# Use case: uptime monitoring without the per-monitor pricing

**Category:** Replace monitoring SaaS (UptimeRobot, Pingdom, Better Stack's uptime tier).
**Audience:** Anyone with more than a handful of URLs to watch - agencies with client sites, indie hackers with several products, platform teams who find per-monitor pricing insulting.
**Artifact:** One `.swirls` file. ~400 lines. Form-managed monitor list, transition-only alerting, daily SLA report.

## The pitch

Uptime SaaS pricing scales on exactly two numbers: how many monitors and how often you check. Both are just loop bounds here - `maxItems: 25` and a cron string. The entire product is one file:

| Their feature | Here |
|---|---|
| Add a monitor (dashboard) | Portal form -> `monitors` stream |
| The checker fleet | `map` node, 25 URLs, concurrency 5, every 5 minutes |
| Down detection without crashes | `failurePolicy: fallback` turns a failed probe into data |
| Alert only on change | diff vs the previous `monitor_state` record - the stream IS the state machine |
| Incident timeline | `incidents` stream, queryable |
| SLA / uptime % report (paid tier) | daily code-node arithmetic over state history, emailed free |

## The demo arc

1. Add three URLs in the form. 2. Take down one of your staging sites. 3. Within 5 minutes: "DOWN: staging (https://...)". 4. Bring it back: "RECOVERED". Exactly two emails, not forty. 5. Next morning: "staging: 97.92 percent over 288 checks."

## Generalizes to

SSL expiry checks, API contract probes (assert on response shape in the verdict node), cron-job dead-man switches, competitor uptime tracking for sales ammo.

## Honest caveats

Status-only (no latency or multi-region probes); 5-minute floor is a scheduling choice, not a limit; no public status page - that needs a frontend, which is not what Swirls replaces.
