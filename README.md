# Staff System Design Skills

Staff-level system design skills for AI coding agents. Works with **Cursor**,
**Claude Code**, **Codex**, and any agent that supports the open
[Agent Skills](https://agentskills.io) `SKILL.md` format.

These skills make your agent behave like a Staff engineer in a design review:
it **asks before it designs**, quantifies before it draws, compares real
alternatives, and covers scalability, reliability, security, cost, rollout,
and long-range evolution. It never invents facts about your system; missing
inputs are asked for or labeled.

Pure skills and docs. No code, no dependencies.

## What you get

- **35 skills** across method, architecture, building blocks, and advanced
  patterns
- A shared **Staff design contract**: intake questions, required output
  sections, design layers (long-range, HLD, integration, LLD, operational),
  quality gates
- **Design doc and ADR templates**, a **review rubric**, a **capacity
  worksheet**
- Technology catalogs with pros and cons for **messaging**, **observability**,
  **datastores**, and **compute platforms** (open source, managed, commercial)
- References only to public, high-quality material: SRE books, Builders'
  Library, Well-Architected frameworks, foundational papers, RFCs, and
  engineering blogs

## How it behaves

Ask: *"Design the backend for our order history page; we're at 2k QPS and
expect 10x next year."*

The agent will:

1. Restate the problem and the decision to be made.
2. Ask a short batch of high-leverage questions: current state, desired
   state, peak traffic, latency and consistency targets, data size,
   constraints, non-goals.
3. Estimate load, storage, and bandwidth with math shown.
4. Propose a design plus a real alternative plus a minimal-change option.
5. Compare them on complexity, cost, latency, consistency, operability,
   scalability, risk, and delivery time.
6. Deep dive on the riskiest parts, stress-test at 10x and under failures.
7. Recommend with a confidence level, list open questions with owners, and
   offer a full design doc.

## Skills

### Method

| Skill | Use it for |
|-------|-----------|
| `staff-design-partner` | Entry point: intake, routing, full design output |
| `system-design-framework` | Structured 7-step design flow |
| `capacity-estimation` | Back-of-envelope math, capacity planning |
| `design-doc-authoring` | Layered design docs and ADRs |
| `design-review-critique` | Reviewing a design with severity-ranked findings |
| `system-design-mock-interview` | Leveled mock interviews with feedback |

### Architecture

| Skill | Use it for |
|-------|-----------|
| `scale-zero-to-millions` | Every layer from DNS to disk, staged scaling |
| `edge-cdn-traffic` | CDN decisions, TTLs, cache keys, cost, global routing, LB |
| `compute-autoscaling` | Sizing, VMs vs ECS vs Kubernetes vs serverless, autoscaling |
| `caching-strategies` | Cache placement, patterns, invalidation, stampedes |
| `database-scaling` | Store selection, read/write routing, replicas, sharding |
| `data-consistency-transactions` | Consistency models, outbox, sagas, idempotency |
| `dependency-integration` | Timeouts, retries, breakers, contracts, third parties |
| `distributed-message-queue` | Queue/log semantics, broker comparison, internals |
| `observability-platform-design` | Metrics, logs, traces, alerting, tool comparison |
| `reliability-failure-design` | Failure domains, overload, DR, multi-region |
| `security-privacy-design` | Threat modeling, authz, tenancy, privacy |
| `cost-architecture` | Cost models, unit economics, hidden cost drivers |
| `migration-evolution` | Strangler fig, dual-run, cutover, long-range tenets |

### Building blocks

`rate-limiter-design`, `consistent-hashing-partitioning`,
`key-value-store-design`, `distributed-id-generation`, `url-shortener-design`,
`web-crawler-design`, `notification-system-design`, `news-feed-design`,
`chat-messaging-design`, `search-autocomplete-design`,
`video-streaming-design`, `file-sync-storage-design`

### Advanced patterns

`geospatial-proximity-design`, `payments-ledger-design`,
`stream-aggregation-design`, `object-storage-design`

Full catalog with supporting files: [docs/CATALOG.md](docs/CATALOG.md).

## Install

Copy the whole `skills/` folder contents so sibling references keep working
(skills share `staff-design-partner/contract.md`).

```bash
git clone https://github.com/mawero83/staff-system-design-skills.git
cd staff-system-design-skills

# Cursor (user-level)
mkdir -p ~/.cursor/skills && cp -R skills/* ~/.cursor/skills/

# Claude Code (user-level)
mkdir -p ~/.claude/skills && cp -R skills/* ~/.claude/skills/

# Codex and other agents that read .agents/skills (project-level example)
mkdir -p .agents/skills && cp -R skills/* .agents/skills/
```

Per-tool details and project-level installs: [docs/install.md](docs/install.md).

## Usage examples

- "Use staff-design-partner: we need to scale our checkout API from 500 to 20k QPS."
- "Should we put a CDN in front of our API? Here's our traffic mix..."
- "Compare Kafka, SQS, and Pub/Sub for our order events pipeline."
- "Design observability for 300 microservices on Kubernetes; we're overspending on logs."
- "Review this design doc as a Staff engineer." (attach the doc)
- "Run a Staff-level mock interview: design a rate limiter."

## Principles

- **Ask, don't invent.** Unknowns are asked for or labeled `ASSUMED`.
- **Numbers first.** Peaks, not averages; math shown.
- **Alternatives always.** Including minimal change.
- **Failure is a design input.** Timeouts, overload, degradation, DR.
- **Supportability is mandatory.** A product cannot live in a vacuum.
  Every design includes observability (resource + service + business metrics,
  traces, structured logs with `trace_id`), **ownership**, and **paging** with
  runbooks. See the [whole-design checklist](skills/staff-design-partner/whole-design-checklist.md)
  and [telemetry signals](skills/observability-platform-design/telemetry-signals.md)
  (trace then log; when to use metrics vs logs vs traces).
- **Cost is a requirement.** Drivers and unit cost stated.
- **Reversibility matters.** Rollout and rollback planned; one-way doors flagged.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Agents working on this repo should
read [llmReadme.md](llmReadme.md) and [AGENTS.md](AGENTS.md).

## License

[MIT](LICENSE). Independent community project, not affiliated with or
endorsed by any company or publication referenced.
