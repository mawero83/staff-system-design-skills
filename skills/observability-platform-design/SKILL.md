---
name: observability-platform-design
description: >-
  Designs observability and alerting for a system or an entire platform:
  telemetry pillars (metrics, logs, traces, plus profiles and events), when
  to use each signal and trade-offs, trace-then-log correlation, resource vs
  service vs business metrics, ownership and paging, instrumentation with
  OpenTelemetry, collection pipelines, storage and retention, cardinality and
  cost control, SLO-based alerting, dashboards, and designing a metrics
  platform itself. Compares open-source and commercial products with pros and
  cons. Use when choosing observability tools, designing monitoring or
  alerting, instrumenting software, reducing telemetry cost, or whenever a
  system design needs supportability.
---

# Observability Platform Design

Observability exists to answer new questions about production quickly and to
page humans only when users are hurting. Design from questions and SLOs, not
from tools. **Every product design in this pack must include a telemetry and
ownership plan** — see `../staff-design-partner/whole-design-checklist.md`.

Contract: `../staff-design-partner/contract.md`.
**When to use metrics vs logs vs traces (mandatory read for software designs):**
[telemetry-signals.md](telemetry-signals.md).
Product catalog: [tool-catalog.md](tool-catalog.md).
Alerting and ownership: [alerting.md](alerting.md).
Building a metrics/alerting system itself: [metrics-system-internals.md](metrics-system-internals.md).

## Intake

- Scope: one service, a product, or a company-wide platform?
- Current stack, pain (cost, blind spots, alert fatigue, slow queries, MTTR)
- Scale: services, hosts/pods, request volume, log GB/day, active metric
  series, span volume
- Critical user journeys and existing SLOs
- Retention and compliance (audit logs, PII in logs, residency)
- **Ownership:** who owns each service? On-call rotation? Escalation?
- Budget and buy vs build preference; cloud/vendor constraints

## Pillars and when each wins

Full trade-offs and the **trace-then-log** rule: [telemetry-signals.md](telemetry-signals.md).

| Signal | Best for | Cost driver | Pitfalls |
|--------|----------|-------------|----------|
| Metrics | Alerting, SLOs, trends, capacity, dashboards | Active series (cardinality) x resolution x retention | High-cardinality labels (user ID, request ID) explode cost; infra-only metrics miss product failure |
| Logs | Detailed event context, audit, debugging rare paths | GB ingested and indexed x retention | Unstructured logs, PII, debug logs in prod, indexing everything; alerting from logs alone |
| Traces | Latency breakdown across services, dependency mapping, root-causing tail latency | Spans ingested x retention | Missing context propagation, sampling that drops the interesting traces |
| Profiles (continuous profiling) | CPU/memory hotspots in code | Profile volume | Overhead tuning |
| Wide events / structured events | High-cardinality exploration ("what is different about slow requests?") | Event volume | Requires columnar backend and discipline in attributes |
| Real user monitoring / synthetics | User-perceived latency and availability, outside-in checks | Sessions, check frequency | Privacy, noisy synthetic alerts |

**Default for software:** traces on the critical path → structured logs that
include `trace_id` / `span_id` → metrics at three layers (resource, service
RED/saturation, business/journey). Correlate with shared resource attributes
(service, version, region, cluster) per OpenTelemetry semantic conventions.

## Metrics layers (do not stop at CPU)

1. **Resource / underlay:** CPU, memory, disk, network, node/pod pressure (USE).
2. **Service:** RED + saturation per critical route/job; client-side dependency
   latency/errors; queue lag; cache hit ratio; DB pool and replica lag.
3. **Business / journey:** outcomes users feel (orders completed, messages
   delivered, signups). Infra green with broken checkout is still an outage.

## Instrumentation

- OpenTelemetry SDKs and auto-instrumentation as the vendor-neutral default;
  OTLP as the wire protocol.
- Propagate context across HTTP/gRPC **and** async boundaries (queue metadata).
- Golden signals per service: latency (distribution, not average), traffic,
  errors, saturation. RED for request-driven services, USE for resources.
- Business-level SLIs from critical user journeys.
- Span attributes for dimensions you will slice by (tenant tier, endpoint,
  region, version); keep unbounded IDs out of metric labels (put them on spans/logs).
- Structured JSON logs with severity, **trace/span IDs**, and stable keys.

## Pipeline architecture

```
apps (OTel SDK) -> local agent/collector (batch, enrich, redact)
  -> gateway collectors (sampling, routing, rate limits)
  -> backends: metrics TSDB | log store | trace store | event store
  -> query, dashboards, alert evaluation -> notification routing
```

Design points:
- Buffering and backpressure so telemetry outages never take down apps
  (drop telemetry before blocking requests).
- Tail-based sampling at gateways to keep errors and slow traces; head
  sampling for volume control.
- Redaction of secrets and PII at the collector.
- Routing by tenant/team for chargeback and isolation.
- Meta-monitoring: the monitoring system must be monitored from outside itself.

## Cost and cardinality control

- Budget per team for series, log GB, spans; show cost in dashboards.
- Drop or aggregate unused metrics; recording rules for expensive queries.
- Log levels and sampling; route debug logs to cheap storage; tier retention
  (hot days, warm weeks, cold object storage months).
- Convert high-volume logs to metrics where only counts are used.
- Enforce label allow-lists at the collector.

## Alerting and ownership (summary)

Page on symptoms users feel, tied to SLOs, using multi-window multi-burn-rate
alerts. Ticket on causes and slow burns. Every page must be actionable with a
runbook **and a named owning team / on-call**. Observability without ownership
is noise. Full method: [alerting.md](alerting.md).

## Output must include

Signal strategy per pillar (and when each is used), metrics at resource +
service + business layers, instrumentation standard (conventions, required
attributes, trace-then-log), pipeline diagram with buffering and sampling,
backend choices with alternatives and cost estimate (series, GB/day, spans/s),
retention tiers, SLOs and alert policy, dashboards per audience, **ownership
and on-call map**, meta-monitoring, migration plan if replacing tools.

## Red flags

- Alerting on CPU or "any error" instead of user-facing symptoms.
- No SLOs, so every alert is a guess.
- Unlimited cardinality from user IDs or URLs with IDs in metric labels.
- Logs as the only signal; grepping in incidents.
- Traces without log correlation (or logs without `trace_id`).
- Only resource metrics; no service or business/journey metrics.
- Telemetry pipeline that can block or crash the application.
- Monitoring stack hosted in the same failure domain it monitors, with no
  external check.
- Alerts that page nobody in particular / no runbook / no escalation.

## Related skills

`reliability-failure-design`, `stream-aggregation-design`,
`distributed-message-queue`, `cost-architecture`, `security-privacy-design`

## References

- [Monitoring Distributed Systems (SRE book)](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Alerting on SLOs (SRE workbook)](https://sre.google/workbook/alerting-on-slos/)
- [Implementing SLOs (SRE workbook)](https://sre.google/workbook/implementing-slos/)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [OpenTelemetry semantic conventions](https://opentelemetry.io/docs/specs/semconv/)
- [Prometheus: overview](https://prometheus.io/docs/introduction/overview/)
- [Dapper](https://research.google/pubs/dapper-a-large-scale-distributed-systems-tracing-infrastructure/)
- [The USE Method (Brendan Gregg)](https://www.brendangregg.com/usemethod.html)
- [The RED Method (Grafana Labs)](https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/)
