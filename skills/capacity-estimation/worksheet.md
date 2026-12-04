# Capacity worksheet

Copy, fill, and label each input `MEASURED`, `GIVEN`, or `ASSUMED`.

## 1. Traffic

| Action | Per user/day | DAU | Requests/day | Avg QPS | Peak factor | Peak QPS | R/W |
|--------|--------------|-----|--------------|---------|-------------|----------|-----|
| | | | | | | | |

Add fan-out rows (e.g., one post -> N follower writes) and retry amplification
(typically 1.05-1.2x in healthy state; much higher during incidents without
retry budgets).

## 2. Storage

| Entity | Writes/day | Bytes each | Retention (days) | Replication | Index overhead | Total |
|--------|-----------|------------|------------------|-------------|----------------|-------|
| | | | | | | |

Remember: backups and snapshots, WAL/binlogs, search indexes, analytics copies,
logs and traces.

## 3. Bandwidth

| Path | QPS | Payload | Ingress | Egress | CDN-offloadable? |
|------|-----|---------|---------|--------|------------------|
| | | | | | |

## 4. Compute

| Service | Peak QPS | Per-instance QPS (measured or benchmarked) | Target util | Instances (N) | +AZ loss (N+1) |
|---------|----------|---------------|-------------|---------------|----------------|
| | | | | | |

Concurrency check: in-flight = QPS x latency. Size thread pools, connection
pools, and database max connections from this.

## 5. Cache

| Cache | Objects | Size | Hot fraction | Working set | Target hit rate | Backend QPS after cache |
|-------|---------|------|--------------|-------------|-----------------|-------------------------|
| | | | | | | |

## 6. Partitions / shards

| Store | Throughput need | Per-partition limit | Storage need | Per-partition limit | Partitions |
|-------|-----------------|---------------------|--------------|---------------------|-----------|
| | | | | | |

## 7. Worked example (short-link service)

- 100 M new links/month (`GIVEN`) -> ~40 writes/s avg, ~200/s peak (`ASSUMED` 5x).
- Read/write 100:1 (`ASSUMED`) -> ~4,000 reads/s avg, ~20,000/s peak.
- 500 bytes/record, 10-year retention -> 100M x 12 x 10 x 500 B = 6 TB raw,
  x3 replication = ~18 TB.
- Hot 20% of links serve 80% of reads; cache 20% of 1 year (240M x 500 B) ~ 120 GB
  -> fits in a small in-memory cache cluster.
- Bottleneck: none at this scale on a single well-indexed primary for writes;
  reads served from cache and replicas. Design changes at ~50x writes (shard by
  key) or global latency targets (multi-region read replicas / edge caching).
