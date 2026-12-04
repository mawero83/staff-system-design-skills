---
name: capacity-estimation
description: >-
  Performs back-of-the-envelope and capacity planning math for system designs:
  QPS (average and peak), storage growth, bandwidth, cache working set, fan-out,
  instance counts, partition counts, and rough cost, with assumptions labeled.
  Use when sizing a system, validating whether a design fits, planning for
  peak or seasonal load, or when numbers are missing from a design discussion.
---

# Capacity Estimation

Numbers decide architecture. Estimate before drawing, re-estimate when
requirements change. Show math and units; label inputs `MEASURED`, `GIVEN`, or
`ASSUMED`.

Worked tables: [worksheet.md](worksheet.md).

## Inputs to ask for

- DAU (or MAU and DAU/MAU ratio), actions per user per day by type
- Read/write ratio per action, payload sizes
- Peak-to-average ratio (diurnal, weekly, seasonal events, launches)
- Retention period, replication factor, index overhead
- Latency target and per-request service time (if known)
- Geographic distribution

If unknown, propose defaults and label them: peak = 3-5x average for consumer
diurnal traffic; up to 10-20x for flash events or sales.

## Core formulas

```
avg QPS          = daily requests / 86,400   (~ daily / 100k for quick math)
peak QPS         = avg QPS x peak factor
storage / day    = writes/day x bytes/write
storage total    = storage/day x retention days x replication x (1 + index overhead)
bandwidth        = QPS x payload bytes  (ingress and egress separately)
concurrency      = QPS x latency (seconds)            (Little's Law)
instances        = peak QPS / (per-instance sustainable QPS x target utilization)
cache size       = hot fraction x object count x object size x overhead
partitions       = max(throughput / per-partition limit, storage / per-partition limit)
```

Target utilization for headroom: 50-70% at peak for stateless services so you
survive losing one AZ (N+1 or N+2) and absorb bursts while autoscaling reacts.

## Handy constants

| Quantity | Value |
|----------|-------|
| Seconds per day | 86,400 (~10^5) |
| Seconds per month | ~2.6 x 10^6 |
| 1 M requests/day | ~12 QPS avg |
| 100 M requests/day | ~1,160 QPS avg |
| 1 B requests/day | ~11,600 QPS avg |
| 1 KB x 1 M | 1 GB |
| 1 Gbps | ~125 MB/s |

Latency orders of magnitude (see the latency numbers gist): memory reference
~100 ns; SSD random read ~16-100 us; same-AZ round trip ~0.5 ms; cross-region
round trip 30-150+ ms; disk seek ~2-10 ms.

## Availability math

```
serial dependencies:   A = A1 x A2 x ... x An
parallel redundancy:   A = 1 - (1 - A1)(1 - A2)...
downtime per month:    99.9% ~ 43.8 min, 99.95% ~ 21.9 min, 99.99% ~ 4.4 min
```

A service with five 99.9% hard dependencies cannot honestly promise 99.9%.

## Workflow

1. List user actions and map each to backend requests (include fan-out).
2. Compute avg and peak QPS per path; split reads and writes.
3. Compute storage per entity type over retention, with replication and indexes.
4. Compute egress bandwidth; identify what can move to a CDN.
5. Compute concurrency and instance counts at target utilization.
6. Compute cache working set and expected hit rate impact on backend QPS.
7. Derive partition/shard counts from per-partition limits.
8. Rough monthly cost (`cost-architecture`).
9. State the bottleneck and the order of magnitude where the design changes.

## Output format

```markdown
| Metric | Formula | Value | Label |
|--------|---------|-------|-------|
| Peak read QPS | 200M reads/day / 86,400 x 4 | ~9,300 | ASSUMED peak 4x |
```

Follow with: bottleneck, headroom, and "design changes at ~Nx because ...".

## Red flags

- Average-only sizing; ignoring retries and fan-out amplification.
- Forgetting replication, indexes, backups, and logs in storage.
- Instances sized to 100% utilization.
- Precision beyond the precision of inputs.

## Related skills

`system-design-framework`, `scale-zero-to-millions`, `cost-architecture`,
`database-scaling`, `caching-strategies`

## References

- [Latency numbers every programmer should know](https://gist.github.com/jboner/2841832)
- [Non-Abstract Large System Design](https://sre.google/workbook/non-abstract-design/)
- [SRE Book: Software Engineering in SRE (capacity planning context)](https://sre.google/sre-book/software-engineering-in-sre/)
