# Skill catalog

| Skill | Category | Supporting files |
|-------|----------|------------------|
| `staff-design-partner` | Method | `contract.md` (shared contract), `whole-design-checklist.md` (mandatory completeness gate), `references.md` (curated public references) |
| `system-design-framework` | Method | |
| `capacity-estimation` | Method | `worksheet.md` |
| `design-doc-authoring` | Method | `design-doc-template.md`, `adr-template.md` |
| `design-review-critique` | Method | `rubric.md` |
| `system-design-mock-interview` | Method | |
| `scale-zero-to-millions` | Architecture | `layers.md`, `stages.md` |
| `edge-cdn-traffic` | Architecture | |
| `compute-autoscaling` | Architecture | `platform-catalog.md` |
| `caching-strategies` | Architecture | |
| `database-scaling` | Architecture | `datastore-catalog.md` |
| `data-consistency-transactions` | Architecture | |
| `dependency-integration` | Architecture | |
| `distributed-message-queue` | Architecture | `broker-catalog.md`, `internals.md` |
| `observability-platform-design` | Architecture | `telemetry-signals.md` (metrics vs logs vs traces, trace-then-log, business metrics), `tool-catalog.md`, `alerting.md` (incl. ownership), `metrics-system-internals.md` |
| `reliability-failure-design` | Architecture | |
| `security-privacy-design` | Architecture | |
| `cost-architecture` | Architecture | |
| `migration-evolution` | Architecture | |
| `rate-limiter-design` | Building block | |
| `consistent-hashing-partitioning` | Building block | |
| `key-value-store-design` | Building block | |
| `distributed-id-generation` | Building block | |
| `url-shortener-design` | Building block | |
| `web-crawler-design` | Building block | |
| `notification-system-design` | Building block | |
| `news-feed-design` | Building block | |
| `chat-messaging-design` | Building block | |
| `search-autocomplete-design` | Building block | |
| `video-streaming-design` | Building block | |
| `file-sync-storage-design` | Building block | |
| `geospatial-proximity-design` | Advanced | |
| `payments-ledger-design` | Advanced | |
| `stream-aggregation-design` | Advanced | |
| `object-storage-design` | Advanced | |

## Common entry points

| Situation | Start with |
|-----------|-----------|
| New design or redesign | `staff-design-partner` |
| "Will this scale?" | `scale-zero-to-millions` + `capacity-estimation` |
| Writing a design doc | `design-doc-authoring` |
| Reviewing someone's doc | `design-review-critique` |
| Picking a broker | `distributed-message-queue` |
| Picking observability tools | `observability-platform-design` |
| Interview prep | `system-design-mock-interview` |
