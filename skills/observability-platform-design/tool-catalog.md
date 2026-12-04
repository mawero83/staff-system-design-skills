# Observability tool catalog

Representative products by category with general pros and cons. Features and
pricing change frequently: verify current docs and pricing before deciding.
Listing is not endorsement.

## Instrumentation and collection

| Tool | Type | Pros | Cons |
|------|------|------|------|
| OpenTelemetry (SDKs, Collector) | OSS standard | Vendor-neutral APIs and OTLP; metrics, logs, traces; huge ecosystem; collector processors for sampling, redaction, routing | Moving parts to operate; some language SDKs mature at different speeds |
| Fluent Bit / Fluentd | OSS log shippers | Lightweight (Fluent Bit), many outputs | Config complexity at scale |
| Vector | OSS pipeline | High performance, transforms (VRL), many sinks | Smaller community than Fluent |
| Grafana Alloy | OSS collector | OTel-compatible, Prometheus-native pipelines | Grafana-ecosystem oriented |

## Metrics

| Tool | Type | Pros | Cons |
|------|------|------|------|
| Prometheus | OSS TSDB + scraping + alert rules | De facto standard for cloud-native; PromQL; simple single binary | Single-node storage; long-term retention and global view need add-ons; cardinality limits |
| Thanos | OSS (Prometheus long-term, global query) | Object-storage retention, global querying, downsampling | Many components |
| Grafana Mimir | OSS horizontally scalable Prometheus backend | Multi-tenant, very large scale | Operational complexity |
| VictoriaMetrics | OSS TSDB | Resource-efficient, Prometheus-compatible, simple cluster mode | Smaller ecosystem |
| M3 | OSS TSDB | Built for very large scale | Complex to operate; less active community |
| InfluxDB | OSS/commercial TSDB | Good for IoT/events | Different query languages across versions |
| Cloud native (CloudWatch, Cloud Monitoring, Azure Monitor) | Managed | Zero setup for provider resources | Per-metric/API pricing, weaker query power, lock-in |

## Logs

| Tool | Type | Pros | Cons |
|------|------|------|------|
| Elasticsearch / OpenSearch | OSS search engine | Full-text search, rich querying, Kibana / OpenSearch Dashboards | Indexing cost and cluster operations at high volume |
| Grafana Loki | OSS log store | Indexes labels only, cheap object storage, pairs with Prometheus labels | Full-text queries scan data; label cardinality discipline required |
| ClickHouse-based (e.g., SigNoz, self-built) | OSS columnar | Fast aggregations, good compression, SQL | Schema design and ops |
| Cloud native (CloudWatch Logs, Cloud Logging, Log Analytics) | Managed | Integrated, no ops | Ingest pricing at volume, query limits |

## Traces

| Tool | Type | Pros | Cons |
|------|------|------|------|
| Jaeger | OSS | Mature, OTel-native ingestion | Storage backend to operate (Cassandra/Elasticsearch/others) |
| Grafana Tempo | OSS | Object-storage backed, cheap at volume, trace-ID lookup plus TraceQL | Search depends on configuration and attribute indexing |
| Zipkin | OSS | Simple, long-standing | Fewer modern features |
| Cloud native (X-Ray, Cloud Trace, Application Insights) | Managed | Integrated | Sampling and query limits, lock-in |

## Unified commercial platforms

| Product | Strengths | Trade-offs |
|---------|-----------|-----------|
| Datadog | Broad integrations, unified metrics/logs/traces/RUM/security, strong UX | Cost grows quickly with hosts, custom metrics, log indexing, and spans; pricing complexity |
| New Relic | Unified platform, usage-based pricing model | Cost at high ingest; query language learning curve |
| Dynatrace | Automatic discovery and dependency mapping, AI-assisted root cause | Premium pricing; agent-centric approach |
| Splunk (Enterprise / Observability Cloud) | Powerful log search and security analytics, enterprise features | Expensive at volume |
| Honeycomb | High-cardinality wide-event exploration, BubbleUp-style analysis, SLOs | Less focused on traditional infra metrics; requires event-oriented instrumentation |
| Grafana Cloud | Managed Prometheus/Loki/Tempo/Mimir stack, OSS-compatible | Usage-based costs; multiple query languages |
| Elastic Cloud | Managed Elastic stack, search-centric | Index-based cost profile |
| Chronosphere | Large-scale metrics with cardinality control | Primarily metrics/traces focus; enterprise pricing |
| Lightstep / ServiceNow Cloud Observability | Tracing-first heritage | Product direction tied to parent company |

## Alerting, on-call, and incident tooling

| Tool | Pros | Cons |
|------|------|------|
| Prometheus Alertmanager | Grouping, inhibition, silences, routing; free | Configuration as code only; no on-call scheduling |
| Grafana Alerting / Grafana OnCall | Unified alert rules across data sources | Feature set varies by edition |
| PagerDuty | Mature on-call, escalation, event orchestration | Per-user cost |
| Opsgenie / incident.io / FireHydrant / Rootly | On-call and incident workflows | Check product roadmaps and pricing |

## Profiling and RUM

- Continuous profiling: Grafana Pyroscope (OSS), Parca (OSS), commercial APM profilers.
- RUM and synthetics: commercial suites, OSS options (e.g., Sentry for errors
  and performance, Grafana Faro, Prometheus blackbox exporter for probes).

## Selection questions

1. What scale (series, GB/day, spans/s) and growth?
2. Build/operate vs buy: is there a team to run the stack 24/7?
3. Query needs: high-cardinality exploration vs dashboards and alerts?
4. Data residency and PII constraints?
5. Lock-in tolerance: is OpenTelemetry the instrumentation layer regardless of backend?
6. Unit cost targets (per host, per GB, per million spans) and chargeback model?

## Common hybrid patterns

- OTel everywhere + Prometheus-compatible metrics + Loki or OpenSearch logs +
  Tempo or Jaeger traces + Grafana: OSS stack with object-storage economics.
- OTel everywhere + one commercial platform for APM/traces + cheap OSS or cloud
  storage for bulk logs.
- Cloud-native metrics/logs for provider resources + OTel-based APM for
  application telemetry.
