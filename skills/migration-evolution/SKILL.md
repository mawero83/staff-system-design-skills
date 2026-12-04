---
name: migration-evolution
description: >-
  Plans migrations and long-range architecture evolution: current-to-target
  state roadmaps, strangler fig, branch by abstraction, parallel run and
  shadow traffic, dual writes with reconciliation, CDC-based data migration,
  online schema changes, cutover and rollback criteria, decommissioning, and
  reversible vs irreversible decisions. Use when moving from an old system to
  a new one, re-platforming, splitting a monolith, migrating databases or
  clouds, or planning multi-year architecture evolution.
---

# Migration and Long-Range Evolution

Most designs are migrations. The hard part is not the target architecture but
getting there safely while the old system keeps serving traffic.

Contract: `../staff-design-partner/contract.md`.

## Intake

- Current system: architecture, traffic, data size, owners, known debt
- Target state and why (the measurable benefit)
- Constraints: deadlines (contract end, hardware EOL), freeze periods, team
  capacity, budget
- Risk tolerance: acceptable downtime, data loss tolerance (usually zero)
- Consumers and integrations that must change, and who owns them

## Strategy options

| Strategy | When | Risk profile |
|----------|------|--------------|
| Strangler fig (route by feature/endpoint to new system) | Large systems with separable capabilities | Incremental, reversible per slice |
| Branch by abstraction | Replacing an internal component in place | Code-level, flag-controlled |
| Parallel run / shadow traffic | Correctness critical (pricing, ranking, payments) | Compare outputs before cutover |
| Dual write + backfill + verify | Datastore migrations | Needs reconciliation; prefer CDC over app dual-writes |
| CDC-based replication | Database to database or to new model | Low app impact; schema mapping work |
| Big bang | Small, simple, or forced | High risk; only with strong rehearsal |

## Phased plan template

| Phase | Goal | Exit criteria | Rollback |
|-------|------|---------------|----------|
| 0. Prepare | Observability on old system, baseline metrics, contracts documented | Baselines captured | n/a |
| 1. Build | New system behind flag, no traffic | Tests, load test at target | Delete |
| 2. Shadow | Mirror traffic or data, compare | Diff rate below threshold for N days | Stop mirroring |
| 3. Canary | Small % of real traffic or tenants | SLOs met, no correctness diffs | Flip flag back |
| 4. Ramp | 10% -> 50% -> 100% | SLOs and cost within targets at each step | Flip back (data sync must still allow it) |
| 5. Cutover | New system is primary | Old system read-only, reverse sync running | Reverse sync enables return |
| 6. Decommission | Remove old system | Zero traffic for N weeks, data archived | Restore from archive |

## Data migration rules

- Backfill + continuous sync (CDC) + verification (row counts, checksums,
  sampled deep compares) before any read switch.
- Switch reads before writes when possible; keep reverse sync until rollback
  window closes.
- Schema changes: expand -> migrate -> contract, each step deployable and
  reversible.
- Idempotent backfills that can restart from checkpoints; throttle to protect
  production.

## Long-range evolution

- Write down tenets that guide future decisions (e.g., "prefer managed
  services unless cost > 2x", "events are the integration contract").
- Identify one-way doors (data model, partition keys, public APIs, vendor
  lock-in) and spend design effort there.
- Plan for the next order of magnitude, not three.
- Track architecture fitness signals: deploy frequency, lead time, incident
  rate, unit cost, coupling (cross-team changes per feature).

## Output must include

Current vs target state, strategy choice and why, phased plan with exit and
rollback criteria, data migration and verification design, consumer
migration plan, risks and freeze windows, decommission plan, long-range
tenets and one-way doors.

## Red flags

- No rollback after cutover because data only flows forward.
- App-level dual writes without reconciliation.
- Migration with no decommission date (two systems forever).
- Success measured by "migrated" rather than by the original goal.

## Related skills

`data-consistency-transactions`, `database-scaling`, `design-doc-authoring`,
`reliability-failure-design`, `cost-architecture`

## References

- [Strangler Fig Application (Martin Fowler)](https://martinfowler.com/bliki/StranglerFigApplication.html)
- [Branch By Abstraction (Martin Fowler)](https://martinfowler.com/bliki/BranchByAbstraction.html)
- [Ensuring rollback safety during deployments](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/)
- [Azure: Strangler Fig pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/strangler-fig)
- [Netflix Technology Blog (migration case studies)](https://netflixtechblog.com/)
