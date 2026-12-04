---
name: geospatial-proximity-design
description: >-
  Designs location-based systems generically: proximity search for nearby
  places or people, geospatial indexing (geohash, quadtree, S2, H3, R-tree,
  database geo indexes), location update ingestion at scale, matching (riders
  and drivers, users and venues), maps and routing at a high level, privacy of
  location data, and sharding by region. Use when designing nearby search,
  ride or delivery matching, location tracking, or map-backed features.
---

# Geospatial and Proximity Design

Most location problems reduce to: index points (static or moving) so that
"what is near X" is cheap, keep moving points fresh without drowning in
updates, and protect sensitive location data.

Contract: `../staff-design-partner/contract.md`.

## Intake

- Static entities (businesses) or moving entities (drivers, friends)?
- Entity count, query QPS, update frequency for moving entities
- Search radius and result count; ranking (distance, rating, ETA)
- Accuracy and freshness targets; regions served
- Privacy: consent, precision reduction, retention

## Indexing options

| Index | Pros | Cons | Fit |
|-------|------|------|-----|
| Geohash (string prefix cells) | Simple, works in any key-value or SQL store, prefix queries | Edge effects (check neighbor cells), uneven cell area by latitude | Static points, simple stores |
| Quadtree (in-memory) | Adapts to density | Rebuild/update complexity | Static points with skewed density |
| S2 cells | Hierarchical spherical cells, good coverings for regions | Library dependency | Region coverage, sharding by cell |
| H3 hexagons | Uniform neighbors, good for aggregation and matching | Approximate containment across resolutions | Supply/demand grids, matching, analytics |
| DB geo indexes (PostGIS GiST, Redis GEO, search engine geo) | Mature, rich queries | Write throughput limits for very frequent updates | Most product needs before extreme scale |

## Static proximity search sketch

Precompute cell IDs at a few resolutions; store entity by cell; query the
cell containing the user plus neighbors, filter by exact distance, rank.
Read-heavy: replicate and cache by cell.

## Moving entities sketch

- Clients send location updates every few seconds -> ingestion gateway ->
  latest-location store keyed by entity (in-memory, TTL) and cell membership
  index -> stream to analytics/history (sampled).
- Matching queries nearby cells for available entities, then ranks by ETA
  from a routing service, with reservation/lock to avoid double assignment.
- Shard by geography (city/region cells); handle boundaries by querying
  neighboring shards.

## Maps and routing (high level)

Tile serving via CDN (vector or raster tiles); routing on a road graph with
precomputation (contraction hierarchies or similar) and live traffic
adjustments; ETA models. Typically buy or use open data (OpenStreetMap) unless
mapping is the core product.

## Output must include

Entity and update volume math, index choice, query algorithm (cells +
neighbors + exact filter), update pipeline for moving entities, sharding by
region, matching concurrency control (if applicable), caching, privacy
controls, failure modes (stale locations, region hot spots during events).

## Related skills

`consistent-hashing-partitioning`, `caching-strategies`,
`stream-aggregation-design`, `data-consistency-transactions`,
`security-privacy-design`

## References

- [H3: hexagonal hierarchical geospatial indexing](https://h3geo.org/docs/)
- [S2 Geometry](https://s2geometry.io/)
- [PostGIS documentation](https://postgis.net/documentation/)
- [Redis geospatial indexes](https://redis.io/docs/latest/develop/data-types/geospatial/)
- [OpenStreetMap](https://www.openstreetmap.org/about)
