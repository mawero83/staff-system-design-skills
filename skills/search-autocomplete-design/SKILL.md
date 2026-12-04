---
name: search-autocomplete-design
description: >-
  Designs typeahead and search suggestion systems: prefix data structures
  (tries with cached top-k, prefix indexes in search engines), offline
  aggregation of query logs, ranking and personalization, update cadence,
  sharding by prefix, caching at edge and client, latency budgets, and
  filtering of unsafe suggestions. Use when designing autocomplete, query
  suggestions, or low-latency prefix search.
---

# Search Autocomplete Design

Autocomplete is a latency-critical read path (users type fast) fed by an
offline or streaming aggregation pipeline.

Contract: `../staff-design-partner/contract.md`.

## Intake

- Query volume (keystrokes generate many requests), DAU, languages
- Latency target (often < 100 ms end to end)
- Suggestion source: popular queries, catalog entities, personal history
- Freshness: trending queries within minutes, or daily updates acceptable?
- Personalization and safety filtering requirements

## Architecture

```
query logs -> aggregation (batch or streaming, windowed counts)
  -> build index (trie with top-k per node, or prefix index in search engine)
  -> distribute to serving nodes (sharded by prefix)
client -> debounce -> edge cache -> suggestion service -> in-memory index
```

## Design points

| Area | Decision |
|------|----------|
| Data structure | Trie with precomputed top-k at each node for O(prefix length) lookups; or a search engine with edge n-gram/completion features for catalog search |
| Ranking | Frequency with time decay, entity popularity, personalization blend, business rules |
| Updates | Rebuild offline and swap atomically; streaming layer for trending queries |
| Sharding | By prefix range, balanced by traffic (not alphabet); replicate hot shards |
| Caching | Client-side cache and debounce; CDN/edge cache for short popular prefixes |
| Safety | Block lists, policy filters, legal removals applied before serving |
| Multi-language | Unicode normalization, tokenization per language, transliteration |

## Estimates

Requests = searches/day x avg keystrokes per search (after debounce).
Index size = unique prefixes x top-k entries x entry size.

## Output must include

Request volume math, data pipeline, index structure and size, serving and
sharding, ranking signals, update cadence, caching, safety filtering,
degradation (serve stale index if pipeline fails).

## Related skills

`caching-strategies`, `stream-aggregation-design`, `edge-cdn-traffic`,
`consistent-hashing-partitioning`, `web-crawler-design`

## References

- [Elasticsearch completion suggester](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-suggesters.html)
- [OpenSearch autocomplete](https://opensearch.org/docs/latest/search-plugins/searching-data/autocomplete/)
