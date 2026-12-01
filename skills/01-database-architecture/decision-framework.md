# Database & Storage Decision Framework

This guide supports the `database-architecture-selection` skill. It is a decision aid, not a universal ranking.

## 1. Start with workload and data shape

Ask these questions before comparing products:

- Is the data structured and relational, document-shaped, key-value, graph-shaped, binary, or analytical?
- Are joins, referential integrity, and multi-record transactions important?
- Are reads mostly by identifier, by filters, by text, or by semantic similarity?
- Is the workload read-heavy, write-heavy, append-heavy, or mixed?
- Does the schema need flexibility, and how much flexibility is genuinely required?
- What are the consistency and durability expectations?
- What are the expected data volume, request rate, concurrency, and growth?
- What operational capability does the team have?

## 2. Technology families and common fit

### Relational databases

Examples: PostgreSQL, MySQL, SQL Server.

Often a strong default for business applications with structured records, relationships, constraints, transactions, reporting queries, and evolving business rules.

PostgreSQL is often a compelling general-purpose choice because it supports relational modelling, transactions, JSON/JSONB, indexing, full-text search, and extensions such as pgvector. That does not make it the automatic choice for every workload.

Choose relational storage when correctness across related records, transactions, joins, and constraints are central.

### Document databases

Example: MongoDB.

Can fit document-centric workloads where records are naturally aggregate-shaped, nested structures are commonly read/written together, and flexible document modelling is valuable.

Do not choose a document database simply because fields may change. Relational databases can support evolving structures, including JSON columns. Assess transaction boundaries, relationships, query patterns, and data integrity.

### Key-value and in-memory stores

Example: Redis.

Useful for caching, short-lived state, rate limiting, counters, coordination patterns, and low-latency access.

Redis capabilities and durability configurations vary. Do not assume that a Redis deployment is automatically suitable as the only authoritative store for important durable records. Check persistence mode, replication, failover, recovery point objectives, and operational setup.

### Managed application data platforms

Examples: Supabase, Firebase.

These are platforms/services rather than directly comparable database models. They bundle some combination of database, authentication, client SDKs, storage, realtime capabilities, rules, and hosting integrations.

Evaluate the underlying data model, access-control model, operational limits, pricing, portability, region availability, and vendor dependency. Supabase commonly uses PostgreSQL; Firebase offerings include different data products with different semantics.

### Object storage

Examples: Amazon S3, Azure Blob Storage, Google Cloud Storage, compatible object stores.

Best suited to files and large binary objects such as images, documents, exports, and media. Store metadata, ownership, permissions, and lifecycle references in an application database as appropriate.

Do not store large files directly in relational rows unless there is a specific reason.

### Search engines

Examples: Elasticsearch, OpenSearch, managed search services.

Useful for advanced full-text search, relevance ranking, faceting, and search workloads that exceed the needs or capabilities of the primary database's search features.

Search indexes are often derived from a system of record. Plan for indexing delay, reindexing, deletion propagation, and eventual consistency.

### Vector search

Options include PostgreSQL with pgvector and dedicated vector databases.

Useful when semantic similarity search is a real requirement, such as retrieving relevant passages from a document collection.

Evaluate:
- Dataset size and embedding dimensions.
- Metadata filtering and tenant isolation.
- Hybrid keyword + vector retrieval.
- Update/delete behaviour.
- Recall and latency targets.
- Indexing and embedding cost.
- Operational burden.
- Whether an existing relational database with a vector extension is sufficient.

A vector index is usually not the authoritative source of business truth. Keep source documents and metadata in an appropriate durable store.

### Graph databases

Examples: Neo4j and other graph platforms.

Consider when traversing complex, highly connected relationships is a dominant workload and graph queries are central to the product. Do not introduce one merely because the data can be represented as a graph.

### Analytical stores and data warehouses

Examples: BigQuery, Snowflake, Redshift, ClickHouse.

Consider for large-scale analytical queries, aggregations, historical reporting, and separating analytical workloads from operational systems. Do not use a warehouse as the transactional database for ordinary application operations without a specific fit.

## 3. A practical decision sequence

1. Can the current database support the requirement safely and efficiently?
2. Is the data transactional and relational? Start by evaluating the current relational database or another relational option.
3. Is the data naturally document-centric with access patterns aligned to whole documents? Evaluate a document database.
4. Is it temporary or cacheable? Evaluate in-memory/cache options, while retaining a durable source of truth where needed.
5. Is it a file or binary object? Evaluate object storage.
6. Is advanced text search required? First assess built-in database search, then a search engine.
7. Is semantic similarity retrieval required? Assess vector search, including extensions to the existing database.
8. Are analytical workloads large enough to justify a separate analytical store?
9. Does a specialised store provide a material benefit that outweighs its additional operational complexity?

## 4. Trade-off dimensions

| Dimension | Questions |
|---|---|
| Data integrity | Are constraints, transactions, and relationships important? |
| Query fit | Do actual queries map naturally to the data model? |
| Consistency | Is strong consistency required, or is eventual consistency acceptable? |
| Durability | What data loss window is acceptable? |
| Availability | What happens during node, zone, or provider failure? |
| Scale | What are realistic current and future workloads? |
| Latency | What are the response-time expectations? |
| Security | How are identity, tenant isolation, encryption, and access policies enforced? |
| Lifecycle | How are retention, archival, deletion, and legal holds handled? |
| Operations | Who patches, monitors, backs up, restores, and troubleshoots it? |
| Cost | Include service, storage, I/O, network, backups, support, and engineering time. |
| Portability | How costly would migration or exit be? |

## 5. Common anti-patterns

- Adding MongoDB because "NoSQL scales better" without workload evidence.
- Adding Redis for every read path before measuring the database.
- Adding a vector database before confirming semantic retrieval is needed.
- Using a search index as the only source of truth.
- Storing durable business records only in an ephemeral cache.
- Splitting a small application into many databases and services prematurely.
- Using one generic JSON blob for all user and business data, making constraints and queries difficult.
- Building AI memory without source provenance, ownership, retention, and deletion behaviour.
- Treating a managed platform's authentication as sufficient without reviewing server-side authorisation and tenant isolation.
- Optimising for hypothetical millions of users while ignoring present complexity and cost.

## 6. When to revisit the decision

Reassess when measured evidence changes materially, for example:

- Query latency or database load breaches agreed targets.
- Data volume or write throughput changes significantly.
- New consistency or transaction requirements emerge.
- Search needs outgrow the primary database.
- Tenant isolation or residency requirements change.
- Backup/restore objectives cannot be met.
- Operating costs or vendor constraints become unacceptable.

Do not migrate based on fashion or unvalidated projections.
