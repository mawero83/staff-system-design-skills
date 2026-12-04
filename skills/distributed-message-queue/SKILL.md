---
name: distributed-message-queue
description: >-
  Designs and selects messaging systems end to end: queue vs log vs pub/sub
  semantics, delivery guarantees, ordering and partitioning, consumer groups,
  retention, replication and durability, backpressure and lag, retries, DLQs,
  poison messages, schema evolution, and broker internals. Compares Kafka,
  Pulsar, RabbitMQ, NATS, Redis Streams, SQS/SNS, Pub/Sub, Event Hubs,
  Kinesis, and others with pros and cons. Use when adding async processing,
  choosing a broker, designing event-driven integration, or designing a
  message queue itself.
---

# Distributed Message Queue

Queues decouple time, rate, and failure domains. They also hide problems:
backlogs, duplicates, reordering, and poison messages. Design semantics first,
then pick technology.

Contract: `../staff-design-partner/contract.md`.
Product comparison: [broker-catalog.md](broker-catalog.md).
Building one yourself (internals): [internals.md](internals.md).

## Intake

- Use case: task queue (work distribution), event stream (facts many consumers
  read), pub/sub fan-out, request buffering, CDC, log aggregation
- Throughput (msgs/s and MB/s, avg/peak), message size distribution
- Ordering: none, per key, global? Delivery: at-most-once, at-least-once,
  effectively-once?
- Latency target end to end (ms, seconds, minutes)
- Retention and replay needs (hours, days, forever)
- Number of consumer groups and fan-out; independent consumer speeds?
- Durability: can you lose messages? RPO on AZ/region loss?
- Ops model: managed vs self-run, cloud constraints, team skills, budget
- Multi-tenancy and isolation needs

## Semantic choices

| Dimension | Options | Implications |
|-----------|---------|--------------|
| Model | Queue (message consumed once by one worker) / Log (retained, many readers with offsets) / Pub/sub topics (fan-out copies) | Log supports replay and new consumers; queue supports per-message ack and simple work distribution |
| Delivery | At-most-once / at-least-once / effectively-once | Effectively-once = at-least-once + idempotent consumer or transactional processing; "exactly once" holds only inside a system boundary |
| Ordering | None / per partition key / global | Ordering limits parallelism to partition count; global order means one partition |
| Acknowledgment | Per message ack / offset commit | Per-message ack enables selective redelivery; offsets enable cheap high throughput |
| Retention | Delete on ack / time or size based / compacted by key / tiered storage | Replay, rebuild read models, audit |
| Consumption | Push / pull (long poll) | Pull gives natural backpressure |
| Durability | Replication factor, in-sync replicas, fsync policy, acks=all | Latency vs durability |
| Routing | Topic, key-based partitioning, header/routing-key exchanges, filtering | Flexibility vs throughput |

## Designing the topology

1. Define events vs commands. Events: past-tense facts, many consumers.
   Commands: one handler, expect a result.
2. Choose partition key = the entity whose ordering matters (order ID, user
   ID). Check skew: one hot key caps throughput of its partition.
3. Size partitions: `partitions >= max(peak MB/s / per-partition MB/s,
   max consumer parallelism needed)`, plus growth headroom. Over-partitioning
   costs metadata, memory, and rebalance time.
4. Consumer groups per independent use case so slow consumers do not block
   others.
5. Retries: in-place retry with backoff for transient errors; retry topics
   with delays for longer waits; DLQ after N attempts with alerting and a
   redrive tool.
6. Schemas: registry with compatibility rules (backward/forward), versioned
   events, never break consumers.
7. Producer reliability: outbox or CDC from the database; idempotent producer
   settings where supported; acks from all in-sync replicas for critical data.

## Backpressure and lag

- Lag (messages or time behind head) is the core SLI. Alert on lag age, not
  just count.
- Autoscale consumers on lag per worker (e.g., KEDA scalers); cap by
  partition count and downstream capacity.
- Protect downstreams: consumer concurrency limits; a queue must not become a
  firehose into a database.
- Plan for backlog drain: can you catch up 1 hour of backlog within the SLO
  while live traffic continues? Drain rate = consumer capacity - ingest rate.
- Prefer newer work when old work is worthless (LIFO or TTL drop for
  time-sensitive messages) - see "Avoiding insurmountable queue backlogs".

## Failure modes

| Failure | Mitigation |
|---------|------------|
| Duplicate delivery | Idempotent consumers, dedupe by message ID with TTL store, conditional writes |
| Poison message blocks partition | Bounded retries, DLQ, skip-and-record |
| Consumer rebalance storms | Cooperative/incremental rebalancing, static membership, tune session timeouts |
| Broker disk full | Retention by size and time, tiered storage, alerts on disk usage |
| Hot partition | Better key, key salting (loses strict per-key order), split hot tenants |
| Producer outage loses events | Outbox with relay, local buffering with limits |
| Region loss | Cross-region replication (async; define RPO), consumer offset translation |
| Schema break | Registry compatibility checks in CI |
| Unbounded backlog | Lag alerts, load shedding, TTL, capacity for drain |

## Choosing technology (short version)

| Need | Strong candidates |
|------|-------------------|
| High-throughput event log, replay, stream processing ecosystem | Apache Kafka (self-run or managed), Redpanda, Apache Pulsar |
| Simple managed task queue, no ops | Amazon SQS, Google Cloud Tasks, Azure Queue Storage / Service Bus |
| Managed fan-out pub/sub | Amazon SNS (+SQS), Google Pub/Sub, Azure Service Bus topics, Event Grid |
| Complex routing, per-message acks, priorities, RPC patterns | RabbitMQ |
| Very low latency messaging, edge/IoT, lightweight streams | NATS / NATS JetStream |
| Managed streaming without Kafka API | Amazon Kinesis Data Streams, Azure Event Hubs (also exposes a Kafka-compatible endpoint), Google Pub/Sub |
| Multi-tenant geo-replicated streaming with tiered storage | Apache Pulsar |
| Small scale, already running Redis | Redis Streams (understand persistence limits) |

Full pros/cons, limits to check, and cost notes: [broker-catalog.md](broker-catalog.md).

## Output must include

Semantics table (model, delivery, ordering, retention), topic/queue topology,
partition key and count math, producer reliability (outbox), consumer
idempotency and retry/DLQ design, lag SLO and autoscaling, backlog drain
analysis, durability and DR (RPO), schema strategy, technology choice vs one
alternative with cost estimate, observability (lag, throughput, errors, DLQ
depth, rebalances).

## Red flags

- "We need Kafka" for 50 msgs/s of task distribution.
- No DLQ, or DLQ without alerting and redrive.
- Consumers that are not idempotent under at-least-once delivery.
- Global ordering requirements accepted without questioning.
- Queue used to hide a downstream that cannot handle steady-state load.

## Related skills

`data-consistency-transactions`, `stream-aggregation-design`,
`notification-system-design`, `observability-platform-design`,
`compute-autoscaling`, `dependency-integration`

## References

- [Kafka: a Distributed Messaging System for Log Processing](https://www.microsoft.com/en-us/research/wp-content/uploads/2017/09/Kafka.pdf)
- [Apache Kafka documentation: design](https://kafka.apache.org/documentation/#design)
- [Avoiding insurmountable queue backlogs](https://aws.amazon.com/builders-library/avoiding-insurmountable-queue-backlogs/)
- [Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [RabbitMQ: reliability guide](https://www.rabbitmq.com/docs/reliability)
- [Apache Pulsar: architecture overview](https://pulsar.apache.org/docs/next/concepts-architecture-overview/)
- [NATS JetStream](https://docs.nats.io/nats-concepts/jetstream)
- [Amazon SQS developer guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [Google Cloud Pub/Sub overview](https://cloud.google.com/pubsub/docs/pubsub-basics)
