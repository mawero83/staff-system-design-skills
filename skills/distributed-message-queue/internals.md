# Designing a message queue (internals)

Use when the task is to design the broker itself (interview or platform
build), not just use one.

## Requirements to pin down

- Producers/consumers count, msgs/s, message size, retention
- Delivery semantics and ordering guarantees offered
- Durability target (replication, fsync), latency target
- Multi-tenancy, quotas, geo-replication

## Core components

| Component | Responsibility |
|-----------|----------------|
| Brokers | Accept writes, serve reads, own partitions (leaders/followers) |
| Storage | Append-only segment files per partition, index files (offset -> position, time -> offset) |
| Metadata/coordination | Topic config, partition assignment, leader election, membership (Raft-based controller quorum or external coordination service) |
| Consumer coordinator | Group membership, partition assignment, offset storage |
| Producer client | Batching, compression, partitioning, retries, idempotence (producer ID + sequence numbers) |
| Consumer client | Fetching, offset commits, rebalancing protocol |

## Storage design

- Append-only segments (e.g., 1 GB files) rolled by size/time; sequential
  writes and reads exploit OS page cache; zero-copy transfer to network.
- Sparse index per segment for offset lookup.
- Retention: delete whole old segments; compaction keeps latest value per key.
- Tiered storage: offload old segments to object storage.

## Replication

- Leader per partition; followers fetch from leader.
- In-sync replica (ISR) set; commit when all ISR (or a quorum) have the
  record; high watermark exposes only committed records to consumers.
- `acks` levels trade latency for durability; `min.insync.replicas`-style
  settings prevent acknowledged writes with too few copies.
- Leader election from ISR only (unclean election trades data loss for
  availability: make it a conscious choice).
- Rack/AZ-aware replica placement.

## Delivery semantics

- At-most-once: commit offset before processing.
- At-least-once: process then commit; duplicates on crash.
- Exactly-once within the system: idempotent producer + transactional writes
  of output and offsets atomically; external side effects still need
  idempotent consumers.

## Scaling

- Partitions are the unit of parallelism and placement; rebalance
  partitions across brokers as cluster grows (throttled data movement).
- Batching and compression at producer; fetch size tuning at consumer.
- Quotas per client/tenant to prevent noisy neighbors.

## Delayed and scheduled messages

Options: timing wheel in broker; delay topics per delay bucket; external
scheduler writing to topic at due time. Trade precision vs complexity.

## Failure scenarios to walk

Leader crash mid-write, follower lag beyond ISR threshold, controller
failover, disk full, network partition between AZs, consumer crash before
commit, rebalance during processing, producer retry after timeout (duplicate
without idempotence).

## Metrics

Produce/consume rate, request latency p99, under-replicated partitions, ISR
shrink/expand rate, consumer lag (time), disk usage, controller elections,
rebalance frequency.
