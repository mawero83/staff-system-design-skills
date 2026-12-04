# Datastore catalog

Categories with representative open-source and managed options. Verify
current features, limits, and pricing in vendor docs before committing.

| Category | Examples (OSS / managed) | Strengths | Weaknesses | Typical use |
|----------|--------------------------|-----------|------------|-------------|
| Relational (single primary) | PostgreSQL, MySQL; Amazon RDS/Aurora, Cloud SQL, Azure Database | Transactions, joins, constraints, mature tooling | Single-primary write ceiling, manual sharding | System of record for most business data |
| Distributed SQL | CockroachDB, YugabyteDB, TiDB; Spanner, Aurora DSQL | Horizontal writes with SQL and transactions, multi-region | Higher write latency, cost, operational subtleties | Global strongly consistent data at scale |
| Key-value | Redis/Valkey (in-memory), etcd (config/coordination), FoundationDB; DynamoDB | Predictable low latency by key, massive scale (managed) | Limited queries, data modeling around keys | Sessions, carts, user profiles, metadata |
| Wide-column | Apache Cassandra, ScyllaDB, HBase; Bigtable, Keyspaces | High write throughput, linear scale, time-ordered data | Query-first modeling, tunable consistency complexity, no joins | Messages, time series, event history |
| Document | MongoDB, Couchbase; DocumentDB, Firestore, Cosmos DB | Flexible schema, nested data | Cross-document transactions costlier, schema drift | Content, catalogs, user-generated objects |
| Search | OpenSearch, Elasticsearch, Apache Solr; managed equivalents | Full-text, faceting, relevance | Not a system of record, reindex cost, cluster ops | Search, log analytics, autocomplete |
| Time-series | Prometheus (metrics), TimescaleDB, InfluxDB, VictoriaMetrics; Timestream | Efficient time-ordered ingest and downsampling | Cardinality limits | Metrics, IoT, monitoring |
| Columnar / OLAP | ClickHouse, Apache Druid, Apache Pinot, DuckDB; BigQuery, Redshift, Snowflake | Fast aggregations over large data | Not for OLTP point updates | Analytics, reporting, real-time dashboards |
| Graph | Neo4j, JanusGraph; Neptune | Relationship traversal | Scale-out limits, niche skills | Social graphs, fraud rings, recommendations |
| Object storage | MinIO, Ceph; S3, GCS, Azure Blob | Cheap, durable, unlimited scale | High per-request latency, no in-place update | Media, backups, data lake, large blobs |
| Vector | pgvector, Milvus, Weaviate, Qdrant; managed equivalents | Similarity search on embeddings | Recall/latency trade-offs, index rebuilds | Semantic search, recommendations |

## Decision prompts

- Is this the system of record or a derived view?
- What is the dominant query, and can the store serve it from one partition?
- What consistency does each operation need?
- What is the restore story, and has it been tested?
- Who operates it at 3 a.m.?
