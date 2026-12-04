# Designing a metrics monitoring and alerting system

Use when the task is to design the platform itself.

## Requirements to pin down

- Number of hosts/pods/services, active series, samples/s ingest
- Resolution (10 s, 60 s) and retention per resolution (raw days, downsampled
  months/years)
- Query patterns: dashboards (recent, high QPS), ad hoc (wide range), alert
  rules (frequent, small)
- Multi-tenancy, availability target (monitoring must be more available than
  what it monitors), multi-region

## Estimates (example)

- 100k pods x 500 series each = 50 M active series.
- 10 s scrape -> 5 M samples/s.
- Compressed sample ~1-2 bytes (Gorilla-style delta-of-delta + XOR) ->
  ~5-10 MB/s -> ~0.5-1 TB/day raw before replication.

## Architecture

```
targets -> collection (pull scrapers or push via OTLP/remote-write agents)
  -> ingestion gateway (auth, rate limit, validation, cardinality limits)
  -> distributors (hash series to ingesters, replication factor 3)
  -> ingesters (in-memory head block + WAL, flush blocks to object storage)
  -> compactor (merge blocks, downsample, apply retention)
  -> store gateways (serve historical blocks from object storage)
  -> query frontend (split by time, cache results, fairness per tenant)
  -> rule evaluators (recording + alerting rules) -> notifier -> on-call routing
```

## Key decisions

| Decision | Options | Trade-off |
|----------|---------|-----------|
| Pull vs push | Pull (service discovery, up metric, easy to debug) / push (short-lived jobs, cross-network, serverless) | Many systems support both |
| Storage | Local TSDB / distributed TSDB on object storage | Simplicity vs scale and retention |
| Data model | Labels (dimensional) | Cardinality must be governed |
| Compression | Delta-of-delta timestamps, XOR floats | CPU vs storage |
| Downsampling | 5 min and 1 h aggregates (min, max, sum, count) | Precision loss for old data |
| Query caching | Results cache by step-aligned time ranges | Staleness for recent data |
| HA | Replicated ingest (RF=3) with dedupe at query | Cost |

## Failure modes

Cardinality explosion from a bad deploy (enforce per-tenant limits and reject
or drop new series), ingester OOM, query of death (limits on series per query
and time range), object storage throttling, rule evaluation lag (alert delays),
monitoring outage coinciding with production outage (external watchdog).

## Metrics about the metrics system

Ingest rate, rejected samples, active series per tenant, ingester memory, WAL
replay time, query latency p99, rule evaluation duration and misses, notifier
delivery failures.
