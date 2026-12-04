# Layer-by-layer scaling guide

For each layer: questions to ask, options, numbers to compute, failure modes,
and cost levers.

## 1. Client and DNS

**Ask:** Web, mobile, or API clients? Can you ship client changes quickly
(mobile release cycles)? Global users?

**Options:**
- DNS with health-checked failover; latency-based or geo routing for
  multi-region.
- Anycast IPs (global accelerators, anycast LBs) to reach the nearest edge and
  fail over without waiting on DNS TTL expiry.
- Client-side: exponential backoff with jitter, request coalescing, offline
  queues, HTTP/2 or HTTP/3 connection reuse.

**Numbers:** DNS TTL (60-300 s typical for failover-capable records; resolvers
may not honor low TTLs), connection setup cost (TLS 1.3 = 1 RTT, 0-RTT resume).

**Failure modes:** clients that retry immediately and in lockstep; hard-coded
IPs; long TTLs during failover; mobile clients you cannot update.

**Cost levers:** fewer round trips, compression, payload trimming.

## 2. Edge and CDN

**Ask:** What share of bytes and requests is static, semi-static, or
personalized? How fresh must content be? Do you need WAF, bot management,
DDoS protection? Egress volume per month?

**Do you need a CDN?**
- Yes if: global users, large static assets or media, bursty public traffic,
  DDoS exposure, or origin egress cost dominates.
- Maybe not (yet) if: small regional user base, mostly personalized
  uncacheable API traffic, low egress. A CDN still helps with TLS termination
  near users and DDoS absorption.

**Caching design:**
- Cache key: minimize variance. Strip tracking query params, normalize
  headers, avoid `Vary: User-Agent` and cookies in the key unless required.
- TTL strategy: long TTLs plus versioned (fingerprinted) URLs for immutable
  assets (`Cache-Control: public, max-age=31536000, immutable`); short TTLs
  with `stale-while-revalidate` and `stale-if-error` for semi-dynamic content
  (RFC 5861 / RFC 9111 semantics).
- Invalidation: prefer versioned URLs over purge; purges are rate-limited,
  sometimes slow, and sometimes billed.
- Origin shield / tiered cache: collapses misses from many PoPs into one
  origin request.
- Request collapsing: ensure the CDN coalesces concurrent misses for the same
  object.
- Negative caching: cache 404s briefly to stop miss storms on missing objects.

**Numbers:** cache hit ratio (requests and bytes separately), origin QPS =
total QPS x (1 - hit ratio), egress GB/month x price per GB, request count x
price per 10k requests.

**Failure modes:** cache key explosion, accidental caching of personalized
responses (data leak), purge storms, origin overload after a global purge or
cold start, CDN outage (consider multi-CDN only at large scale; it doubles
operational complexity).

**Cost levers:** byte hit ratio, compression (Brotli), image optimization,
regional price classes, committed-use pricing, keeping origin in the same
provider to reduce origin egress.

## 3. Load balancing

**Options:**
- L4 (TCP/UDP, very high throughput, low latency, no HTTP awareness).
- L7 (HTTP routing, TLS termination, header-based routing, retries, gRPC).
- Algorithms: round robin, least outstanding requests, power of two choices,
  consistent hashing for affinity.

**Design points:** health checks that test dependencies shallowly (deep checks
can eject the entire fleet during a dependency outage), slow start for new
targets, connection draining on deploys, cross-zone balancing, keep-alive and
connection reuse to backends.

**Failure modes:** health-check flapping, thundering herd on new targets,
long-lived connections (WebSockets, gRPC) that never rebalance, LB connection
or LCU limits, pre-warming needs for sudden spikes.

## 4. Service compute

**Ask:** CPU-bound, memory-bound, or I/O-bound? Per-request service time?
Startup time? Stateful pieces?

**Vertical first, then horizontal.** Make the tier stateless: externalize
sessions (shared cache or signed tokens), uploads (object storage), and
scheduled jobs (a scheduler with leader election or a managed scheduler).

**Sizing:** per-instance capacity from load tests at target p99, not from
CPU alone. Concurrency = QPS x latency; size thread pools and connection
pools to match. Memory = baseline + per-request working set x concurrency +
caches + GC headroom.

**Topologies:**
- VMs + autoscaling groups: simple, full control, slower scaling (minutes).
- Containers on ECS (EC2 or Fargate): simple orchestration, service
  autoscaling via target tracking, capacity providers for cluster scaling.
- Containers on Kubernetes (EKS/GKE/AKS): richest ecosystem; HPA for pods,
  KEDA for event-driven scaling, Cluster Autoscaler or Karpenter for nodes;
  higher operational cost.
- Serverless functions: scale to zero and fast burst, per-invocation pricing,
  cold starts, concurrency limits, connection management to databases.

See `compute-autoscaling` for platform comparison and policies.

**Failure modes:** GC pauses, thread pool exhaustion, memory leaks under load,
noisy neighbors, slow startup that defeats autoscaling, deploys that drop
capacity below safe levels.

## 5. Internal network

**Ask:** How do services find each other? How much traffic crosses AZs or
regions? How do services reach the internet and managed services?

**Options:** DNS-based discovery, client-side LB, service mesh (mTLS, retries,
telemetry, traffic shifting at the cost of latency and operational load),
private endpoints to managed services (avoid NAT), zone-aware routing.

**Numbers:** cross-AZ GB/month x price; NAT gateway processed GB x price;
per-hop latency (same-AZ ~0.1-0.5 ms).

**Failure modes:** NAT gateway bottlenecks and costs, DNS resolver throttling,
ephemeral port exhaustion, mesh control-plane outages, MTU issues.

## 6. Internal dependencies

- Timeouts on every call, derived from the caller's latency budget (deadline
  propagation).
- Retries only for idempotent operations, with exponential backoff, jitter,
  and a retry budget (for example, retries less than 10% of requests).
- Retry at one layer only, usually closest to the user or at the client
  library, not at every hop.
- Circuit breakers and bulkheads (separate pools per dependency).
- Move non-critical calls off the request path (async via queue).
- Adaptive concurrency limits to protect yourself (see Netflix
  concurrency-limits).

## 7. External dependencies

- Inventory: SLA, rate limits, quotas, pricing, data residency, outage history.
- Wrap each behind an adapter with timeouts, idempotency keys, and metrics.
- Cache responses where semantics allow; queue writes for retry with dedupe.
- Decide the degraded mode explicitly: fail closed, fail open, serve stale,
  or queue for later. Avoid untested fallbacks.
- Multi-vendor only when the business case justifies the complexity.

## 8. Caching

Layers: client -> CDN -> API gateway -> in-process -> distributed cache ->
database buffer pool. Patterns, invalidation, stampede protection, and hot-key
handling: `caching-strategies`.

## 9. Database reads

Order of operations: fix queries and indexes -> connection pooling (proxy if
many clients) -> cache hot reads -> read replicas -> purpose-built read stores
(search index, materialized views, CQRS read models) -> partition reads.

Replica lag handling: route consistency-sensitive reads to the primary or use
session tokens; alert on lag; cap primary fallback.

## 10. Database writes

Order of operations: batch writes -> make writes async through a queue when
the user does not need synchronous confirmation -> reduce write amplification
(fewer indexes, smaller rows) -> vertical scale primary -> partition tables ->
shard by a key aligned with access patterns -> purpose-built write-optimized
stores (LSM-based wide-column or key-value).

Watch: lock contention on hot rows (counters, inventory), sequence/auto-
increment hotspots, large transactions, schema migrations under load.

## 11. Async pipeline

Queues absorb bursts and decouple failure domains. Design for at-least-once
delivery with idempotent consumers, dead-letter queues, backpressure, and lag
SLOs. See `distributed-message-queue`.

## 12. Observability, ownership, and ops (mandatory)

A scaled system without supportability is an outage waiting for a silent
failure. This layer is never optional.

Per layer: traffic, errors, latency, saturation. CDN hit ratio; LB 5xx and
target health; pool utilization; replica lag; queue lag; cache hit ratio and
evictions. Autoscaling signals must be the same metrics you trust for capacity.

Also required:

- **Three metric layers:** resource (USE), service (RED + saturation +
  dependency clients), business/journey SLIs.
- **Traces** on the request path; **structured logs** with `trace_id`
  (trace then log).
- **Named owner and on-call** for each service; SLO-based pages with runbooks.

See `observability-platform-design`, especially `telemetry-signals.md` and
`../staff-design-partner/whole-design-checklist.md`.
