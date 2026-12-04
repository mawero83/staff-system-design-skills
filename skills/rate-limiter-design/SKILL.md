---
name: rate-limiter-design
description: >-
  Designs rate limiting and quota systems: algorithms (token bucket, leaky
  bucket, fixed window, sliding log, sliding window counter), placement
  (client, edge, gateway, service, per dependency), distributed counters,
  multi-tenant quotas and fairness, response semantics, and failure behavior.
  Use when protecting APIs or dependencies, enforcing tenant quotas, designing
  a rate limiter service, or preventing abuse and overload.
---

# Rate Limiter Design

Rate limiting protects capacity, enforces fairness and contracts, and limits
abuse. Decide what you are protecting and from whom before choosing an
algorithm.

Contract: `../staff-design-partner/contract.md`.

## Intake

- Purpose: overload protection, tenant fairness, paid quotas, abuse/bot
  defense, protecting a fragile dependency?
- Keys: per user, API key, tenant, IP, endpoint, or combinations
- Limits and windows; burst allowance; global vs per region accuracy
- Request volume and number of distinct keys
- Behavior when the limiter itself fails: fail open or fail closed?

## Algorithms

| Algorithm | Pros | Cons | Use |
|-----------|------|------|-----|
| Token bucket | Allows bursts up to bucket size, simple state (tokens, timestamp) | Burst tuning | Most API limits |
| Leaky bucket (queue) | Smooth output rate | Adds latency, queue management | Shaping traffic to a fragile backend |
| Fixed window counter | Trivial, cheap | 2x burst at window edges | Coarse quotas (daily) |
| Sliding window log | Exact | Memory per request | Low-volume, strict limits |
| Sliding window counter | Good accuracy, low memory | Approximation | High-volume per-key limits |
| Concurrency limiter | Limits in-flight work, adapts to latency | Needs feedback signal | Protecting services from overload |

## Placement

| Layer | Good for |
|-------|----------|
| Client SDK | Being a good citizen, avoiding wasted calls |
| Edge / WAF | IP and bot limits, DDoS absorption |
| API gateway | Per-key and per-tenant quotas |
| Service | Business-aware limits, priority shedding |
| Outbound to dependency | Staying under vendor limits |

## Distributed design

- Central store (in-memory key-value) with atomic increment or scripted
  token-bucket updates; key TTL equals window.
- Latency: local in-process pre-check plus async sync to the central store
  for very high QPS (accept small overage), or sticky routing so one node owns
  a key.
- Multi-region: per-region budgets (split global limit) or async global
  reconciliation; exact global limits require coordination latency.
- Hot keys (one huge tenant): shard the counter, or give the tenant a
  dedicated limiter.

## Response semantics

HTTP 429 with `Retry-After`; rate limit headers (limit, remaining, reset);
distinguish quota exhaustion from overload (503 with backoff guidance).
Document limits publicly for APIs.

## Failure behavior

- Limiter store down: fail open for overload limits (protect availability)
  but with local fallback limits; fail closed for security-critical limits
  (login attempts).
- Clock skew across nodes: use store-side time or tolerate skew.
- Make limits configurable at runtime with safe rollout.

## Output must include

Purpose and keys, algorithm choice per limit, placement, state store and
sizing (keys x bytes), accuracy vs latency trade-off, multi-region approach,
failure mode decision, client-facing semantics, observability (throttled
requests by key, near-limit tenants).

## Related skills

`reliability-failure-design`, `dependency-integration`,
`security-privacy-design`, `key-value-store-design`, `edge-cdn-traffic`

## References

- [Stripe: Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters)
- [Handling Overload](https://sre.google/sre-book/handling-overload/)
- [Using load shedding to avoid overload](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/)
- [Netflix concurrency-limits](https://github.com/Netflix/concurrency-limits)
- [RFC 6585: 429 Too Many Requests](https://www.rfc-editor.org/rfc/rfc6585)
