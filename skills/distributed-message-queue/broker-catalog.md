# Messaging technology catalog

General characteristics as of publication. Limits, features, and pricing
change: verify in official docs before deciding.

## Open source / self-hostable

### Apache Kafka
- **Model:** partitioned, replicated append-only log; consumer groups with offsets.
- **Pros:** very high throughput; replay; log compaction; huge ecosystem
  (Connect, Streams, schema registries, Flink integration); transactions and
  idempotent producers for exactly-once within Kafka; KRaft removes ZooKeeper.
- **Cons:** operational complexity (partitions, rebalances, upgrades, disk);
  ordering only per partition; no native per-message ack or delay queues;
  partition count planning; consumer lag management.
- **Fit:** event streaming backbone, CDC, stream processing, log pipelines.
- **Managed:** Amazon MSK, Confluent Cloud, Aiven, others.

### Redpanda
- **Model:** Kafka-API-compatible log, single binary, no JVM.
- **Pros:** Kafka API with simpler ops and low tail latency; tiered storage.
- **Cons:** source-available license (check terms); smaller community than Kafka.
- **Fit:** teams wanting Kafka semantics with simpler operations.

### Apache Pulsar
- **Model:** topics served by stateless brokers over Apache BookKeeper storage;
  queue and stream semantics; multi-tenancy (tenants/namespaces).
- **Pros:** compute/storage separation; tiered storage; geo-replication built
  in; per-message ack and shared subscriptions plus ordered streams.
- **Cons:** more components (brokers, bookies, metadata store); smaller
  ecosystem; operational expertise less common.
- **Fit:** multi-tenant platforms, geo-replicated messaging, mixed queue+stream.

### RabbitMQ
- **Model:** AMQP broker with exchanges (direct, topic, fanout, headers) and
  queues; quorum queues (Raft) for durability; streams for log-like use.
- **Pros:** flexible routing; per-message ack; priorities; TTL and dead
  lettering; mature; good for task queues and RPC-style patterns.
- **Cons:** lower throughput than log systems at very large scale; large
  backlogs hurt performance (classic queues); clustering subtleties.
- **Fit:** task distribution, complex routing, moderate throughput.

### NATS / NATS JetStream
- **Model:** lightweight subject-based pub/sub; JetStream adds persistence,
  streams, consumers, key-value and object store.
- **Pros:** very low latency; simple ops; small footprint; leaf nodes for edge.
- **Cons:** smaller ecosystem for stream processing; JetStream semantics
  differ from Kafka (evaluate carefully at large retention scale).
- **Fit:** service messaging, IoT/edge, control planes, low-latency fan-out.

### Redis Streams
- **Model:** append-only stream data type with consumer groups.
- **Pros:** simple if Redis already exists; low latency.
- **Cons:** memory-bound; durability depends on persistence config and
  failover behavior; not a long-retention log.
- **Fit:** small to moderate queues, ephemeral work.

### Others worth knowing
- **Apache ActiveMQ Artemis:** JMS-compatible broker for enterprise integration.
- **ZeroMQ:** brokerless messaging library (no durability by itself).

## Managed cloud services

### Amazon SQS (+ SNS for fan-out)
- **Pros:** zero ops; scales automatically; per-message visibility timeout and
  ack; DLQs; delay queues; FIFO queues with deduplication and message groups.
- **Cons:** no replay after delete; standard queues are at-least-once and
  unordered; FIFO has throughput limits per queue/message group (check
  current quotas); message size limits (large payloads via object storage
  pointer).
- **Fit:** task queues, decoupling services on AWS, SNS->SQS fan-out.

### Amazon Kinesis Data Streams
- **Pros:** managed sharded log; replay within retention; integrates with AWS
  analytics.
- **Cons:** per-shard throughput limits; shard management (or on-demand
  mode at higher cost); AWS-specific API.
- **Fit:** clickstreams, telemetry ingestion on AWS.

### Google Cloud Pub/Sub
- **Pros:** global, serverless pub/sub; push or pull; ordering keys; exactly-
  once delivery option within Pub/Sub; dead-letter topics; seek/replay with
  retention.
- **Cons:** GCP-specific; ordering keys reduce throughput per key; cost at
  high volume.
- **Fit:** event distribution on GCP; fan-out; ingestion.

### Azure Service Bus / Event Hubs / Event Grid
- **Service Bus:** enterprise queues and topics, sessions (ordered groups),
  transactions, DLQ. Fit: business workflows.
- **Event Hubs:** partitioned streaming ingestion with Kafka-compatible
  endpoint. Fit: telemetry and stream ingestion.
- **Event Grid:** event routing for reactive, push-based integration.

### Managed Kafka (MSK, Confluent Cloud, Aiven, etc.)
- **Pros:** Kafka API without running brokers yourself (to varying degrees).
- **Cons:** still need partition planning, client tuning, cost awareness
  (cross-AZ replication traffic can dominate).

## Comparison summary

| | Kafka | Pulsar | RabbitMQ | NATS JS | SQS | Pub/Sub | Kinesis |
|--|-------|--------|----------|---------|-----|---------|---------|
| Replay | Yes | Yes | Streams only | Yes | No | Seek within retention | Yes |
| Per-message ack | No (offsets) | Yes | Yes | Yes | Yes | Yes | No (checkpoints) |
| Ordering | Per partition | Per key/partition | Per queue (single consumer) | Per stream/subject | FIFO per group | Per ordering key | Per shard |
| Throughput ceiling | Very high | Very high | High | High | Very high (standard) | Very high | Per-shard scaling |
| Ops burden (self-run) | High | High | Medium | Low | None | None | None |
| Delay/scheduled msgs | DIY | Yes | Via plugins/TTL | Limited | Yes | No native (use scheduler) | No |

## Cost notes

- Self-run log systems: brokers, disks (retention x replication), cross-AZ
  replication and consumer traffic (often the hidden top cost).
- Managed per-request pricing: cost scales with message count; batch messages
  to reduce requests.
- Large payloads: store in object storage and send a pointer.
