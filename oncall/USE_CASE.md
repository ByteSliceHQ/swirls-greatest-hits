# Use case: on-call paging without per-responder pricing

**Category:** Replace incident alerting SaaS (PagerDuty, Opsgenie, Better Stack on-call).
**Audience:** Small teams who need "wake the right person, escalate if ignored" without per-user-per-month incident-platform pricing.
**Artifact:** One `.swirls` file composing with `uptime/`: roster, weekly rotation, 15-minute escalation chain, public ack.

## The pitch

PagerDuty's core loop is a state machine: incident opens -> page level 0 -> wait -> unacked? -> page level 1. Here the state machine is two streams (`page_log`, `incident_acks`) and a planning code node; the rotation is `week % roster.length`. The composition is the showcase: this pipeline consumes the uptime pipeline's `incidents` stream directly - adding paging to monitoring took zero changes to the monitoring.

| Their feature | Here |
|---|---|
| On-call schedule | weekly rotation computed from the roster stream |
| Escalation policy | 15-min unacked -> next responder, capped at roster size |
| Acknowledge | public form, works from a phone lock screen |
| Audit timeline | `page_log` + `incident_acks` streams |

## Demo arc

Take down a monitored site -> within 5 min responder 1 is paged with the incident key -> ignore it -> 15 min later responder 2 gets "ESCALATION L1" -> responder 2 acks via the public form -> paging stops. Bring the site back; the uptime pipeline emails recovery.

## Honest caveats

Email-only paging (no push/SMS/phone-call without adding an `http` node); no calendar-based overrides or vacation handling; single escalation policy rather than per-service policies.
