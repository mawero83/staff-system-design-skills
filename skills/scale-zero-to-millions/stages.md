# Scaling stages playbook

Indicative stages. Move to the next stage when measurements show the current
one approaching its limit, not by calendar. Thresholds are rough and depend
heavily on workload; replace with measured numbers.

| Stage | Rough scale | Architecture | Trigger to move on |
|-------|-------------|--------------|--------------------|
| 0. Single box | Prototype, < ~100 QPS | App + DB on one host or one managed instance each | Need for availability, deploys without downtime |
| 1. Split tiers | Hundreds of QPS | Managed DB separate from stateless app; app behind LB; 2+ instances across AZs | DB CPU/IO pressure, static asset egress |
| 2. Edge and cache | ~1k QPS | CDN for static/media; distributed cache for hot reads; connection pooling | Read load on primary; global latency |
| 3. Read scaling | Several k QPS | Read replicas with consistency-aware routing; autoscaling app tier; async queue for non-critical work | Write ceiling on primary; queue-worthy workloads |
| 4. Decompose by need | 10k+ QPS | Split services along team and scaling boundaries; event-driven integration (outbox, CDC); purpose-built stores (search, analytics) | Single-primary write limits, dataset size |
| 5. Partition data | High write volume / large datasets | Sharding or distributed SQL / wide-column stores; cell-based architecture for blast radius | Regional failure tolerance, global latency |
| 6. Multi-region | Global, high availability | Active-passive or active-active regions; data replication strategy per entity; global traffic management | Continued growth: cells per region, capacity automation |

## Per-stage checklist

- Stateless app tier confirmed (no local session or file state).
- At least N+1 capacity per AZ at peak; tested AZ loss.
- Timeouts and retry budgets on every dependency call.
- Dashboards and alerts for the next expected bottleneck.
- Load test at 2x target before each launch or seasonal peak.
- Cost per unit (request, user, GB) tracked across stages.

## Cells (stage 5+)

A cell is a full, independent copy of the stack serving a subset of
customers. Benefits: bounded blast radius, predictable scaling unit, easier
capacity testing. Costs: routing layer, cross-cell operations, uneven tenant
sizes. Combine with shuffle sharding for noisy-neighbor isolation.
