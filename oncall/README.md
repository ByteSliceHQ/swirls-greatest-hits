# On-Call: a PagerDuty-lite in one Swirls file

Responder roster with weekly rotation, escalation chain driven by the `uptime/` pipeline's `incidents` stream, and a public acknowledge form. Unacked incidents escalate to the next responder every 15 minutes.

## How it works

- `add_responder` form -> `responders` stream (escalation order via `position`). Rotation shifts the roster by week index, so first-on-call rotates weekly with zero configuration.
- Every 5 minutes, `page_oncall` reads recent `incidents` (cross-pipeline stream read from `uptime/`), drops anything acknowledged, and pages: level 0 first, then level N+1 if the last page is 15+ minutes old and unacked.
- The page email carries an incident key; anyone can ack via the public `ack_incident` form from a phone.
- `page_log` is both the audit trail and the escalation state machine.

## Setup

Deploy alongside `uptime/` (it consumes that pipeline's incident stream). Add 2+ responders. Replace `oncall@example.com` and the ack-form URL in the page email with your deployed form URL.

## Caveats

- Email paging only - add an `http` node to hit Twilio/Slack for higher-urgency channels.
- One page per 5-minute tick (deliberate pacing).
- Recovery transitions are not paged (the uptime pipeline already emails those).
