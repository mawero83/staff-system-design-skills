---
name: database-scaling
description: >-
  Chooses and scales datastores from access patterns: relational vs key-value
  vs document vs wide-column vs search vs time-series, indexing, connection
  pooling, read replicas with lag-aware routing, read/write splitting, CQRS,
  partitioning and sharding, resharding, multi-region replication, backups and
  RPO/RTO. Use when selecting a database, scaling reads or writes, sharding,
  or reviewing data-tier bottlenecks.
---

# Database Selection and Scaling

Start from access patterns and correctness requirements, not from a favorite
database. Scale in the cheapest order: queries and indexes, pooling, caching,
replicas, vertical, partitioning, sharding, purpose-built stores.

Contract: `../staff-design-partner/contract.md`. Store comparison:
[datastore-catalog.md](datastore-catalog.md).

## Intake

- Entities and the top 5-10 access patterns (query shape, frequency, latency)
- Read/write QPS (avg/peak), data size now and in 3 years, row/item sizes
- Transactions: which operations must be atomic across which entities?
- Consistency: strong, read-your-writes, bounded staleness, eventual?
- Durability: RPO/RTO, backup and restore expectations, retention, deletion
- Multi-region needs, residency, compliance
- Team expertise and operational model (managed vs self-run)

## Selection

1. Write access patterns as queries.
2. If you need multi-entity transactions, joins, and ad hoc queries at modest
   scale: relational first. It scales further than most assume.
3. If access is by key with massive scale and simple queries: key-value or
   wide-column, designed around partition keys.
4. Add specialized stores for specialized access (search, time-series, graph,
   analytics), fed from the system of record via CDC or events.
5. Name the system of record for each entity. Everything else is derived and
   rebuildable.

## Read scaling

| Step | Notes |
|------|-------|
| Query and index tuning | Explain plans, covering indexes, avoid N+1, paginate with cursors |
| Connection pooling | Fleet-wide connection budget below DB max; use a proxy/pooler for many clients or serverless |
| Caching | See `caching-strategies` |
| Read replicas | Async replication -> lag. Route only staleness-tolerant reads |
| Read models (CQRS) | Denormalized views, search indexes, materialized views fed by CDC |

**Read/write routing:**
- Writes and consistency-critical reads -> primary.
- Read-your-writes -> primary for a short window after a write, or pass a
  commit position token and read from a replica that has caught up.
- Everything else -> replicas or cache.
- Monitor replica lag; cap fallback to primary to avoid overloading it.

## Write scaling

| Step | Notes |
|------|-------|
| Reduce write cost | Fewer indexes, smaller rows, batch inserts, avoid hot-row updates (use sharded counters) |
| Smooth bursts | Queue writes that do not need synchronous confirmation |
| Vertical scaling | Often the right call before sharding |
| Partitioning | Table partitioning by time or key for maintenance and pruning |
| Sharding | Split data across independent primaries by shard key |
| Distributed SQL / wide-column | Built-in partitioning and replication at the cost of latency and new failure modes |

## Sharding design

- **Shard key:** high cardinality, evenly distributed, aligned with the
  dominant access pattern so most queries hit one shard. Tenant ID for B2B;
  user ID for consumer; avoid monotonic keys (time, auto-increment) as the
  leading key for hash-distributed stores.
- **Strategy:** hash (even, poor range scans), range (range scans, hotspot
  risk), directory/lookup (flexible, extra hop), consistent hashing (see
  `consistent-hashing-partitioning`).
- **Cross-shard:** avoid cross-shard transactions; if needed use sagas or a
  store that supports distributed transactions. Global secondary indexes are
  async and cost writes.
- **Resharding:** plan from day one: logical shards (many) mapped to physical
  nodes (few); move logical shards with dual-write or log-based copy and
  verified cutover.
- **Hot tenants:** dedicated shards or cells for large tenants.

## Replication and multi-region

| Model | Pros | Cons |
|-------|------|------|
| Single primary, async replicas | Simple, fast writes | Replica lag; failover may lose recent writes (RPO > 0) |
| Synchronous / semi-sync replicas | RPO ~0 within region | Write latency, availability coupling |
| Consensus-based (Raft/Paxos) | Strong consistency, automatic failover | Quorum latency, especially cross-region |
| Multi-primary / active-active | Local writes everywhere | Conflict resolution (LWW loses data; CRDTs or app logic needed) |

## Data safety

Backups with tested restores (restore drills, measured RTO), point-in-time
recovery, delayed replicas or snapshots against logical corruption, schema
migrations that are backward compatible (expand -> migrate -> contract),
online schema change tools for large tables, deletion and retention policies.

## Output must include

Access pattern table, store choice per entity with system of record, schema
and keys, read/write routing rules, consistency guarantees, scaling path with
thresholds, shard key analysis, replication and failover with RPO/RTO,
backup/restore plan, cost drivers (IOPS, storage, replicas, cross-AZ).

## Red flags

- NoSQL chosen "for scale" with relational access patterns and joins.
- Replica reads for data the user just wrote.
- Shard key that creates a hot shard (celebrity users, current day).
- No restore test; backups assumed to work.
- Fleet connection count exceeding DB max under autoscaling.

## Related skills

`caching-strategies`, `data-consistency-transactions`,
`consistent-hashing-partitioning`, `key-value-store-design`,
`scale-zero-to-millions`, `migration-evolution`

## References

- [Designing Data-Intensive Applications](https://dataintensive.net/)
- [Dynamo](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [Bigtable](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/)
- [Spanner](https://www.usenix.org/conference/osdi12/technical-sessions/presentation/corbett)
- [Azure: Sharding pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/sharding)
- [Azure: CQRS pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)
- [Jepsen analyses](https://jepsen.io/analyses)
