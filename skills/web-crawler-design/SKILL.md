---
name: web-crawler-design
description: >-
  Designs large-scale web crawlers and fetch pipelines: URL frontier with
  priority and politeness queues, robots.txt compliance, DNS caching, fetch
  workers, content parsing and deduplication, URL normalization, freshness
  and recrawl scheduling, trap avoidance, storage, and distributed
  coordination. Use when designing crawlers, scrapers, link checkers, or any
  large fetch-and-process pipeline against external hosts.
---

# Web Crawler Design

A crawler is a distributed scheduler that must be polite to millions of hosts
it does not control, while staying efficient and robust to hostile content.

Contract: `../staff-design-partner/contract.md`.

## Intake

- Purpose: search indexing, archiving, monitoring, data extraction
- Scale: pages per month, freshness targets, content types
- Scope: seed set, domains, depth limits
- Politeness and legal constraints (robots.txt, terms, rate per host)
- Storage and retention of fetched content

## Architecture

```
seeds -> URL frontier (priority queues -> per-host politeness queues)
  -> fetchers (DNS cache, robots cache, HTTP client with timeouts)
  -> content store (raw) -> parser (links, text, metadata)
  -> content dedupe (hash / simhash) -> link extraction -> URL normalizer
  -> URL seen filter (bloom filter + store) -> frontier
```

## Key design points

| Area | Decision |
|------|----------|
| Frontier | Front queues by priority (importance, freshness need); back queues one per host for politeness; heap of next-allowed-fetch times |
| Politeness | Respect robots.txt (RFC 9309) and crawl-delay where honored; per-host concurrency 1-few; adaptive backoff on errors and 429/503 |
| DNS | Local caching resolver; DNS is a common bottleneck |
| Dedupe | URL normalization + seen set (bloom filter for speed, exact store for truth); content fingerprints for duplicate and near-duplicate pages |
| Traps | Max depth, max URLs per host, URL length limits, detect calendar/session-ID loops |
| Freshness | Recrawl interval per page from change history and importance |
| Distribution | Partition frontier by host hash so one worker owns a host's politeness state |
| Robustness | Strict timeouts, max response size, content-type allow-lists, sandboxed parsing, rendering tier only where JavaScript is required |

## Estimates

Pages/s = monthly pages / 2.6M s. Bandwidth = pages/s x avg page size.
Storage = pages x size x versions retained. Frontier size can reach billions
of URLs: store on disk with in-memory buffers.

## Output must include

Scope and politeness policy, frontier design, fetch and parse pipeline,
dedupe strategy, trap defenses, recrawl policy, partitioning, storage, and
metrics (fetch rate per host, error codes, frontier size, duplicate rate).

## Related skills

`distributed-message-queue`, `consistent-hashing-partitioning`,
`object-storage-design`, `search-autocomplete-design`, `rate-limiter-design`

## References

- [RFC 9309: Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309)
- [Mercator: A scalable, extensible web crawler](https://courses.cs.washington.edu/courses/cse454/15wi/papers/mercator.pdf)
