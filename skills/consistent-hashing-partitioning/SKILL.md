---
name: consistent-hashing-partitioning
description: >-
  Designs data and request partitioning: hash vs range vs directory
  partitioning, consistent hashing with virtual nodes, rendezvous and jump
  hashing, Maglev-style lookup tables, rebalancing and resharding, hot-key
  and skew mitigation, and replica placement. Use when distributing data or
  load across nodes, choosing a shard key, designing caches or storage
  clusters, or planning resharding.
---

# Consistent Hashing and Partitioning

Partitioning decides scalability ceilings, hot spots, and how painful growth
will be. Choose the scheme for your access pattern and your rebalancing needs.

Contract: `../staff-design-partner/contract.md`.

## Intake

- What is being partitioned: data, cache entries, requests, work items?
- Access patterns: point lookups, range scans, multi-key operations
- Key distribution and skew (celebrity users, popular items, time-based keys)
- Cluster size and how often nodes join/leave
- Rebalancing tolerance: data movement cost and acceptable disruption

## Schemes

| Scheme | Pros | Cons | Use |
|--------|------|------|-----|
| Modulo hash (`hash(k) % N`) | Simple, even | Changing N remaps almost all keys | Fixed-size clusters only |
| Consistent hashing ring + virtual nodes | Adding a node moves ~1/N of keys; vnodes smooth load and heterogeneous capacity | Ring metadata, uneven without enough vnodes | Distributed caches, Dynamo-style stores |
| Rendezvous (highest random weight) | Simple, minimal movement, no ring | O(N) per lookup (fine for small N) | Picking replicas or servers from small sets |
| Jump consistent hash | No memory, fast, even | Buckets must be numbered sequentially; removing arbitrary nodes is awkward | Sharding into numbered buckets |
| Maglev hashing | Fast lookup table, even, minimal disruption | Table rebuild on change | Load balancers |
| Range partitioning | Range scans, locality | Hot spots on sequential keys; needs split/merge | Ordered stores (Bigtable/HBase-style) |
| Directory / lookup service | Arbitrary placement, move individual tenants | Extra hop, directory is critical | Multi-tenant sharding, cells |

## Rebalancing

- Use many logical partitions (e.g., 1024+) mapped to fewer physical nodes;
  move whole logical partitions.
- Throttle data movement; move during low traffic; verify before switching
  ownership.
- Avoid automatic rebalancing on transient failures (flapping can cause
  rebalance storms); distinguish failure from removal.

## Hot keys and skew

- Detect: per-key request metrics, top-k sketches.
- Mitigate: read replicas for hot keys, key splitting with suffixes (scatter
  writes, gather reads), local caching, dedicated partitions for whales,
  request coalescing.

## Replication placement

Replicate to the next N distinct physical nodes on the ring, spread across
AZs/racks (placement-aware ring walking).

## Output must include

Scheme choice with rationale, partition count math, key design, rebalancing
procedure, skew analysis and hot-key plan, replica placement, metadata
management (who knows the mapping, how it is updated).

## Related skills

`database-scaling`, `key-value-store-design`, `caching-strategies`,
`distributed-message-queue`, `edge-cdn-traffic`

## References

- [Dynamo](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [Jump Consistent Hash](https://arxiv.org/abs/1406.2294)
- [Maglev](https://research.google/pubs/maglev-a-fast-and-reliable-software-network-load-balancer/)
- [Bigtable](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/)
- [Designing Data-Intensive Applications (partitioning chapter)](https://dataintensive.net/)
