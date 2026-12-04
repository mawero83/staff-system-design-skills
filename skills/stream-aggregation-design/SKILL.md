---
name: stream-aggregation-design
description: >-
  Designs real-time and batch aggregation pipelines: event ingestion,
  windowing (tumbling, sliding, session), event time vs processing time,
  watermarks and late data, exactly-once processing semantics, state
  management, deduplication, hot keys, Lambda vs Kappa architectures, OLAP
  serving stores, and reconciliation with batch. Use when designing click or
  ad event aggregation, real-time analytics, leaderboards, metrics rollups,
  or any streaming computation.
---

# Stream Aggregation Design

Streaming correctness depends on time semantics and state. Decide what "the
count for 10:00-10:01" means when events arrive late, duplicated, or out of
order.

Contract: `../staff-design-partner/contract.md`.

## Intake

- Event volume (events/s avg/peak), event size, key cardinality
- Aggregations needed (counts, sums, distinct counts, top-k, percentiles)
- Window types and sizes; latency target for results
- Correctness: approximate acceptable? Billing-grade accuracy?
- Late data tolerance; retention of raw events; replay needs
- Query patterns on results (dashboards, APIs, billing exports)

## Architecture

```
producers -> durable log (partitioned by aggregation key)
  -> stream processor (dedupe, windowed aggregation, state with checkpoints)
  -> sink (OLAP store / key-value for serving)
raw log -> object storage (data lake) -> batch recompute for reconciliation
```

## Design points

| Area | Decision |
|------|----------|
| Time | Aggregate by event time; watermarks bound lateness; allowed lateness and side outputs for very late events |
| Windows | Tumbling for fixed buckets, sliding for moving averages, session for activity bursts |
| Semantics | Exactly-once state with checkpointing plus idempotent or transactional sinks; otherwise at-least-once with dedupe |
| Dedupe | Event IDs with TTL state; bounded by window plus lateness |
| Hot keys | Two-phase aggregation (pre-aggregate with salted keys, then merge) |
| Approximation | HyperLogLog for distinct counts, count-min sketch for heavy hitters, t-digest for percentiles |
| Serving | OLAP stores (ClickHouse, Druid, Pinot) or pre-aggregated key-value tables |
| Reconciliation | Batch recompute from raw log to verify or correct streaming results (required for billing) |
| Architecture | Kappa (stream only, replay from log) vs Lambda (stream + batch paths); prefer Kappa when replay is feasible |

## Failure modes

Processor restart double counting (checkpoints + idempotent sinks), backlog
after outage (catch-up capacity), skewed partitions, watermark stalls from an
idle partition, schema changes breaking jobs, late data silently dropped.

## Output must include

Event schema and volume, time semantics and watermark policy, window
definitions, processing guarantees, state size estimate, hot-key strategy,
serving store, reconciliation, replay and backfill procedure, metrics
(lag, watermark delay, late events dropped, checkpoint duration).

## Related skills

`distributed-message-queue`, `observability-platform-design`,
`data-consistency-transactions`, `database-scaling`, `url-shortener-design`

## References

- [Streaming 101 (Tyler Akidau)](https://www.oreilly.com/radar/the-world-beyond-batch-streaming-101/)
- [Questioning the Lambda Architecture](https://www.oreilly.com/radar/questioning-the-lambda-architecture/)
- [The Dataflow Model (VLDB 2015)](https://research.google/pubs/the-dataflow-model-a-practical-approach-to-balancing-correctness-latency-and-cost-in-massive-scale-unbounded-out-of-order-data-processing/)
- [Apache Flink: stateful stream processing concepts](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/stateful-stream-processing/)
- [Apache Kafka Streams concepts](https://kafka.apache.org/documentation/streams/core-concepts)
