---
name: scale-zero-to-millions
description: >-
  Guides scaling a service from a single box to millions of users across every
  layer: client path and DNS, CDN (cost, TTL, cache keys), load balancing,
  service compute (vertical vs horizontal, autoscaling, ECS/EKS/VM/serverless
  topologies), internal networking to dependencies, external dependencies,
  caching, and database read/write paths. Use when growing a system, planning
  for 10x-100x traffic, or reviewing whether an architecture will scale.
---

# Scale from Zero to Millions

Scaling is a sequence of bottleneck removals, each with a cost. Never add a
layer before the numbers say you need it. Walk every layer, from the user's
device to the disk, and decide per layer: what breaks next, at what load, and
what the cheapest sufficient fix is.

Contract: `../staff-design-partner/contract.md`. Layer-by-layer detail:
[layers.md](layers.md). Stage playbook: [stages.md](stages.md).

## Intake (ask first)

1. **Current state:** architecture today, traffic (avg/peak QPS), data size,
   p50/p99 latency, error rate, cost, top incidents.
2. **Desired state:** target users/QPS and by when; latency and availability
   targets; geographic reach.
3. **Traffic shape:** read/write ratio, static vs dynamic content share,
   payload sizes, peak factor, seasonality, bot traffic share.
4. **State:** what is stateful (sessions, uploads, carts)? Where does it live?
5. **Data:** size, growth, consistency needs per entity, hot entities.
6. **Dependencies:** internal services and third parties on the critical path,
   their SLOs, rate limits, and pricing.
7. **Platform constraints:** cloud, existing orchestrator (ECS, EKS, VMs),
   team skills, budget, compliance, residency.

## The layer walk

| # | Layer | Key decisions | First thing that breaks |
|---|-------|---------------|-------------------------|
| 1 | Client and DNS | Domain strategy, DNS TTLs, latency/geo routing, health-checked failover | Long TTLs block failover; client retry storms |
| 2 | Edge / CDN | What is cacheable, cache keys, TTLs, invalidation, origin shield, WAF, cost per GB and per request | Origin overload on cache miss storms; cost from uncacheable variants |
| 3 | Load balancing | L4 vs L7, TLS termination, connection reuse, cross-zone, health checks, slow start | Uneven load, bad health checks ejecting healthy hosts, connection limits |
| 4 | Service compute | Stateless design, vertical vs horizontal, instance size, autoscaling signals, platform (VM/ECS/EKS/serverless) | CPU/memory saturation, thread or connection pool exhaustion, GC pauses |
| 5 | Internal network | Service discovery, east-west LB, mesh or not, cross-AZ traffic, NAT and egress, private endpoints | NAT gateway throughput/cost, cross-AZ data cost, DNS resolver limits |
| 6 | Internal dependencies | Timeouts, retries with budgets, circuit breakers, bulkheads, async where possible | Cascading latency, retry amplification |
| 7 | External dependencies | Rate limits, quotas, idempotency, caching responses, fallbacks, vendor SLOs | Third-party throttling or outage on the critical path |
| 8 | Caching | Client, CDN, app in-process, distributed cache; patterns and invalidation | Stampedes, hot keys, stale data, cache becoming a hidden primary |
| 9 | Database reads | Indexes, connection pooling, read replicas, replica lag handling, CQRS read models | Connection exhaustion, slow queries, replica lag |
| 10 | Database writes | Batching, queues to smooth bursts, partitioning/sharding, write-optimized stores | Single primary write ceiling, lock contention, hot partitions |
| 11 | Async and data pipeline | Queues for non-critical work, outbox, stream processing | Backlogs, poison messages, consumer lag |
| 12 | Observability, ownership, ops (mandatory) | Resource + service + business metrics; traces; logs with trace_id; SLOs; named owner/on-call; paging; autoscaling signals; capacity reviews | Blind spots at the layer that fails first; alerts with no owner |

Detail, options, and numbers for each: [layers.md](layers.md).

## Vertical vs horizontal

| | Vertical (scale up) | Horizontal (scale out) |
|--|--------------------|------------------------|
| How | Bigger instance | More instances behind a LB |
| Pros | Simple, no code change, no distribution problems | Near-linear capacity, fault tolerance, rolling deploys |
| Cons | Hard ceiling, single point of failure, downtime to resize, cost per unit rises at the top end | Requires statelessness, LB, distributed state, more moving parts |
| Use when | Early stage, stateful stores before sharding, quick relief | Stateless tiers always; stores once vertical ceiling or availability demands it |

Rule: make the service tier stateless early (sessions in a shared store or
signed tokens) so horizontal scaling is a config change, not a rewrite.
Databases scale vertically much longer than people expect; shard only when
you must.

## Autoscaling options (summary)

| Signal | Good for | Watch out |
|--------|----------|-----------|
| CPU utilization target | CPU-bound stateless services | Misleading for I/O-bound or memory-bound work |
| Request rate per target | Web/API tiers | Needs accurate per-instance capacity |
| Concurrency / in-flight requests | Latency-sensitive services | Requires app or proxy metrics |
| Queue depth or lag per worker | Async consumers | Scale-in can strand work; tune cooldowns |
| Scheduled / predictive | Known peaks, launches, seasonal events | Must be maintained; combine with reactive |

Always set min capacity to survive an AZ loss at peak, set max to protect
downstream dependencies and budget, and pre-scale before known events because
reactive scaling plus instance startup (often minutes for nodes) lags spikes.
Platform specifics (ECS, EKS with HPA/KEDA/Karpenter, VMs, serverless):
`compute-autoscaling`.

## Database read/write together

- **Read path:** cache -> read replica(s) -> primary only when read-your-writes
  is required. Route by consistency need, not by convenience.
- **Write path:** primary (or shard owner) -> commit -> publish change via
  outbox/CDC -> update caches, search indexes, and read models asynchronously.
- **Read-your-writes:** route the writing user's reads to the primary for a
  short window, or carry a version/LSN token and read from a replica that has
  caught up.
- **Replica lag:** monitor it as an SLI; shed reads to primary only within a
  budget so a lag spike does not overload the primary.
- **Scale writes:** batch, queue, partition by a key aligned with access
  patterns, then shard. See `database-scaling`.

## Workflow

1. Baseline: measure or estimate current load and per-layer utilization.
2. Target: compute load at the desired scale (`capacity-estimation`).
3. Walk the 12 layers; for each, record headroom and break point.
4. Order bottlenecks by the load at which they break.
5. For each, propose the cheapest sufficient fix and the next fix after it.
6. Add safety: overload protection, graceful degradation, static stability.
7. Cost the plan (`cost-architecture`) and stage it (see [stages.md](stages.md)).
8. Define the SLIs and alerts that will tell you the next bottleneck is near.

## Output must include

- Layer table with current headroom, break point, fix, cost, and owner.
- Target architecture diagram and the intermediate stages.
- Autoscaling policy per tier (signal, min, max, warm-up, pre-scale plan).
- Read/write routing rules and consistency guarantees.
- Dependency table with timeouts, retry budget, fallback.
- Cost at current, 10x, and 100x.

## Red flags

- Microservices or sharding before a single well-tuned instance is saturated.
- Stateful app servers with sticky sessions as the scaling strategy.
- Autoscaling on CPU for an I/O-bound service.
- CDN in front of everything with `Cache-Control: no-store` (paying for a proxy).
- Retries at every layer (multiplicative amplification).
- Read replicas used for reads that require fresh data.

## Related skills

`capacity-estimation`, `edge-cdn-traffic`, `compute-autoscaling`,
`caching-strategies`, `database-scaling`, `dependency-integration`,
`distributed-message-queue`, `reliability-failure-design`, `cost-architecture`

## References

- [AWS Well-Architected: Performance Efficiency and Reliability pillars](https://aws.amazon.com/architecture/well-architected/)
- [Load Balancing at the Frontend](https://sre.google/sre-book/load-balancing-frontend/)
- [Load Balancing in the Datacenter](https://sre.google/sre-book/load-balancing-datacenter/)
- [Handling Overload](https://sre.google/sre-book/handling-overload/)
- [Static stability using Availability Zones](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/)
- [Caching challenges and strategies](https://aws.amazon.com/builders-library/caching-challenges-and-strategies/)
- [Scaling Memcache at Facebook](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)
