---
name: data-consistency-transactions
description: >-
  Designs data correctness across services and stores: consistency models,
  isolation levels and anomalies, CAP and PACELC trade-offs, idempotency,
  transactional outbox and CDC, sagas and compensations, two-phase commit,
  event sourcing, conflict resolution, and reconciliation. Use when data must
  stay correct across services, when "eventual consistency" needs to be made
  precise, or when designing transactions, dual writes, or event-driven flows.
---

# Data Consistency and Transactions

Availability problems page you. Consistency problems quietly corrupt data and
surface weeks later in finance or support. Make guarantees explicit per entity
and per operation.

Contract: `../staff-design-partner/contract.md`.

## Intake

- Which entities and invariants matter (balances never negative, one seat per
  booking, unique usernames)?
- Which operations span multiple entities, services, or stores?
- Tolerated staleness per read path; read-your-writes needs?
- Cost of an anomaly (money, legal, UX annoyance)?
- Multi-region writes? Offline clients?

## Vocabulary to make precise

| Model | Guarantee | Typical cost |
|-------|-----------|--------------|
| Linearizable | Single up-to-date copy semantics | Coordination latency, availability during partitions |
| Serializable (isolation) | Transactions appear in some serial order | Throughput, aborts |
| Snapshot isolation | Consistent snapshot; write skew possible | Lower than serializable |
| Read committed | No dirty reads; non-repeatable reads possible | Default in many RDBMS |
| Causal | Respects cause-effect ordering | Metadata tracking |
| Read-your-writes / monotonic reads | Session guarantees | Session routing or tokens |
| Eventual | Converges if writes stop | Requires conflict handling and bounded staleness to be useful |

PACELC: under partition choose availability or consistency; else choose
latency or consistency. Prefer stating concrete behavior over CP/AP labels.

## Patterns

| Problem | Pattern | Notes |
|---------|---------|-------|
| DB write + publish event | Transactional outbox or CDC | Never dual-write to DB and broker without one of these |
| Multi-service business transaction | Saga (orchestrated or choreographed) with compensations | Design compensations as business operations; some steps are not reversible (emails, payouts) |
| Atomic multi-resource commit | 2PC / distributed transactions | Blocking coordinator; acceptable within one database system that supports it |
| Retries causing duplicates | Idempotency keys, dedupe tables, conditional writes | Store request hash with key; return original result |
| Concurrent updates | Optimistic concurrency (version/ETag), conditional writes, row locks for hot contention | Choose based on contention level |
| Uniqueness across shards | Reservation table keyed by unique value, or a consensus-backed store | |
| Audit and rebuild | Event sourcing with snapshots | Schema evolution of events is the hard part |
| Multi-writer conflicts | LWW (loses data), vector clocks, CRDTs, app-level merge | Choose per data type |
| Silent drift | Reconciliation jobs comparing sources of truth | Required for money and inventory |

## Workflow

1. List invariants and the operations that can violate them.
2. Assign a consistency requirement to each read and write path.
3. Draw transaction boundaries; keep invariants inside one boundary where possible.
4. For cross-boundary flows, choose outbox/saga/2PC and define failure handling
   at every step (crash after step N).
5. Define idempotency for every mutating API and consumer.
6. Add reconciliation and alerts for invariant violations.
7. Test: fault injection, concurrency tests, history checkers where feasible.

## Output must include

Invariant table, consistency per path, transaction boundaries, chosen patterns
with step-by-step failure analysis, idempotency design, reconciliation plan,
known anomalies accepted and why.

## Red flags

- "Exactly once" without a dedupe mechanism.
- Write to DB then publish to broker in application code without outbox.
- Saga without compensations or without handling compensation failure.
- LWW on data where lost updates matter.
- Relying on wall-clock timestamps across machines for ordering.

## Related skills

`database-scaling`, `distributed-message-queue`, `payments-ledger-design`,
`dependency-integration`, `distributed-id-generation`

## References

- [Designing Data-Intensive Applications](https://dataintensive.net/)
- [Please stop calling databases CP or AP](https://martin.kleppmann.com/2015/05/11/please-stop-calling-databases-cp-or-ap.html)
- [Transactional outbox (microservices.io)](https://microservices.io/patterns/data/transactional-outbox.html)
- [Saga pattern (microservices.io)](https://microservices.io/patterns/data/saga.html)
- [Event Sourcing (Martin Fowler)](https://martinfowler.com/eaaDev/EventSourcing.html)
- [Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
- [Jepsen analyses](https://jepsen.io/analyses)
- [Spanner](https://www.usenix.org/conference/osdi12/technical-sessions/presentation/corbett)
