---
name: compute-autoscaling
description: >-
  Designs the service compute layer: right-sizing CPU and memory, vertical vs
  horizontal scaling, platform choice (VMs, ECS on EC2 or Fargate, Kubernetes
  such as EKS/GKE/AKS, serverless), autoscaling signals and policies (target
  tracking, HPA, KEDA, Karpenter, predictive), topology across zones, and
  deployment safety. Use when sizing services, choosing a compute platform,
  tuning autoscaling, or preparing for traffic spikes.
---

# Compute and Autoscaling

Compute is cheap to add and expensive to waste. The goals: enough capacity to
meet SLOs through an AZ loss and a spike, scale fast enough, and not pay for
idle.

Contract: `../staff-design-partner/contract.md`. Platform comparison:
[platform-catalog.md](platform-catalog.md).

## Intake

- Workload type: request/response, streaming, batch, event-driven, GPU
- CPU-bound vs memory-bound vs I/O-bound; per-request service time
- Startup time (image pull + app init + warm-up)
- Traffic shape: diurnal, spiky, scheduled peaks, scale-to-zero desirable?
- Statefulness: local disk, sessions, long-lived connections
- Team skills and existing platform; compliance; budget
- Current utilization and cost (if migrating)

## Right-sizing

1. Load test one instance to find sustainable QPS at the target p99.
2. Identify the limiting resource (CPU, memory, connections, threads, network).
3. Size requests (Kubernetes) or task size (ECS) to measured usage plus
   headroom; set memory limit equal to request to avoid OOM surprises; be
   careful with CPU limits (CFS throttling increases tail latency).
4. Size pools: concurrency = QPS x latency; DB connections across the fleet
   must stay below database limits (use a pooler/proxy).
5. Re-measure after major releases.

## Autoscaling design

| Policy element | Guidance |
|----------------|----------|
| Signal | Choose the metric that saturates first: CPU, requests per target, concurrency, queue lag per worker, custom latency-safe metric |
| Target | 50-70% of sustainable capacity so one AZ loss plus burst fits |
| Min | Peak-safe for AZ loss if spin-up cannot beat the spike; never 1 for critical services |
| Max | Protect dependencies (DB connections, third-party limits) and budget |
| Scale-out | Fast (short evaluation, larger steps) |
| Scale-in | Slow (longer cooldown, stabilization window), drain connections |
| Warm-up | Exclude warming instances from metrics; readiness gates |
| Predictive / scheduled | Pre-scale for known peaks, launches, seasonal events |
| Two layers | Pod/task scaling AND node/cluster capacity scaling must both keep up |

**Time-to-capacity budget:** detection (metric period + evaluation) + node
provisioning + image pull + app start + warm-up. If this exceeds how fast
traffic ramps, you must over-provision or pre-scale.

## Topology

- Spread across at least 3 AZs where available; topology spread constraints
  (Kubernetes) or AZ-balanced placement (ECS/ASG).
- Static stability: keep enough capacity in surviving AZs without needing
  the control plane to launch new capacity during an AZ event.
- Separate node groups or capacity providers for critical vs batch work;
  priority classes and preemption policies.
- Spot/preemptible for fault-tolerant work with diversification across
  instance types; on-demand or reserved for the baseline of critical paths.
- Cells or shards of the fleet to bound blast radius at large scale.

## Deployment safety

Rolling or blue/green with surge capacity, canaries with automated rollback on
SLO burn, pod disruption budgets, readiness and liveness probes that do not
cascade dependency failures, graceful shutdown (stop accepting, drain,
finish in-flight).

## Failure modes

- Autoscaling on CPU for an I/O-bound service: never scales, latency explodes.
- Pods scale but nodes do not (pending pods) or vice versa.
- Scale-in kills in-flight work; no drain.
- Max replicas exceed DB connection capacity -> database falls over.
- Image pull or JIT warm-up longer than the spike.
- Thundering herd of new instances all cold at once.

## Output must include

Platform choice with rationale vs one alternative, instance/task sizing with
evidence, autoscaling policy per tier, time-to-capacity analysis, AZ-loss
capacity math, deploy strategy, cost at current and 10x (on-demand vs
committed vs spot mix).

## Related skills

`scale-zero-to-millions`, `capacity-estimation`, `cost-architecture`,
`reliability-failure-design`, `distributed-message-queue`

## References

- [Kubernetes Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [KEDA: event-driven autoscaling](https://keda.sh/docs/latest/concepts/)
- [Karpenter](https://karpenter.sh/docs/)
- [Amazon ECS service auto scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html)
- [Large-scale cluster management at Google with Borg](https://research.google/pubs/large-scale-cluster-management-at-google-with-borg/)
- [Static stability using Availability Zones](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/)
- [Netflix concurrency-limits](https://github.com/Netflix/concurrency-limits)
