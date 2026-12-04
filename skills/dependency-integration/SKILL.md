---
name: dependency-integration
description: >-
  Designs integration with internal services and external third-party
  dependencies: sync vs async boundaries, API contracts and versioning,
  timeouts and deadline propagation, retries with backoff, jitter and budgets,
  circuit breakers, bulkheads, rate limits and quotas, idempotency, fallbacks
  and degraded modes, and vendor risk. Use when a design calls other services
  or vendors, when defining service contracts, or when hardening a critical
  path against dependency failures.
---

# Dependency Integration

Most outages are dependency outages amplified by the caller. A Staff design
makes each dependency's failure behavior a decision, not an accident.

Contract: `../staff-design-partner/contract.md`.

## Intake

- Dependency inventory on the critical path: owner, protocol, SLO, rate
  limits, quotas, pricing, data sensitivity, historical reliability
- Call pattern: per request, fan-out count, payload size, latency profile
- Is the operation idempotent? Is it a read or a side effect?
- Business tolerance: can the user journey proceed without it?

## Dependency table (required output)

| Dependency | Critical? | Sync/async | Timeout | Retries (budget) | Idempotency | Breaker | Fallback / degraded mode | Rate limit | Owner/SLO |
|------------|-----------|-----------|---------|------------------|-------------|---------|--------------------------|------------|-----------|

## Design rules

1. **Budget latency top-down.** End-to-end deadline -> per-hop timeouts.
   Propagate deadlines (gRPC deadlines or a header) so downstream stops work
   the caller abandoned.
2. **Retry carefully.** Only idempotent or idempotency-keyed operations.
   Exponential backoff with full jitter. One retrying layer. Retry budget
   (e.g., retries <= 10% of calls) so retries cannot multiply load during an
   outage. Honor `Retry-After`.
3. **Hedge selectively.** Hedged requests cut tail latency for idempotent reads
   (send a second request after p95), with a cap on extra load.
4. **Isolate.** Bulkheads (separate pools per dependency), circuit breakers
   with half-open probing, adaptive concurrency limits.
5. **Go async** when the user does not need the result now: queue the work,
   return accepted, notify on completion.
6. **Degrade on purpose.** Choose per dependency: serve stale, hide the
   feature, queue for later, fail closed (security, payments), or fail open
   (non-critical personalization). Test the degraded path regularly; untested
   fallbacks fail when needed.
7. **Contract discipline.** Versioned APIs or schemas, backward-compatible
   changes only (additive fields), consumer-driven contract tests, deprecation
   windows, explicit error model.
8. **Third parties.** Adapter layer, client-side rate limiting below the
   vendor limit, idempotency keys on side effects, webhooks verified and
   deduplicated, reconciliation against vendor reports, exit plan.

## Failure analysis per dependency

Slow (most dangerous: holds threads and connections) -> timeouts, breakers.
Down -> fallback or fail fast. Wrong data -> validation and anomaly checks.
Throttling -> client-side limits, backoff, queue. Partial outage (one region
or shard) -> outlier detection and ejection.

## Output must include

Dependency table, latency budget breakdown, retry and timeout policy,
degraded-mode matrix per user journey, contract and versioning policy, vendor
risk notes.

## Red flags

- Default client timeouts (often infinite or very long).
- Retries at client, gateway, service, and SDK simultaneously.
- Synchronous chain of 5+ services on the user path.
- Fallback that calls a different dependency nobody load-tested.

## Related skills

`reliability-failure-design`, `distributed-message-queue`,
`rate-limiter-design`, `data-consistency-transactions`, `scale-zero-to-millions`

## References

- [Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [Avoiding fallback in distributed systems](https://aws.amazon.com/builders-library/avoiding-fallback-in-distributed-systems/)
- [Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
- [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/)
- [Netflix concurrency-limits](https://github.com/Netflix/concurrency-limits)
- [Azure: Circuit Breaker pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker)
- [Azure: Bulkhead pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead)
- [Stripe: Idempotency](https://stripe.com/blog/idempotency)
