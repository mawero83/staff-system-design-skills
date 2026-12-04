---
name: observability-platform-design
description: >-
  Designs observability and alerting for a system or an entire platform:
  telemetry pillars (metrics, logs, traces, plus profiles and events),
  instrumentation with OpenTelemetry, collection pipelines, storage and
  retention, cardinality and cost control, SLO-based alerting, dashboards,
  and the design of a metrics/monitoring/alerting system itself. Compares
  open-source and commercial products with pros and cons. Use when choosing
  observability tools, designing monitoring or alerting, reducing telemetry
  cost, or designing a metrics and alerting platform.
---

# Observability Platform Design

Observability exists to answer new questions about production quickly and to
page humans only when users are hurting. Design from questions and SLOs, not
from tools.

Contract: `../staff-design-partner/contract.md`.
Product catalog: [tool-catalog.md](tool-catalog.md).
Alerting design: [alerting.md](alerting.md).
Building a metrics/alerting system itself: [metrics-system-internals.md](metrics-system-internals.md).

## Intake

- Scope: one service, a product, or a company-wide platform?
- Current stack, pain (cost, blind spots, alert fatigue, slow queries, MTTR)
- Scale: services, hosts/pods, request volume, log GB/day, active metric
  series, span volume
- Critical user journeys and existing SLOs
- Retention and compliance (audit logs, PII in logs, residency)
- Team: who operates the platform, who consumes it, on-call model
- Budget and buy vs build preference; cloud/vendor constraints

## Pillars and when each wins

| Signal | Best for | Cost driver | Pitfalls |
|--------|----------|-------------|----------|
| Metrics | Alerting, SLOs, trends, capacity, dashboards | Active series (cardinality) x resolution x retention | High-cardinality labels (user ID, request ID) explode cost |
| Logs | Detailed event context, audit, debugging rare paths | GB ingested and indexed x retention | Unstructured logs, PII, debug logs in prod, indexing everything |
| Traces | Latency breakdown across services, dependency mapping, root-causing tail latency | Spans ingested x retention | Missing context propagation, sampling that drops the interesting traces |
| Profiles (continuous profiling) | CPU/memory hotspots in code | Profile volume | Overhead tuning |
| Wide events / structured events | High-cardinality exploration ("what is different about slow requests?") | Event volume | Requires columnar backend and discipline in attributes |
| Real user monitoring / synthetics | User-perceived latency and availability, outside-in checks | Sessions, check frequency | Privacy, noisy synthetic alerts |

Correlate signals with shared identifiers: trace ID in logs, exemplars on
metrics, consistent resource attributes (service, version, region, cluster)
following OpenTelemetry semantic conventions.

## Instrumentation

- OpenTelemetry SDKs and auto-instrumentation as the vendor-neutral default;
  OTLP as the wire protocol.
- Golden signals per service: latency (distribution, not average), traffic,
  errors, saturation. RED for request-driven services, USE for resources.
- Business-level SLIs from critical user journeys (checkout success, message
  delivered).
- Span attributes for the dimensions you will slice by (tenant tier, endpoint,
  region, version); keep unbounded IDs out of metric labels.
- Structured JSON logs with severity, trace/span IDs, and stable keys.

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

## Alerting (summary)

Page on symptoms users feel, tied to SLOs, using multi-window multi-burn-rate
alerts. Ticket on causes and slow burns. Every page must be actionable with a
runbook. Full method: [alerting.md](alerting.md).

## Output must include

Signal strategy per pillar, instrumentation standard (conventions, required
attributes), pipeline diagram with buffering and sampling, backend choices
with alternatives and cost estimate (series, GB/day, spans/s), retention
tiers, SLOs and alert policy, dashboards per audience, ownership and
meta-monitoring, migration plan if replacing tools.

## Red flags

- Alerting on CPU or "any error" instead of user-facing symptoms.
- No SLOs, so every alert is a guess.
- Unlimited cardinality from user IDs or URLs with IDs in metric labels.
- Logs as the only signal; grepping in incidents.
- Telemetry pipeline that can block or crash the application.
- Monitoring stack hosted in the same failure domain it monitors, with no
  external check.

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
