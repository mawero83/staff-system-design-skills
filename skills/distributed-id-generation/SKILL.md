---
name: distributed-id-generation
description: >-
  Designs unique ID generation in distributed systems: UUIDv4, UUIDv7, ULID,
  Snowflake-style time-ordered IDs, database sequences and segment
  allocation, and ticket servers, with trade-offs in ordering, size,
  coordination, clock skew, index locality, and information leakage. Use when
  choosing primary keys or event IDs, needing sortable unique IDs at scale, or
  designing an ID generator service.
---

# Distributed ID Generation

IDs look trivial until they cause index hot spots, collisions after clock
rollback, or leak business volume. Choose based on ordering, size, and
coordination needs.

Contract: `../staff-design-partner/contract.md`.

## Intake

- Throughput (IDs/s, peak), number of generators, regions
- Must IDs be sortable by time? Strictly monotonic? Globally or per node?
- Size constraints (64-bit integer vs 128-bit)
- Exposure: are IDs public (enumeration and volume leakage concerns)?
- Database index type (B-tree locality matters)

## Options

| Option | Size | Ordering | Coordination | Pros | Cons |
|--------|------|----------|--------------|------|------|
| UUIDv4 (random) | 128-bit | None | None | Simple, no coordination, unguessable | Poor B-tree locality, large |
| UUIDv7 (RFC 9562) | 128-bit | Time-ordered (ms) | None | Standard, sortable, good index locality | Leaks creation time |
| ULID | 128-bit | Time-ordered | None | Sortable, readable encoding | Not an IETF standard |
| Snowflake-style (timestamp + worker ID + sequence) | 64-bit | Roughly time-ordered | Worker ID assignment | Compact, fast, sortable | Clock skew/rollback handling, worker ID management, epoch limits |
| DB auto-increment | 64-bit | Strict per DB | Single DB | Simple | Bottleneck, leaks volume, hard to shard |
| Segment allocation (ticket server hands out ranges) | 64-bit | Roughly ordered | Central allocator, rarely hit | Very fast, compact | Allocator availability; gaps on crash |

## Snowflake layout example

`1 sign bit | 41 bits ms timestamp (~69 years from custom epoch) | 10 bits
worker ID (1024 workers) | 12 bits sequence (4096 IDs/ms/worker)`.

Design points: assign worker IDs via coordination service or deployment
metadata (leases to avoid duplicates); on clock moving backwards, wait or
refuse until time catches up; on sequence exhaustion within a ms, wait for
next ms.

## Output must include

Requirements (ordering, size, rate), chosen scheme with bit layout or
standard, coordination mechanism, clock-skew handling, failure modes
(duplicate worker IDs, clock rollback), privacy considerations, index impact.

## Related skills

`database-scaling`, `url-shortener-design`, `data-consistency-transactions`,
`chat-messaging-design`

## References

- [RFC 9562: UUIDs (including v7)](https://www.rfc-editor.org/rfc/rfc9562)
- [Snowflake ID generator (original Twitter project archive)](https://github.com/twitter-archive/snowflake)
- [ULID specification](https://github.com/ulid/spec)
