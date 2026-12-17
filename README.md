# Awesome-Database-Index-Optimization

# Awesome-Database-Index-Optimization

# Top Database Index Optimization Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Automated Index Advisors, Hypothetical Index Testing, Unused/Duplicate Index Detection, Search & Vector Indexing & Query Plan Tuning*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Database Index Optimization**. These tools analyze workload predicates (`WHERE`, `JOIN`, `ORDER BY`), detect missing, redundant, bloated, or unused indexes, test hypothetical indexes without storage overhead, automate online non-blocking index rebuilds, and optimize B-Tree, GIN, GiST, BRIN, HNSW vector, and inverted search indexes across relational, NoSQL, and search engines.

**Examples** include MongoDB Index Management, OtterTune, EverSQL, pganalyze, SolarWinds DPM, Datadog DBM, Studio 3T, Reindex, Algolia, and Elasticsearch (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, automated PostgreSQL/MySQL index advisors, hypothetical index extensions, online index maintenance tools, and high-performance search/vector indexing engines — ideal for DBAs, backend developers, performance engineers, and search architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Atlas Index Management & Performance Advisor](https://mongodb.com)**  
  Automated index optimization suite in MongoDB Atlas that analyzes slow query shapes, recommends compound indexes with ESR (Equality, Sort, Range) ordering, flags redundant/unused indexes, and supports rolling index builds.

- **[OtterTune](https://ottertune.com)**  
  AI-powered database tuning and index optimization service that continuously analyzes query workloads, identifies missing or unused indexes, and recommends optimal index configurations for PostgreSQL and MySQL.

- **[EverSQL](https://eversql.com)**  
  Automated SQL query and index advisor that inspects slow query logs, rewrites inefficient SQL statements, and generates composite index recommendations tailored to PostgreSQL and MySQL schemas.

- **[pganalyze Indexing Engine](https://pganalyze.com)**  
  Constraint-programming-based PostgreSQL index advisor that evaluates full query workloads, models write-overhead vs. read-speedup trade-offs, and recommends minimal optimal index sets.

- **[SolarWinds Database Performance Monitor (DPM)](https://solarwinds.com)**  
  Cloud-native database performance and index analysis platform tracking index usage ratios, full table scans, and query execution plans across MySQL, PostgreSQL, MongoDB, and Redis.

- **[Datadog Database Monitoring (DBM)](https://datadoghq.com)**  
  Full-stack cloud observability platform surfacing missing index warnings, sequential scan spikes, index bloat metrics, and normalized execution plans correlated with application traces.

- **[Studio 3T Index Manager](https://studio3t.com)**  
  Visual MongoDB IDE and index management tool enabling DBAs to build, hide, drop, compare, and analyze index selectivity and query coverage across replica sets and sharded clusters.

- **[Reindex / Cloud Search & GraphQL Indexing Platforms](https://elastic.co)**  
  Managed indexing services and Elastic Cloud deployments automating shard sizing, inverted index lifecycle management (ILM), and zero-downtime reindexing pipelines.

- **[Algolia](https://algolia.com)**  
  Hosted search-as-a-service platform providing real-time incremental indexing, custom ranking rules, typo tolerance, and sub-20ms query responses offloaded from primary databases.

- **[Elastic Cloud (Managed Elasticsearch)](https://elastic.co)**  
  Managed distributed search and analytics engine offering automated index lifecycle management, frozen/cold tiering, and dense vector HNSW indexing for high-speed retrieval.

## Open-Source GitHub Projects

- **[Dexter (PostgreSQL Index Advisor)](https://github.com)**  
  Automatic open-source indexer for PostgreSQL that ingests slow query logs or `pg_stat_statements` and tests candidate indexes using `HypoPG` to recommend high-impact additions.

- **[HypoPG](https://github.com)**  
  Essential PostgreSQL extension adding support for hypothetical (virtual) indexes so DBAs and automated advisors can verify whether an index improves an `EXPLAIN` plan without incurring disk or write overhead.

- **[pg_qualstats](https://github.com)**  
  PostgreSQL extension recording detailed statistics on predicates (`WHERE` and `JOIN` clauses) executed across queries to identify missing single-column and multi-column indexes.

- **[PoWA (PostgreSQL Workload Analyzer)](https://github.com)**  
  Open-source workload profiler and index advisor for PostgreSQL combining `pg_stat_statements` and `pg_qualstats` to suggest optimal indexes via a web dashboard.

- **[pgHero](https://github.com)**  
  Lightweight, open-source PostgreSQL performance and index health dashboard surfacing missing indexes, unused indexes, duplicate indexes, and index bloat percentages.

- **[pg_repack](https://github.com)**  
  High-speed open-source PostgreSQL utility for rebuilding bloated tables and indexes online without holding heavy `ACCESS EXCLUSIVE` locks that block production reads and writes.

- **[pgindexhealth](https://github.com)**  
  Open-source Java library and diagnostic tool for analyzing PostgreSQL index health—detecting invalid, duplicated, intersected, bloated, or missing foreign-key indexes in CI/CD and production.

- **[pt-duplicate-key-checker & pt-index-usage (Percona Toolkit)](https://github.com)**  
  Battle-tested open-source command-line utilities for MySQL and MariaDB that inspect table schemas and slow query logs to find redundant, duplicate, and unused indexes.

- **[gh-ost (GitHub's Online Schema Transmogrifier)](https://github.com)**  
  Triggerless online schema and index migration solution for MySQL enabling DBAs to add, drop, or rebuild large indexes safely with pausable, throttled replication-stream execution.

- **[pt-online-schema-change (Percona Toolkit)](https://github.com)**  
  Widely deployed open-source tool for altering MySQL table structures and adding/rebuilding indexes online without locking tables during high-concurrency traffic.

- **[pgvector](https://github.com)**  
  Open-source vector similarity search extension for PostgreSQL providing specialized HNSW and IVFFlat approximate nearest-neighbor indexes alongside standard relational B-Tree indexes.

- **[ParadeDB (`pg_search` & `pg_analytics`)](https://github.com)**  
  Open-source PostgreSQL extension built on Rust and Tantivy adding BM25 full-text search indexes and columnar analytical indexing directly inside Postgres.

- **[OpenSearch](https://github.com)**  
  Community-driven, Apache 2.0-licensed open-source search and analytics suite forked from Elasticsearch offering distributed inverted indexes, k-NN vector indexing, and Index State Management.

- **[Meilisearch](https://github.com)**  
  Lightning-fast, open-source search engine written in Rust utilizing LMDB and custom prefix/typo-tolerant indexes as a self-hosted drop-in alternative to Algolia.

- **[Typesense](https://github.com)**  
  Fast, typo-tolerant open-source search engine written in C++ engineered for sub-50ms instant search indexing with low memory overhead and simple configuration.

- **[Manticore Search](https://github.com)**  
  High-performance open-source C++ search and columnar database featuring real-time inverted indexes, secondary indexes, and SQL wire-protocol compatibility.

- **[Qdrant](https://github.com)**  
  Open-source vector similarity search engine written in Rust featuring custom payload-aware HNSW graph indexes, quantization, and zero-downtime index optimization.

- **[Milvus](https://github.com)**  
  Cloud-native open-source vector database supporting multiple tunable index types (`HNSW`, `IVF_FLAT`, `IVF_PQ`, `DiskANN`, `SCANN`) for billion-scale similarity indexing.

- **[Tantivy](https://github.com)**  
  Full-text search engine library written in Rust inspired by Apache Lucene, powering high-speed inverted index construction and compressed postings lists.

- **[Apache Lucene](https://github.com)**  
  Foundational open-source high-performance text search engine library providing inverted indexes, BKD spatial trees, and HNSW vector indexes for Elasticsearch, OpenSearch, and Solr.

### Additional Strong Open-Source Options

- **[pg_stat_statements (PostgreSQL)](https://github.com)** — Built-in PostgreSQL extension tracking buffer hits vs. disk reads (`shared_blks_hit/read`) to uncover queries suffering from sequential scans.
- **[PEV2 (Postgres Explain Visualizer 2)](https://github.com)** — Open-source visual `EXPLAIN` plan analyzer that highlights expensive sequential scans, bitmap heap scans, and index-only scan opportunities.
- **[mongosh & MongoDB Compass Community](https://github.com)** — Official open-source MongoDB tools for inspecting index hit counters (`$indexStats`), ESR key patterns, and `IXSCAN` vs. `COLLSCAN` execution plans.
