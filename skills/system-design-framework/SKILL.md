---
name: system-design-framework
description: >-
  Provides a repeatable, time-boxed framework for any system design problem:
  scope and requirements, estimates, API and data model, high-level design,
  deep dives, bottlenecks, and wrap-up with trade-offs and evolution. Use when
  structuring a design discussion, whiteboard session, design review, or
  interview, or when a design conversation is wandering without structure.
---

# System Design Framework

A structured path from an ambiguous prompt to a defensible design. Works for a
45-minute whiteboard or a multi-week design effort; only the depth changes.

Follow `../staff-design-partner/contract.md` for intake rules and output
sections.

## The seven steps

| Step | Goal | Time (45 min session) | Exit criteria |
|------|------|------|---------------|
| 1. Scope | Clarify the problem and the users | 5-8 min | Functional reqs, non-goals, top 2-3 NFRs with numbers |
| 2. Estimate | Size the problem | 3-5 min | Peak QPS (read/write), storage/yr, bandwidth, fan-out |
| 3. Interfaces | Define the contract | 3-5 min | Core APIs or events, request/response, idempotency |
| 4. Data model | Decide what is stored and how it is accessed | 3-5 min | Entities, access patterns, store choice with reason |
| 5. High-level design | Components and data flow | 8-10 min | Diagram covering the critical path for reads and writes |
| 6. Deep dives | Resolve the hardest 2-3 problems | 10-15 min | Each with options, choice, and failure handling |
| 7. Wrap-up | Bottlenecks, trade-offs, evolution | 3-5 min | What breaks at 10x, what you would do next, open risks |

## Step 1: Scope (ask, don't assume)

- Who are the users and what are the critical journeys?
- Which features are in scope? Which are explicitly out?
- Scale: DAU/MAU, requests per user per day, data per user, growth.
- Read/write ratio, latency targets (p50/p99), availability target.
- Consistency needs per data type (money vs likes vs feeds).
- Geography, compliance, existing systems to integrate with.

Write the agreed scope back in 3-6 bullets before moving on.

## Step 2: Estimate

Use `capacity-estimation`. Minimum: peak QPS split by read/write, storage for
1-3 years including replication, egress bandwidth, cache working set.

## Step 3: Interfaces

- Resource-oriented APIs (see Google API Design Guide) or event contracts.
- Pagination (cursor over offset), idempotency keys on mutating calls,
  versioning strategy, error model, rate limits.
- Identify synchronous vs asynchronous boundaries.

## Step 4: Data model

- List access patterns first, then choose the store (`database-scaling`).
- Primary key and partition key choice; secondary indexes and their cost.
- Hot partitions, large rows/items, retention and TTL.

## Step 5: High-level design

Draw the critical path: client -> edge (DNS/CDN/LB) -> services -> cache ->
datastore -> async pipeline. Annotate each arrow with protocol and expected
QPS. Mark failure domains (AZ, region) and stateful vs stateless components.

## Step 6: Deep dives (pick by risk)

Typical candidates: hot keys and partitioning, consistency and transactions,
fan-out strategy, cache invalidation, ordering and deduplication in queues,
multi-region writes, rate limiting, search/indexing, media pipelines.

For each: options -> trade-offs -> choice -> failure handling -> how you would
observe it.

## Step 7: Wrap-up

- Bottleneck at 10x and 100x and the mitigation.
- Single points of failure and how they are removed or accepted.
- **Supportability (mandatory):** metrics (resource + service + business),
  traces, structured logs with `trace_id`, SLOs, who is paged, runbooks,
  owning team. Run `../staff-design-partner/whole-design-checklist.md`.
- Rollout plan; next iteration and long-range evolution.

## Signals of Staff-level execution

- Drives the conversation; checks in at transitions.
- Quantifies before choosing; revisits choices when numbers change.
- Names trade-offs unprompted and ties them to requirements.
- Handles failure and operations as first-class, not an afterthought.
- Knows when to stop going deeper and summarize.

## Red flags

- Starting with technology names instead of requirements.
- Unbounded scope ("and it also does X, Y, Z").
- Deep-diving into a low-risk area while the critical path is unresolved.
- No numbers anywhere.

## Related skills

`staff-design-partner`, `capacity-estimation`, `design-doc-authoring`,
`system-design-mock-interview`, `database-scaling`, `caching-strategies`

## References

- [Non-Abstract Large System Design](https://sre.google/workbook/non-abstract-design/)
- [Google API Design Guide](https://cloud.google.com/apis/design)
- [Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/)
