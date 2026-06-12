# Uptime: UptimeRobot / Pingdom, covered in one Swirls file

Register URLs via a form, probe them every 5 minutes, get alerted only on state **transitions** (down / recovered, no alert spam), and receive a daily SLA report with per-monitor uptime percentages.

## How it works

- `add_monitor` form -> `monitors` stream (the monitor list).
- `run_checks` every 5 min: `map` probes up to 25 URLs concurrently; a `failurePolicy: fallback` on the HTTP node converts hard failures into a clean "down" verdict instead of a crashed run.
- `compare` diffs against the last `monitor_state` record - alerts fire only when something *changes*.
- `incidents` stream is the incident log; `uptime_report` at 08:00 UTC computes 24h uptime from the state history.

## Setup

Replace `you@example.com` / `uptime@example.com`, deploy, add monitors in the Portal form. Email is Resend (vendor-managed key). No other secrets needed.

## Caveats

- Status-only checks (no latency timing or keyword matching yet).
- 5-minute resolution; tighten the cron if you need faster detection.
- A monitor that is down on its very first check alerts immediately; recovery alerts always require a prior state.
