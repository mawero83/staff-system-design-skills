---
name: reliability-failure-design
description: >-
  Designs for failure: failure domains (host, AZ, region, dependency, deploy,
  data), redundancy and static stability, overload protection and load
  shedding, cascading failure prevention, graceful degradation, cell-based
  architecture and shuffle sharding, disaster recovery with RPO/RTO,
  multi-region patterns, deployment safety, and failure mode analysis. Use
  when setting availability targets, reviewing resilience, designing DR or
  multi-region, or hardening a system against outages.
---

# Reliability and Failure Design

Everything fails. The design question is: which failures are absorbed
invisibly, which degrade gracefully, which are accepted, and how quickly each
is detected and recovered.

Contract: `../staff-design-partner/contract.md`.

## Intake

- SLO targets per critical journey; current measured availability
- Failure history: top incidents and their causes
- Blast radius tolerance: per customer, per region, global
- RPO/RTO per data class; regulatory DR requirements
- Deployment frequency and rollback capability
- Budget for redundancy (multi-AZ is cheap; multi-region active-active is not)

## Failure domain analysis

| Domain | Typical failures | Design response |
|--------|-----------------|-----------------|
| Process/host | Crash, OOM, disk full, bad hardware | Redundant instances, health checks, auto-replace |
| AZ | Power, network, partial impairment (gray failure) | Spread across 3 AZs, N+1 per AZ, static stability, zonal isolation |
| Region | Regional service outage, control plane issues | Multi-region standby or active-active per RTO |
| Dependency | Slow, down, throttling, wrong data | Timeouts, breakers, fallbacks (see `dependency-integration`) |
| Change | Bad deploy, bad config, bad feature flag, schema change | Progressive rollout, automated rollback, config validation |
| Data | Corruption, accidental deletion, bad migration | Backups, PITR, delayed replicas, immutable logs, verification |
| Load | Spikes, retry storms, abusive clients | Rate limiting, load shedding, autoscaling, admission control |
| Human/process | Wrong command, expired certs, quota limits | Guardrails, automation, expiry monitoring, quota alarms |

## Core patterns

- **Static stability:** survive the loss of an AZ without needing to launch
  new capacity or call control planes during the event.
- **Overload protection:** server-side load shedding by priority, adaptive
  concurrency limits, queue length bounds, deadline-aware dropping of
  requests already timed out by the client.
- **Prevent cascades:** retry budgets, circuit breakers, bulkheads, avoid
  synchronous chains, cap fan-out, jittered backoff.
- **Graceful degradation:** define degraded modes per journey (read-only mode,
  cached results, feature hiding) and test them.
- **Cells and shuffle sharding:** partition customers into independent cells;
  shuffle sharding assigns each customer a random subset of workers so one
  bad customer affects few others.
- **Constant work:** systems that do the same work regardless of load or
  failure state (e.g., push full config periodically) avoid bimodal behavior.
- **Deployment safety:** one-box/canary -> one AZ -> one region -> global, with
  bake times and automated rollback on SLO signals; rollback-safe changes
  (two-phase schema and protocol changes).

## Multi-region options

| Pattern | RTO | RPO | Cost | Complexity |
|---------|-----|-----|------|-----------|
| Backup and restore to another region | Hours | Hours (backup interval) | Low | Low |
| Pilot light (data replicated, minimal compute) | 10s of minutes | Seconds-minutes | Medium | Medium |
| Warm standby (scaled-down full stack) | Minutes | Seconds-minutes | Medium-high | Medium |
| Active-active | Seconds-minutes | ~0 to seconds (depends on data model) | High | High (conflicts, routing, data consistency) |

Failover is only real if exercised. Schedule regional evacuation drills.

## Failure mode table (required output)

| Component | Failure | Detection (signal, time) | User impact | Mitigation | Recovery | Tested? |
|-----------|---------|--------------------------|-------------|------------|----------|---------|

## Output must include

SLOs and error budget policy, failure domain map, failure mode table,
overload strategy, degradation matrix, DR pattern with RPO/RTO and drill
plan, deployment safety pipeline, availability math for serial dependencies.

## Red flags

- Availability target higher than the product of hard dependencies allows.
- Failover runbooks that have never been executed.
- Health checks that remove all instances when a shared dependency fails.
- Global config or feature flag push with no staged rollout.
- "Multi-region" where the database is single-region with no tested promotion.

## Related skills

`dependency-integration`, `observability-platform-design`,
`rate-limiter-design`, `compute-autoscaling`, `database-scaling`,
`migration-evolution`

## References

- [Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
- [Handling Overload](https://sre.google/sre-book/handling-overload/)
- [Using load shedding to avoid overload](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/)
- [Static stability using Availability Zones](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/)
- [Workload isolation using shuffle-sharding](https://aws.amazon.com/builders-library/workload-isolation-using-shuffle-sharding/)
- [Ensuring rollback safety during deployments](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/)
- [AWS Well-Architected Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [Building Secure and Reliable Systems](https://google.github.io/building-secure-and-reliable-systems/)
