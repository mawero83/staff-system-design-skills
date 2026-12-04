# Whole-design checklist

A product does not live in a vacuum. Every design in this pack must cover
**how the system works**, **how it fails**, **how anyone knows**, and **who
owns the page**. Use this checklist before declaring a design complete.
Items that truly do not apply must be marked `N/A` with one-line reason — not
silently skipped.

Deep telemetry guidance: `../observability-platform-design/telemetry-signals.md`.
Alerting and paging: `../observability-platform-design/alerting.md`.

## A. Problem and boundaries

- [ ] Problem, users, and critical journeys stated
- [ ] Current state -> desired state with measurable success criteria
- [ ] Goals and non-goals explicit
- [ ] Constraints: platform, budget, compliance, team, deadline
- [ ] Decision owner named

## B. Numbers

- [ ] Peak and average traffic (not average alone)
- [ ] Data size, growth, retention
- [ ] Latency / availability / durability targets with numbers
- [ ] Capacity math shown (or labeled `ASSUMED`)

## C. Architecture (internals)

- [ ] High-level components and data flow (read path and write path)
- [ ] Stateless vs stateful parts identified; where state lives
- [ ] Data model, keys, partitioning / sharding approach
- [ ] Caching: what, where, TTL, invalidation
- [ ] Async boundaries (queues, jobs) if any
- [ ] Low-level detail for the 2–4 riskiest parts

## D. Externals and dependencies (overlay of the critical path)

- [ ] Upstream callers and contracts (API/events, versioning, SLOs)
- [ ] Downstream internal dependencies with timeouts, retries, breakers
- [ ] Third-party / external dependencies: quotas, failover, degraded mode
- [ ] Edge / underlay: DNS, CDN, load balancer, TLS, network path to users
- [ ] Platform underlay: compute (K8s/VMs), storage, messaging, secrets, IAM

## E. Supportability — observability (mandatory)

A design without a telemetry plan is incomplete. Cover all three pillars plus
correlation; say what is sampled, retained, and owned.

### Metrics (always)

- [ ] **Resource metrics:** CPU, memory, disk, network (USE / saturation)
- [ ] **Service / RED metrics:** request rate, error rate, latency distribution
      (p50/p95/p99), in-flight / saturation for each critical endpoint or job
- [ ] **Dependency metrics:** client-side latency/errors per dependency, pool
      utilization, queue lag, cache hit ratio, replica lag
- [ ] **Business / product metrics:** outcomes users feel (orders completed,
      messages delivered, signups succeeded, checkout conversion) — not only
      infra health
- [ ] Cardinality plan: no unbounded IDs in metric labels

### Traces (default for request-driven software)

- [ ] Distributed tracing across the critical path (OpenTelemetry preferred)
- [ ] Context propagation across services, queues, and async workers
- [ ] Tail sampling or keep-errors-and-slow policy for useful traces
- [ ] Trace IDs available to operators during incidents

### Logs (structured, correlated)

- [ ] Structured logs (JSON) with stable keys; severity levels defined
- [ ] **Every log line that describes a request includes `trace_id` / `span_id`**
      when a trace exists ("trace then log" — see telemetry-signals.md)
- [ ] What is logged vs not (PII redaction, secrets never logged)
- [ ] Retention tiers and volume/cost estimate

### Correlation and UX of debug

- [ ] Shared resource attributes: service, version, region, cluster, env
- [ ] Exemplars or links from metrics/alerts -> traces -> logs
- [ ] Dashboards: golden signals + journey/business view + dependency view

## F. Supportability — ownership and paging (mandatory)

Observability without an owner is noise. Paging without ownership is chaos.

- [ ] **Service / system owner** (team) named
- [ ] **On-call rotation** or escalation path named (or `MISSING` with plan)
- [ ] **SLIs and SLOs** for critical journeys (not only host uptime)
- [ ] **Alerts:** what pages (symptoms / SLO burn), what tickets, what is
      dashboard-only — see alerting.md
- [ ] Every page has a **runbook** link and an actionable next step
- [ ] **Escalation** if primary on-call does not ack (timebound)
- [ ] Meta-check: who gets paged if monitoring itself is down?

## G. Reliability and safety

- [ ] Failure mode table for critical components and dependencies
- [ ] Overload / load shedding / rate limits
- [ ] Degradation modes (what the user sees when X is down)
- [ ] Data durability: backups, RPO/RTO, restore tested or planned
- [ ] Deploy and rollback safety

## H. Security and privacy

- [ ] Trust boundaries and data classification
- [ ] Authn/z model; secrets handling
- [ ] Audit needs for admin and sensitive data access

## I. Cost and evolution

- [ ] Cost drivers and rough ranges (infra + telemetry + people)
- [ ] Scale path: what breaks at 10x / 100x
- [ ] Rollout / migration phases with rollback
- [ ] Long-range: what this enables or blocks

## J. Completeness gate (fail closed)

Before finishing, confirm:

| Gate | Pass? |
|------|-------|
| Can an on-call engineer detect user pain within minutes? | |
| Can they jump from alert -> dashboard -> trace -> logs? | |
| Is there a named owner who will be paged? | |
| Are business/journey metrics present, not only CPU? | |
| Are external dependencies on the critical path observable and timed out? | |
| Is the underlay (DNS/CDN/LB/K8s/DB) covered enough to localize failures? | |

If any gate is No, the design is not done — add the missing section or mark
`MISSING` with owner and due date.
