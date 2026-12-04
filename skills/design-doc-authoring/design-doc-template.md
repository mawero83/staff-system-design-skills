# <Title>: <one-line summary of the change>

| Field | Value |
|-------|-------|
| Status | Draft / In review / Approved / Superseded |
| Author(s) | |
| Decision owner | |
| Reviewers | |
| Review deadline | |
| Last updated | |

## TL;DR

- **Decision requested:**
- **Recommendation:**
- **Confidence:** HIGH / MEDIUM / LOW, because ...
- **Cost:** ~$X-$Y / month infra; Z engineer-months
- **Biggest risk:**

## 1. Context

Problem, who is affected, impact (users, revenue, toil, risk), why now.

## 2. Current state

Architecture summary, traffic and data numbers, SLO performance, incidents,
known limits. Evidence links. Mark `MISSING:` where data is absent.

## 3. Desired state and success criteria

Measurable outcomes (e.g., "p99 checkout latency < 300 ms at 3x current peak";
"zero data loss on AZ failure"; "infra cost per order -20%").

## 4. Goals and non-goals

**Goals:** outcomes this design must achieve.
**Non-goals:** explicitly out of scope (and why).

## 5. Requirements

| Type | Requirement | Target | Source |
|------|-------------|--------|--------|
| Functional | | | |
| Latency | | p50 / p99 | |
| Availability | | SLO | |
| Durability | | RPO / RTO | |
| Consistency | | | |
| Scale | | now / 12mo / 3yr | |
| Security/compliance | | | |

## 6. Estimates

QPS (avg/peak, read/write), storage growth, bandwidth, fan-out, instance and
partition counts. Show math; label inputs.

## 7. Proposed design (high level)

- Context diagram (system and its neighbors)
- Container diagram (services, stores, queues, edges)
- Critical read path and write path (sequence diagrams)
- Failure domains (AZ/region) and stateful vs stateless parts

## 8. Integration

| Interface | Type (sync API / event / batch) | Producer | Consumer | Contract / schema | SLO | Versioning |
|-----------|------|----------|----------|-------------------|-----|------------|

Idempotency, ordering, retries, timeouts, backpressure, and ownership for each.

## 9. Detailed design (low level)

- Data model: entities, keys, partitioning, indexes, retention
- Algorithms and state machines
- Concurrency control and consistency guarantees
- Caching: what, where, TTL, invalidation
- Configuration and feature flags

## 10. Alternatives considered

For each: summary, pros, cons, why not chosen. Include minimal change / do nothing.

| Criterion | Proposed | Alt A | Alt B | Minimal change |
|-----------|----------|-------|-------|----------------|
| Complexity | | | | |
| Infra cost | | | | |
| Latency | | | | |
| Consistency | | | | |
| Operability | | | | |
| Scalability ceiling | | | | |
| Delivery time | | | | |
| Risk | | | | |

## 11. Scalability

What breaks first at 10x and 100x; scale path; limits of managed services and
quotas.

## 12. Reliability and safety

Failure mode table (component, failure, detection, impact, mitigation),
overload and load shedding, retries and timeouts, degradation modes, DR
(RPO/RTO), data integrity checks, rollback.

## 13. Security and privacy

Authn/z, data classification, encryption, tenancy isolation, secrets, threat
model summary (STRIDE), audit, residency.

## 14. Cost

Infra cost ranges by component, top cost drivers, unit cost (per request /
user / GB), engineering and operational cost, cost guardrails.

## 15. Operability

SLIs/SLOs, alerts (symptom-based), dashboards, runbooks, on-call ownership,
capacity review cadence.

## 16. Rollout and migration

Phases, feature flags, shadow/dual-write/dual-read, canary, cutover criteria,
rollback at each phase, data backfill and verification, decommission plan.

## 17. Long-range evolution

What this enables or blocks in 2-3 years, known follow-ups, exit strategy.

## 18. Risks and open questions

| Item | Owner | Resolution plan | Due |
|------|-------|-----------------|-----|

## Appendix

Benchmarks, detailed calculations, glossary, references.
