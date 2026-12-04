---
name: edge-cdn-traffic
description: >-
  Designs the edge and traffic layer: DNS and global traffic management,
  anycast, CDN adoption and configuration (cache keys, TTLs, invalidation,
  origin shield, cost per GB and per request), WAF and DDoS protection, and
  L4/L7 load balancing with health checks. Use when deciding whether to use a
  CDN, tuning cache behavior or edge cost, routing global traffic, or
  designing load balancing and failover.
---

# Edge, CDN, and Traffic Management

The edge decides user-perceived latency, absorbs attacks and spikes, and is
often the largest bandwidth bill. Treat it as part of the system design, not
a checkbox.

Contract: `../staff-design-partner/contract.md`. Deep layer notes:
`../scale-zero-to-millions/layers.md` (sections 1-3).

## Intake

- User geography and latency targets per region
- Traffic mix: static assets, media, cacheable API, personalized API, uploads
- Monthly egress (GB) and request volume; peak events
- Freshness requirements per content type
- Security: DDoS exposure, bot traffic, WAF/compliance needs
- Failover expectations: RTO for region or origin loss
- Current provider(s) and contracts

## Decision: do you need a CDN?

| Signal | Lean CDN | Lean no CDN (yet) |
|--------|----------|-------------------|
| Users | Global or national | Single metro / internal |
| Content | Static, media, cacheable API | Fully personalized, low volume |
| Egress | Large and growing | Small |
| Threats | Public, attack-prone | Private network |
| Spikes | Launches, viral events | Flat |

## CDN design checklist

| Concern | Decision |
|---------|----------|
| Cacheability | Classify each route: immutable, revalidatable, private, no-store |
| Cache key | Path + only the query params and headers that change the response |
| TTL | Immutable: 1 year + fingerprinted URL. Semi-dynamic: seconds-minutes with `stale-while-revalidate` and `stale-if-error` |
| Invalidation | Versioned URLs first; purge by tag/surrogate key when supported; budget purge rate |
| Origin protection | Origin shield / tiered caching, request collapsing, negative caching, origin rate limit |
| Personalization | Edge-side composition or client-side fetch for private fragments; never cache responses with auth cookies by accident |
| Security | TLS at edge, WAF managed rules, rate limiting, bot management, origin only reachable from CDN |
| Observability | Hit ratio (requests and bytes), origin latency, 4xx/5xx at edge vs origin, cost per GB |
| Cost | Price class/regions, committed spend, compression, image/video optimization |

**Cost model:** `edge egress GB x $/GB + requests x $/10k + origin egress to
CDN + invalidations + WAF/bot add-ons`. Raising byte hit ratio from 80% to 95%
cuts origin egress by 4x.

## Global traffic management

| Option | Failover speed | Notes |
|--------|----------------|-------|
| DNS failover (health-checked) | TTL-bound, often minutes; some resolvers ignore low TTLs | Simple, cheap |
| Latency/geo DNS routing | TTL-bound | Good for active-active regions |
| Anycast global LB / accelerator | Seconds | Stable IPs, edge TLS, higher cost |
| Client-side region selection | App-controlled | Needs client updates; good for mobile |

## Load balancing

- L4 for raw throughput or non-HTTP protocols; L7 for routing, TLS, gRPC.
- Algorithms: least outstanding requests or power-of-two-choices beat round
  robin under heterogeneous latency.
- Health checks: shallow liveness for LB ejection; deep checks for alerting,
  not ejection (avoid ejecting the whole fleet on a shared dependency blip).
- Slow start, connection draining, cross-zone balancing, keep-alive tuning.
- Long-lived connections (WebSockets, gRPC streams): plan rebalancing (max
  connection age) and graceful drain.

## Failure modes

- Cache key explosion (cookies, UA, random params) -> near-zero hit ratio.
- Accidental caching of private data (data leak, security incident).
- Global purge -> origin stampede.
- DNS TTL too long for failover; or too short and resolvers overloaded.
- Origin reachable directly, bypassing WAF.
- Health checks that cascade a dependency outage into a full outage.

## Output must include

Route cacheability table, cache key and TTL policy, invalidation strategy,
origin protection, routing/failover design with expected RTO, edge security
controls, cost estimate at current and 10x, edge SLIs.

## Related skills

`scale-zero-to-millions`, `caching-strategies`, `security-privacy-design`,
`cost-architecture`, `video-streaming-design`, `reliability-failure-design`

## References

- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
- [RFC 5861: stale-while-revalidate and stale-if-error](https://www.rfc-editor.org/rfc/rfc5861)
- [Amazon CloudFront: cache key and TTL behavior](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-the-cache-key.html)
- [Load Balancing at the Frontend](https://sre.google/sre-book/load-balancing-frontend/)
- [Maglev](https://research.google/pubs/maglev-a-fast-and-reliable-software-network-load-balancer/)
- [Implementing health checks](https://aws.amazon.com/builders-library/implementing-health-checks/)
- [Netflix Open Connect](https://openconnect.netflix.com/)
