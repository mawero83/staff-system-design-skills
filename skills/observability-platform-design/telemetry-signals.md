# Metrics, logs, and traces — when and why

Use this when designing software or reviewing a design that "has monitoring"
without saying what that means. Prefer **OpenTelemetry** for instrumentation
and keep signals correlated.

**Default for request-driven systems:** instrument traces first on the
critical path, emit **structured logs that include the trace ID**, and expose
**metrics** for SLOs, capacity, and business outcomes. Do not choose only one
pillar.

## Quick decision guide

| Question you need answered | Prefer | Why |
|----------------------------|--------|-----|
| Is the service healthy right now? Are we burning the error budget? | Metrics (+ SLO alerts) | Cheap, fast, aggregatable; built for alerting |
| Where did this one slow / failed request spend time? | Traces | Causal chain across services and dependencies |
| What exact payload / error / actor happened on this request? | Logs (structured), linked by `trace_id` | High detail; expensive if used as the only signal |
| Why is this process CPU-hot in production? | Continuous profiles | Code-level hotspots |
| Did users complete checkout today vs yesterday? | Business / journey metrics | Infra green ≠ product working |

## Trace then log

1. **Create or continue a trace** for each inbound request (and for each
   meaningful async job derived from it).
2. **Propagate context** across HTTP/gRPC, queues (as metadata), and workers.
3. **Write logs with `trace_id` and `span_id`** so an on-call can open the
   trace and jump to every related log line — or open a log and jump to the
   trace.
4. Prefer logging **at span events or on errors / important state changes**,
   not a firehose of informational lines that duplicate span attributes.

If you only log without traces, cross-service incidents become grep archaeology.
If you only trace without logs, you lack payload-level and audit detail.
If you only metric, you know something is wrong but not which request or why.

## Metrics — layers you must cover

Metrics are not "CPU and memory." Design three layers:

### 1. Resource / infrastructure (underlay)

USE-style: utilization, saturation, errors for CPU, memory, disk, network,
node/pod pressure, LB target health, NAT, etc. Necessary but **not sufficient**
— hosts can be green while the product is broken.

### 2. Service / golden signals (RED + saturation)

Per service and critical route/job:

| Signal | Examples |
|--------|----------|
| Rate | requests/s, jobs/s, messages consumed/s |
| Errors | 5xx rate, handler exceptions, failed jobs, DLQ depth |
| Duration | latency histogram (p50/p95/p99), queue time vs process time |
| Saturation | thread/connection pool in-use, queue lag, heap, GC pause |

Also emit **client-side dependency metrics** (calls to DB, cache, HTTP
dependencies): latency, errors, timeouts — that is how you localize blame.

### 3. Business / product / journey

Examples: `checkout_success_total`, `message_delivered_total`,
`signup_completed_total`, `search_zero_results_ratio`, `payment_authorized_total`.
These answer "is the product working for users?" and often detect issues that
infra metrics miss (bad deploy that returns HTTP 200 with empty carts).

**Rule:** every critical user journey in the design gets at least one business
or journey SLI, with an owner and an alert policy.

### Cardinality

Never put `user_id`, `request_id`, or raw URLs with IDs in metric labels.
Those belong on **spans and logs**. Metric labels: service, route template,
status class, dependency name, region, version, tenant *tier* (low cardinality).

## Traces — when to apply

**Apply by default** when:

- Multiple services or components handle one user request
- You care about tail latency (p99) or dependency contribution
- Async hops (queue -> worker) are on the path
- On-call needs "show me this failing request end to end"

**Sampling:** head sample for baseline volume; **always keep** (or
tail-sample) errors and slow traces. 100% trace retention is rarely needed;
100% of *interesting* traces is.

**Span attributes** carry the high-cardinality dimensions you will filter on
(user tier, order id for that one trace, DB statement fingerprint — carefully).

**Cons:** storage cost if over-retained; incomplete if context is not
propagated; useless if sampling drops the bad requests.

## Logs — when to apply

**Apply for:**

- Errors and warnings with exception detail
- Audit / security events (who did what)
- Rare or complex branches that spans do not explain well
- Startup/config, deploy markers, operator actions

**Prefer structured fields** over free text. Include `trace_id` when in a
request context.

**Do not** use logs as:

- Your primary alerting signal (prefer metrics/SLOs)
- A dump of every happy-path step (prefer spans)
- A place for secrets, tokens, or raw PII

**Cons:** cost scales with volume and indexing; slow to query at scale;
unstructured logs defeat automation.

## Side-by-side trade-offs

| | Metrics | Traces | Logs |
|--|---------|--------|------|
| Best for | Alerting, SLOs, capacity, trends | Single-request causality, latency breakdown | Detail, audit, exceptions |
| Aggregation | Excellent | Weak (by design) | Weak unless derived metrics |
| Cardinality | Must stay low | High OK on attributes | High OK on fields |
| Cost driver | Active series × resolution | Spans ingested × retention | GB ingested × indexed retention |
| Alerting | Primary | Rarely (trace-derived metrics OK) | Avoid as primary page |
| Blind spot alone | Knows *that*, not *which request* | Weak historical aggregate trends | Slow root-cause across services |

## Minimum bar for any software design in this pack

1. Resource metrics on the runtime.
2. RED (+ saturation) metrics on the service's critical endpoints/jobs.
3. At least one business/journey metric per critical user journey.
4. Distributed tracing on the synchronous critical path (and async with
   propagation), or an explicit `N/A` with reason (e.g., pure batch with no
   fan-out — still use job-level traces/spans).
5. Structured logs with `trace_id` correlation; PII policy stated.
6. Dashboards + SLO alerts + **named owner / on-call**.

## Ownership tie-in

Telemetry without ownership is decoration. Every service in the design names:

- Owning team
- On-call or escalation target
- SLOs and what pages them
- Runbook location

See [whole-design-checklist.md](../staff-design-partner/whole-design-checklist.md)
sections E and F.
