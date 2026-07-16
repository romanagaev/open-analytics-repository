# 02 — Storage & Lakehouse

**Role in OA:** the keystone. Open table formats over object storage give the lake's economics with the warehouse's guarantees — and let many engines share one governed copy.

![Storage & Lakehouse](assets/img-storage.png)

## Responsibilities
- Durable, cheap storage on object stores (S3/GCS/Azure Blob/MinIO).
- **Open table format** layer (Apache Iceberg / Delta Lake / Apache Hudi) providing ACID transactions, schema evolution, time travel, hidden/partition evolution, and compaction.
- **Medallion zones**: bronze (raw/immutable), silver (cleansed/conformed), gold (business marts) — each a distinct namespace with its own retention, access, and quality policy.
- Table maintenance: compaction, snapshot expiry, orphan-file cleanup, clustering.

## Why the table format matters (the core insight)
Object storage alone gives you cheap files but no transactions, no consistent schema evolution, and no safe concurrent writes. The open table format adds exactly those — turning a pile of Parquet into a **governed, multi-engine table**. This is what lets SQL, Spark, streaming, and ML all read/write the *same copy* safely. Everything else in OA depends on this decoupling.

## Key patterns
- **One copy, many engines.** No per-consumer data duplication.
- **Time travel & snapshots** for reproducibility, audits, and cheap rollback.
- **Partition/clustering strategy** driven by query patterns, evolvable without rewrites.

## Key decisions
- Which open table format (interoperability, engine support, merge-on-read vs copy-on-write).
- Zone boundaries, retention, and who can write to each.
- File sizing & compaction cadence (small-file problem is the #1 lake performance killer).

## Anti-patterns
- Raw files with no table format ("data swamp").
- Copying data into each consumer's own store — lineage and cost explode.
- Ignoring compaction until queries crawl.

## Illustrative open tools
Apache Iceberg, Delta Lake, Apache Hudi; Parquet/ORC; MinIO.
