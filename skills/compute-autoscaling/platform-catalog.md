# Compute platform catalog

General characteristics; verify current limits and pricing in provider docs.

| Platform | Strengths | Weaknesses | Scaling mechanics | Best fit |
|----------|-----------|------------|-------------------|----------|
| VMs + autoscaling groups | Full control, simple mental model, any workload | Slow scale-out (minutes), image management, patching | Target tracking / step policies on group size | Legacy apps, stateful or special hardware, small teams with simple needs |
| Amazon ECS on EC2 | Simple container orchestration, deep AWS integration, low control-plane overhead | AWS-only, smaller ecosystem than Kubernetes | Service auto scaling (tasks) + capacity providers / ASG (instances) | AWS shops wanting containers without Kubernetes complexity |
| Amazon ECS on Fargate | No nodes to manage, per-task billing, strong isolation | Higher unit cost, task size limits, slower start than warm nodes, limited host-level tuning | Service auto scaling only | Spiky or small services, teams avoiding node ops |
| Kubernetes (EKS / GKE / AKS) | Portable API, huge ecosystem (operators, mesh, KEDA), fine-grained scheduling | Operational complexity, upgrades, many moving parts, networking/IP planning | HPA/VPA for pods; KEDA for event sources; Cluster Autoscaler or Karpenter for nodes | Many services, platform team, multi-cloud or hybrid needs |
| Managed container services (Cloud Run, App Runner, Azure Container Apps) | Scale to zero, request-based scaling, minimal ops | Platform limits, less control, cold starts | Concurrency-based per-request scaling | Stateless HTTP services, internal tools, bursty APIs |
| Serverless functions (Lambda, Cloud Functions, Azure Functions) | Fast burst, pay per invocation, no servers | Cold starts, execution time limits, concurrency quotas, DB connection management, harder local testing | Per-invocation concurrency | Event glue, low/irregular traffic, async processing |

## Kubernetes scaling stack

| Layer | Tool | Signal |
|-------|------|--------|
| Pod count | HPA | CPU, memory, custom or external metrics |
| Pod count (event-driven) | KEDA | Queue depth, stream lag, cron, many scalers; scale to zero |
| Pod size | VPA | Historical usage (use recommendation mode with HPA on CPU to avoid conflicts) |
| Nodes | Cluster Autoscaler | Pending pods, node-group based |
| Nodes | Karpenter | Pending pods, provisions right-sized instances directly, consolidation |

## ECS scaling stack

| Layer | Mechanism |
|-------|-----------|
| Task count | Service auto scaling: target tracking (CPU, memory, ALB requests per target), step, scheduled |
| Instance capacity | Capacity providers with managed scaling on ASGs, or Fargate / Fargate Spot |

## Selection questions

1. How many services and teams? (few -> ECS or managed containers; many -> Kubernetes may pay off)
2. Is there a platform team to own the cluster lifecycle?
3. Portability or hybrid requirements?
4. Scale-to-zero or extreme burst needs?
5. Special hardware (GPU), long-running stateful workloads, or daemons?
6. Cost sensitivity at steady state vs operational cost of people?
