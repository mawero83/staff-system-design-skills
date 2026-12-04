---
name: key-value-store-design
description: >-
  Designs a distributed key-value store or evaluates one: data partitioning,
  replication, tunable consistency with quorums, conflict resolution
  (versioning, vector clocks, LWW), failure detection (gossip), hinted
  handoff, anti-entropy with Merkle trees, and storage engines (LSM vs B-tree).
  Use when designing a key-value store, choosing between leaderless and
  leader-based replication, or reasoning about quorum consistency.
---

# Key-Value Store Design

The canonical exercise in distributed systems trade-offs: partitioning,
replication, consistency, and failure handling in one system.

Contract: `../staff-design-partner/contract.md`.

## Intake

- Value size range, key count, total data, read/write QPS
- Latency target (p99), availability target
- Consistency needs: strong, read-your-writes, eventual with conflict merge?
- Multi-region? Durability requirements?
- Operations: get/put/delete only, or range scans, TTL, transactions?

## Design dimensions

| Dimension | Options |
|-----------|---------|
| Partitioning | Consistent hashing with vnodes (`consistent-hashing-partitioning`) or range partitions |
| Replication | Leader-follower (simpler consistency) or leaderless (higher write availability) |
| Consistency | Quorums: N replicas, W write acks, R read acks; W + R > N gives overlapping reads/writes (not linearizability by itself) |
| Conflicts | Last-writer-wins (simple, loses updates), version vectors with client merge, CRDTs |
| Failure detection | Gossip-based membership and phi-accrual style detectors |
| Temporary failures | Sloppy quorum and hinted handoff |
| Permanent divergence | Anti-entropy with Merkle trees; read repair |
| Storage engine | LSM tree (write-optimized: memtable, WAL, SSTables, compaction, bloom filters) or B-tree (read-optimized, in-place updates) |

## Read and write paths (leaderless example)

Write: coordinator hashes key -> sends to N replicas -> waits for W acks ->
replicas append to WAL and memtable -> memtable flushes to SSTables.

Read: coordinator queries R replicas -> returns latest version (or siblings
for client merge) -> read repair stale replicas asynchronously.

## Trade-off table

| Setting (N=3) | Behavior |
|---------------|----------|
| W=1, R=1 | Fastest, weakest consistency |
| W=2, R=2 | Balanced; tolerates one replica failure for reads and writes |
| W=3, R=1 | Fast reads, writes fail if any replica down |

## Failure scenarios to walk

Node crash during write, network partition splitting replicas, concurrent
writes to same key, clock skew with LWW, compaction falling behind (read
amplification), disk full, hot key on one partition.

## Output must include

API, partitioning and replication scheme, consistency configuration and
anomalies accepted, conflict resolution, failure detection and repair,
storage engine choice, capacity math, operational metrics (latency per
operation, compaction backlog, repair progress, hinted handoff queue).

## Related skills

`consistent-hashing-partitioning`, `data-consistency-transactions`,
`database-scaling`, `caching-strategies`, `object-storage-design`

## References

- [Dynamo](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [Bigtable](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/)
- [Raft](https://raft.github.io/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)
- [Jepsen analyses](https://jepsen.io/analyses)
