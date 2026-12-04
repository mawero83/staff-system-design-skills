---
name: video-streaming-design
description: >-
  Designs video upload and streaming platforms: resumable uploads, transcoding
  pipelines as DAGs, adaptive bitrate packaging (HLS, DASH), storage tiers,
  CDN delivery and cost, playback metadata, DRM, live vs on-demand
  differences, and quality-of-experience metrics. Use when designing video or
  media platforms, transcoding pipelines, or large-scale media delivery.
---

# Video Streaming Design

Two systems in one: a compute-heavy asynchronous media pipeline and a
bandwidth-heavy global delivery network. Cost is dominated by egress and
transcoding.

Contract: `../staff-design-partner/contract.md`.

## Intake

- On-demand, live, or both; uploads per day and average duration/size
- Views per day, concurrent viewers, geographic distribution
- Quality ladder (resolutions, codecs), device targets
- Latency targets (time to publish after upload; live glass-to-glass latency)
- DRM and content protection; moderation requirements
- Budget sensitivity (egress, storage, compute)

## Architecture

```
upload: client -> signed URL -> object storage (multipart, resumable)
  -> event -> transcoding DAG (split into segments, parallel encode per
     rendition, thumbnails, captions, moderation) -> packaging (HLS/DASH)
  -> object storage (renditions) -> metadata DB -> publish
playback: client -> API (manifest URL, auth token) -> CDN -> origin shield
  -> object storage
```

## Design points

| Area | Decision |
|------|----------|
| Upload | Direct-to-object-storage with pre-signed URLs; multipart and resumable; checksum verification |
| Transcoding | Segment-parallel encoding on autoscaled workers (spot-friendly); DAG orchestration with retries per task; codec choice trades compute for bandwidth (newer codecs save egress) |
| Packaging | Adaptive bitrate: HLS (RFC 8216) and/or DASH; per-title or per-scene encoding ladders reduce bytes |
| Storage | Hot renditions for popular content; cold tiers for long tail; delete unused renditions |
| Delivery | CDN with long TTLs on immutable segments; origin shield; consider embedded/ISP caches at very large scale |
| Live | Ingest (RTMP/SRT/WebRTC) -> real-time transcode -> short segments or low-latency modes; different failure and latency trade-offs |
| DRM | License servers per DRM system; token-authenticated manifests |
| QoE | Startup time, rebuffer ratio, bitrate, playback failures from client telemetry |

## Cost model

Egress (GB viewed x price) usually dominates; transcoding compute scales with
uploads x renditions x duration; storage scales with catalog x renditions.

## Output must include

Upload path, transcoding DAG, packaging and ladder strategy, storage tiers,
CDN design and egress cost estimate, playback API and auth, live vs VOD
differences (if relevant), QoE metrics, failure handling (stuck jobs, partial
renditions, CDN issues).

## Related skills

`edge-cdn-traffic`, `object-storage-design`, `distributed-message-queue`,
`compute-autoscaling`, `cost-architecture`

## References

- [RFC 8216: HTTP Live Streaming](https://www.rfc-editor.org/rfc/rfc8216)
- [Netflix: Per-Title Encode Optimization](https://netflixtechblog.com/per-title-encode-optimization-7e99442b62a2)
- [Netflix Open Connect](https://openconnect.netflix.com/)
- [MPEG-DASH (DASH Industry Forum)](https://dashif.org/)
