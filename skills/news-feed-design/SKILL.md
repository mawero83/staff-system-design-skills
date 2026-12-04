---
name: news-feed-design
description: >-
  Designs news feeds and timelines: fan-out on write vs fan-out on read vs
  hybrid for high-follower accounts, feed storage and caching, ranking
  pipelines, pagination, social graph access, media handling, and freshness
  vs cost trade-offs. Use when designing social feeds, activity streams,
  timelines, or any personalized aggregation of content from many sources.
---

# News Feed Design

Core trade-off: do the work when content is written (fast reads, expensive
writes for large audiences) or when the feed is read (cheap writes, expensive
reads). Real systems are hybrids.

Contract: `../staff-design-partner/contract.md`.

## Intake

- DAU, posts per user per day, feed reads per user per day
- Follower distribution (median and max; celebrity accounts)
- Ranking: chronological or ranked? Freshness target?
- Content types: text, media, ads, recommendations
- Feed length kept, pagination model

## Fan-out options

| Model | How | Pros | Cons |
|-------|-----|------|------|
| Fan-out on write (push) | On post, insert post ID into each follower's feed cache | Fast reads | Write amplification; celebrities cause huge fan-out; wasted work for inactive users |
| Fan-out on read (pull) | On read, gather recent posts from followees and merge | Cheap writes | Slow, expensive reads for users following many |
| Hybrid | Push for normal accounts; pull for high-follower accounts at read time; skip inactive users | Balanced | More complex |

## Design sketch

- Post service writes to post store (system of record) and emits event.
- Fan-out workers read follower lists from graph store, push post IDs into
  per-user feed lists (bounded length) in a cache or wide-column store.
- Feed read: fetch feed IDs, merge celebrity posts, hydrate posts and authors
  (batch reads, caches), rank, paginate with cursor.
- Media via object storage and CDN.

## Ranking pipeline (if ranked)

Candidate generation -> feature fetch -> scoring model -> filtering (blocked,
seen, policy) -> diversity and business rules. Budget latency per stage;
fall back to chronological on ranking failure.

## Scale and failure points

Celebrity fan-out storms, hot posts, cache memory for feed lists, graph
queries, ranking latency, backfill when a user follows someone new, deletes
and privacy changes propagating to feeds.

## Output must include

Estimates (writes, fan-out volume, feed reads), fan-out strategy with
thresholds, storage for posts, graph and feeds, read path with hydration and
ranking, pagination, consistency (how quickly posts appear; delete
propagation), degradation modes.

## Related skills

`caching-strategies`, `distributed-message-queue`, `database-scaling`,
`chat-messaging-design`, `video-streaming-design`

## References

- [TAO](https://www.usenix.org/conference/atc13/technical-sessions/presentation/bronson)
- [Scaling Memcache at Facebook](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)
- [Feeding Frenzy: selectively materializing users' event feeds (SIGMOD 2010)](https://dl.acm.org/doi/10.1145/1807167.1807224)
