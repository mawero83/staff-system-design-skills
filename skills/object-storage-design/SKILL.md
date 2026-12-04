---
name: object-storage-design
description: >-
  Designs object and blob storage systems or their use: metadata vs data
  separation, placement and replication vs erasure coding, durability math,
  consistency semantics, multipart uploads, small-object packing, lifecycle
  and tiering, garbage collection, presigned access, and cost. Use when
  designing an object store, storing large volumes of blobs or media,
  choosing durability schemes, or modeling storage cost at scale.
---

# Object Storage Design

Object stores trade rich semantics for durability, scale, and cost. Whether
building one or using one at scale, the key decisions are durability scheme,
metadata design, and access patterns.

Contract: `../staff-design-partner/contract.md`.

## Intake

- Object count, size distribution (many small vs few huge), total bytes, growth
- Read/write rates, access temperature over time
- Durability and availability targets; geographic redundancy
- Consistency needs (read-after-write, listing consistency)
- Security: encryption, access patterns (public, presigned, private)
- Building a store vs designing usage of a managed service

## Design (building one)

| Component | Responsibility |
|-----------|----------------|
| API front end | Auth, request routing, multipart orchestration |
| Metadata service | Bucket/key -> object version -> placement of data chunks; strongly consistent, partitioned (often the hardest part to scale) |
| Data nodes | Store chunks on disks; checksums; scrubbing |
| Placement | Spread replicas or erasure-coded fragments across disks, hosts, racks, AZs |
| Repair | Detect lost fragments and reconstruct; prioritized by risk |
| GC | Remove unreferenced chunks after deletes and failed uploads |

## Durability schemes

| Scheme | Overhead | Pros | Cons |
|--------|----------|------|------|
| 3x replication | 200% | Simple, fast reads and repair | Expensive storage |
| Erasure coding (e.g., 10+4 Reed-Solomon) | 40% | Much cheaper per durable byte | Higher CPU, repair reads many fragments, latency for small objects |
| Hybrid | varies | Replicate hot/small, erasure-code cold/large | Complexity |

Small objects: pack into larger files (haystack-style volumes) to reduce
per-file metadata and IOPS.

## Using managed object storage well

- Key design for request-rate scaling (avoid hot prefixes if provider
  partitions by prefix; check current guidance).
- Multipart uploads for large objects; presigned URLs for direct client
  upload/download.
- Lifecycle rules to tier and expire; watch minimum storage duration and
  retrieval fees on cold tiers.
- Request costs dominate for many tiny objects; batch or pack.
- Versioning plus object lock for protection against deletion/ransomware.
- Event notifications to trigger pipelines; idempotent consumers.

## Output must include

Object size and count math, durability scheme and math, metadata design,
consistency semantics, upload/download paths, lifecycle and tiering, GC and
repair, cost model (storage, requests, egress, retrieval).

## Related skills

`key-value-store-design`, `file-sync-storage-design`,
`video-streaming-design`, `cost-architecture`, `consistent-hashing-partitioning`

## References

- [The Google File System](https://research.google/pubs/the-google-file-system/)
- [Finding a needle in Haystack: Facebook's photo storage (OSDI 2010)](https://www.usenix.org/conference/osdi10/finding-needle-haystack-facebooks-photo-storage)
- [Backblaze: Reed-Solomon erasure coding](https://www.backblaze.com/blog/reed-solomon/)
- [Amazon S3 consistency model](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel)
- [Amazon S3 performance guidelines](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html)
