# Design review rubric

Score each dimension 1-4. Anything at 1 is a likely BLOCKER; 2 is MAJOR.

| Dimension | 1 - Missing | 2 - Weak | 3 - Solid | 4 - Exemplary |
|-----------|-------------|----------|-----------|---------------|
| Problem framing | No problem statement | Vague impact | Quantified impact, clear goals/non-goals | Cost of delay, success metrics with owners |
| Requirements | None | Functional only | NFRs with numbers | NFRs traced to user journeys and SLOs |
| Estimates | None | Average only | Peak, storage, bandwidth | Sensitivity analysis, growth scenarios |
| Alternatives | Single option | Strawman alternative | Real alternatives compared | Minimal-change option, reversibility analysis |
| Data design | Hand-wave | Schema only | Access patterns, keys, indexes | Hot keys, evolution, deletion, backfills |
| Consistency | Unstated | "Eventually consistent" | Per-entity guarantees | Anomalies enumerated, tested (e.g., Jepsen-style) |
| Failure handling | Unstated | Happy-path retries | Timeouts, retries with backoff, degradation | Failure mode table, overload protection, static stability |
| Scalability | "Scales horizontally" | Bottleneck named | 10x path | 100x path with cost curve |
| Security/privacy | Unstated | Encryption mentioned | Authn/z, data classification | Threat model, tenancy isolation, audit |
| Cost | Unstated | Total only | Drivers and unit cost | Guardrails, cost-aware alternatives |
| Operability | Unstated | Logs mentioned | SLOs, alerts, dashboards | Runbooks, game days, ownership model |
| Observability | Missing | CPU-only or logs-only | Metrics + traces + correlated logs | Resource + service + business metrics; trace-then-log; sampling/cost plan |
| Ownership / paging | Nobody named | "Platform owns it" vaguely | Named team + on-call + runbooks | Escalation, alert quality, meta-monitoring |
| Rollout | Big bang | Phases without rollback | Phased, flagged, rollback | Shadow traffic, verification, decommission plan |
| Evolution | Unstated | Future work list | Extension points named | Exit strategy, 2-3 year roadmap fit |

**BLOCKER defaults:** no telemetry plan; no owner/on-call for a production
service; only host metrics with no journey/business SLI for user-facing paths.

## Fast heuristics

- Can I explain the write path and its failure handling in 60 seconds?
- What is the first thing to page someone, and is it a symptom users feel?
- Who gets that page, and is there a runbook?
- Can on-call go alert → dashboard → trace → logs for one bad request?
- Which decision here is hardest to reverse, and was it justified the most?
- What would a new engineer get wrong in six months?
