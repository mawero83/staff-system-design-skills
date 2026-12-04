---
name: cost-architecture
description: >-
  Models and optimizes the cost of a system design: unit economics (cost per
  request, user, GB, tenant), cost drivers by layer (compute, storage, data
  transfer, managed services, telemetry), pricing models (on-demand,
  committed, spot), build vs buy, cost of operations and engineering time,
  and cost guardrails. Use when estimating what a design will cost, comparing
  alternatives on cost, reducing cloud spend, or reviewing cost risks.
---

# Cost Architecture

Cost is a non-functional requirement. A Staff design states expected cost,
its drivers, how it scales with load, and the levers to change it.

Contract: `../staff-design-partner/contract.md`.

## Intake

- Current spend by service/layer (if any) and growth trend
- Business unit metric: per request, order, user, tenant, GB processed
- Budget or target unit cost; margin constraints
- Commitments in place (reservations, savings plans, enterprise discounts)
- Team cost and capacity (people are often the largest cost)

## Cost model template

| Component | Driver | Quantity (now / 10x) | Unit price (label source) | Monthly (now / 10x) |
|-----------|--------|----------------------|---------------------------|---------------------|
| Compute | vCPU-hours, memory-GB-hours | | | |
| Storage | GB-month by tier, IOPS/throughput | | | |
| Data transfer | Internet egress, cross-AZ, cross-region, NAT processing | | | |
| Managed services | Requests, shards, capacity units | | | |
| CDN | GB egress, requests | | | |
| Telemetry | Metric series, log GB, spans | | | |
| Licenses / vendors | Seats, usage | | | |
| People | Build engineer-months, ongoing ops FTE | | | |

Use ranges and label prices as `LIST PRICE (region, date)`, `CONTRACT`, or
`ASSUMED`. Never present invented precision.

## Hidden cost drivers (check every design)

- Cross-AZ traffic between services, replicas, brokers, and consumers.
- NAT gateway data processing for traffic to managed services (use private
  endpoints).
- Internet egress and inter-region replication.
- Log ingestion and indexing; high-cardinality metrics; 100% trace retention.
- Idle capacity from over-provisioned minimums and unsized requests.
- Small-object request costs on object storage; per-request pricing on
  serverless and managed queues at high volume.
- Data retained forever without lifecycle policies.

## Levers

| Lever | Typical effect | Trade-off |
|-------|---------------|-----------|
| Right-sizing and autoscaling | Remove idle | Requires good metrics |
| Committed use / reservations | Large discount on baseline | Lock-in, forecasting risk |
| Spot / preemptible | Large discount | Interruptions; needs fault tolerance |
| Arm-based instances | Better price/performance for many workloads | Build/compat work |
| Caching / CDN | Fewer backend calls, less egress | Staleness, complexity |
| Storage tiering and lifecycle | Cheaper cold data | Retrieval latency and fees |
| Zone-aware routing | Less cross-AZ transfer | Uneven load risk |
| Batching and compression | Fewer requests and bytes | Latency |
| Telemetry sampling and retention tiers | Large savings | Less detail |
| Managed vs self-run | Lower ops headcount vs higher unit price | Lock-in, control |

## Build vs buy

Compare total cost of ownership over 3 years: infra + licenses + engineers to
build + engineers to operate + opportunity cost + risk. Buy commodity; build
what differentiates or where vendors cannot meet requirements.

## Output must include

Cost model table now and at 10x, unit cost, top 3 drivers, cost comparison of
alternatives, chosen levers, guardrails (budgets, anomaly alerts, tagging
and chargeback), assumptions labeled.

## Red flags

- No cost estimate in a design review.
- Cost linear or superlinear in users with no plan.
- Cross-AZ chatty microservices with heavy payloads.
- "Serverless is cheaper" or "Kubernetes is cheaper" without a model.

## Related skills

`capacity-estimation`, `compute-autoscaling`, `edge-cdn-traffic`,
`observability-platform-design`, `migration-evolution`

## References

- [FinOps Framework](https://www.finops.org/framework/)
- [AWS Well-Architected Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)
- [Google Cloud Architecture Framework: cost optimization](https://cloud.google.com/architecture/framework/cost-optimization)
- [Azure Well-Architected: cost optimization](https://learn.microsoft.com/en-us/azure/well-architected/cost-optimization/)
