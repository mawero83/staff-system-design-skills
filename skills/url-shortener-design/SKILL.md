---
name: url-shortener-design
description: >-
  Designs a URL shortening or redirect service: key generation (counter with
  base62, hashing with collision handling, pre-generated key pools), storage,
  read-heavy caching and edge redirects, 301 vs 302 semantics, analytics
  capture, custom aliases, expiration, and abuse prevention. Use when
  designing short links, redirect services, or similar read-heavy key lookup
  systems.
---

# URL Shortener Design

A small product that exercises ID generation, read-heavy caching, edge
delivery, and abuse handling.

Contract: `../staff-design-partner/contract.md`.

## Intake

- New links per month, read/write ratio, retention
- Custom aliases? Expiration? Edit or delete links?
- Analytics needs (clicks, referrer, geo) and their freshness
- Latency target for redirects; global users?
- Abuse posture (phishing, malware) and compliance

## Key generation options

| Option | Pros | Cons |
|--------|------|------|
| Counter/ID + base62 encode | No collisions, short | Predictable/enumerable unless obfuscated; ID generator needed |
| Hash of URL (truncated) + collision check | Same URL may dedupe | Collisions need retry; check-then-insert race (use conditional write) |
| Pre-generated random key pool | Fast, unguessable | Key service and pool management |

Length: base62 with 7 characters = 62^7 ~ 3.5 trillion keys.

## Design sketch

- Write: validate URL, abuse check, generate key, conditional insert into
  key-value store (key -> long URL, owner, created, expiry).
- Read: edge/CDN or in-memory cache -> key-value store -> 301/302 redirect.
- Analytics: emit click events asynchronously to a queue/stream; aggregate
  separately (`stream-aggregation-design`); never block the redirect on
  analytics.

## Decisions

| Decision | Guidance |
|----------|----------|
| 301 vs 302 | 301 is cached by browsers (less load, loses click analytics and ability to change target); 302/307 keeps control |
| Storage | Key-value or wide-column store keyed by short code; relational fine at moderate scale |
| Cache | Hot links in distributed cache and at edge with short TTLs to allow takedowns |
| Takedown | Must invalidate caches quickly for abusive links |

## Failure modes and safety

Hot viral links (cache and edge), enumeration scraping (random keys, rate
limits), abuse (URL reputation checks, reporting, takedown), key collisions
(conditional writes), analytics pipeline lag (acceptable, decoupled).

## Output must include

Estimates (see `capacity-estimation` worksheet example), key scheme, data
model, read/write paths, caching and redirect semantics, analytics pipeline,
abuse controls, scaling path.

## Related skills

`distributed-id-generation`, `caching-strategies`, `edge-cdn-traffic`,
`key-value-store-design`, `stream-aggregation-design`, `rate-limiter-design`

## References

- [RFC 9110: HTTP Semantics (redirect status codes)](https://www.rfc-editor.org/rfc/rfc9110#name-redirection-3xx)
- [Caching challenges and strategies](https://aws.amazon.com/builders-library/caching-challenges-and-strategies/)
