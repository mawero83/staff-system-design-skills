# Alerting design

## Principles

1. Page only for urgent, user-impacting, actionable conditions.
2. Alert on symptoms (SLO burn, user-facing errors and latency); investigate
   causes with dashboards and traces.
3. Every page links to a runbook and a dashboard.
4. **Every page has a named owner:** team, on-call schedule or escalation
   target, and a timebound escalate-if-no-ack policy. Telemetry without
   ownership does not support the product.
5. Track alert quality: pages per shift, percentage actionable, time to
   acknowledge, false-positive rate. Delete or fix noisy alerts.

## Ownership contract (required in designs)

| Field | Example |
|-------|---------|
| Service / component | `checkout-api` |
| Owning team | Payments Platform |
| Primary page target | team on-call schedule |
| Escalate after | 15 minutes no ack → secondary / manager |
| SLOs that page | availability 99.9% / 30d; latency p99 < 300 ms |
| Runbook | link |
| Dashboard | link (golden signals + journey) |

If ownership is unknown at design time, mark `MISSING: on-call owner` with
who must resolve it before launch — do not ship "alerts TBD".

## SLO-based burn-rate alerting

Error budget = 1 - SLO target over the window (e.g., 30 days).
Burn rate = observed error rate / (1 - SLO target).

Multi-window, multi-burn-rate (from the SRE Workbook) for a 30-day 99.9% SLO:

| Severity | Long window | Short window | Burn rate | Budget consumed at trigger |
|----------|-------------|--------------|-----------|----------------------------|
| Page | 1 h | 5 min | 14.4 | 2% |
| Page | 6 h | 30 min | 6 | 5% |
| Ticket | 3 d | 6 h | 1 | 10% |

Both windows must exceed the threshold: the long window gives significance,
the short window gives fast reset after recovery.

Low-traffic services: use longer windows, synthetic traffic, or aggregate
across similar services; avoid paging on a handful of requests.

## Alert classes

| Class | Route | Examples |
|-------|-------|----------|
| Page (urgent) | On-call, 24/7 | Fast SLO burn, total outage, data loss risk, security incident |
| Ticket (soon) | Team queue | Slow burn, capacity approaching limit, certificate expiry within 14 days |
| Informational | Dashboards only | Deploy events, autoscaling activity |

## Noise controls

- Grouping (by service/cluster), inhibition (suppress cause alerts when a
  higher-level outage alert fires), deduplication, silences during planned work.
- `for` durations to filter blips, but not so long they delay real pages.
- Hysteresis for resource alerts.

## Alerting system design (if building one)

- Rule evaluation near the data (avoid query fan-out across regions for
  paging rules).
- Evaluation must be HA (duplicate evaluators with dedupe at notifier).
- Notification pipeline with retries, multiple channels, escalation.
- Dead man's switch: an always-firing alert whose absence pages via an
  external system.
- Alert state stored durably for audit and analytics.
