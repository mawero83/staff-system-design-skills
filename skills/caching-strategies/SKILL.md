---
name: caching-strategies
description: >-
  Designs caching across layers (client, CDN, gateway, in-process,
  distributed cache, database) with explicit patterns (cache-aside,
  read-through, write-through, write-behind), TTL and invalidation strategy,
  stampede and hot-key protection, consistency trade-offs, sizing, and
  failure behavior. Use when adding or reviewing a cache, fixing stale data or
  cache stampedes, or reducing database and origin load.
---

# Caching Strategies

A cache is a consistency trade made for latency and cost. Every cache needs
an answer to: what is cached, where, for how long, how it is invalidated,
what happens on a miss storm, and what happens when the cache is down.

Contract: `../staff-design-partner/contract.md`.

## Intake

- What data, read/write ratio, object size, object count, access skew
- Tolerated staleness per data type (seconds? never?)
- Current backend load and latency; target hit rate
- Personalization and authorization (per-user data in shared caches?)
- Behavior required if the cache is unavailable

## Where to cache

| Layer | Latency | Scope | Good for | Risk |
|-------|---------|-------|----------|------|
| Client / browser | 0 | Per user | Static assets, user prefs | Hard to invalidate |
| CDN / edge | ms near user | Global | Public and semi-static content | Private data leaks |
| In-process | ns-us | Per instance | Small hot reference data | Inconsistency across instances, memory pressure |
| Distributed cache (Redis, Memcached, managed equivalents) | sub-ms to ms | Shared | Sessions, hot objects, computed results | Hot keys, network hop, cluster ops |
| Database buffer / materialized views | varies | Shared | Repeated queries | Refresh cost |

## Patterns

| Pattern | How | Pros | Cons |
|---------|-----|------|------|
| Cache-aside (lazy) | App reads cache, on miss reads DB and fills | Simple, cache failure is not fatal | Stale until TTL/invalidation; miss storms |
| Read-through | Cache library loads from DB on miss | Centralized loading logic | Coupling to cache provider |
| Write-through | Write to cache and DB synchronously | Cache always warm for written keys | Write latency; caches unread data |
| Write-behind | Write to cache, flush to DB async | Fast writes, batching | Data loss risk on cache failure; complex |
| Refresh-ahead | Refresh hot keys before expiry | Avoids expiry-induced misses | Wasted refreshes |

## Invalidation

- TTL as the safety net on everything; add jitter to TTLs to avoid synchronized
  expiry.
- Event-driven invalidation from the write path via outbox or CDC (delete on
  write is safer than update on write: avoids racing stale writes).
- Versioned keys (`user:123:v42`) to make invalidation an atomic pointer change.
- For read-your-writes, bypass or update the cache for the writing session.
- Know the race: read miss -> read DB (old) -> writer updates DB and deletes
  cache -> reader sets old value. Mitigate with short TTLs, leases (as in the
  Facebook memcache paper), or version checks.

## Stampede and hot-key protection

- Request coalescing / single-flight per key.
- Leases or locks so one caller recomputes while others wait or serve stale.
- Probabilistic early expiration.
- Serve stale on error or during refresh.
- Hot keys: replicate key across shards (key suffixing), local in-process
  tier for the hottest items, read replicas of cache nodes.
- Warm caches before cutovers and after flushes; never flush globally at peak.

## Sizing

`working set = hot fraction x objects x (object size + overhead)`. Measure hit
rate vs size curve if possible. Backend load after cache = total reads x
(1 - hit rate); design the backend to survive a cold cache or a degraded hit
rate, or have an explicit load-shedding plan.

## Failure behavior

- Cache down: is the backend sized to absorb full load? If not, the cache is
  a critical dependency and needs HA, capacity planning, and SLOs like a
  database.
- Eviction storms from memory pressure; monitor evictions and memory.
- Network partitions and failover in clustered caches can lose writes; never
  store data you cannot rebuild unless the cache is configured and treated as
  a durable store.

## Output must include

Cache placement per data type, pattern, TTL and invalidation path, staleness
guarantee, stampede and hot-key strategy, sizing math, hit-rate target and
SLI, backend capacity on cache loss, security (no cross-tenant leakage).

## Red flags

- No TTL; invalidation "handled by the app" without a mechanism.
- Cache used as the source of truth by accident.
- Caching authorization decisions without revocation strategy.
- Shared cache keys without tenant or user scoping.

## Related skills

`edge-cdn-traffic`, `database-scaling`, `scale-zero-to-millions`,
`data-consistency-transactions`, `key-value-store-design`

## References

- [Caching challenges and strategies](https://aws.amazon.com/builders-library/caching-challenges-and-strategies/)
- [Scaling Memcache at Facebook](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)
- [TAO](https://www.usenix.org/conference/atc13/technical-sessions/presentation/bronson)
- [Azure: Cache-Aside pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside)
- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
