# 01 — Ingestion & Integration

**Role in OA:** the front door. Get data in — batch and streaming — while enforcing contracts so bad data never silently reaches the lakehouse.

![Ingestion & Integration](assets/img-ingestion.png)

## Responsibilities
- **Batch ingestion**: full + incremental loads from operational databases, files, and SaaS APIs.
- **Streaming ingestion**: an event backbone (Kafka/Pulsar/Kinesis) for real-time intake.
- **Change Data Capture (CDC)**: log-based replication of operational DB changes (Debezium-style) — no dual writes, no polling load on source systems.
- **Contract enforcement at the edge**: validate schema/semantics on arrival; quarantine or dead-letter violations.

## Key patterns
- **Land raw, immutable (bronze).** Never transform on the way in — capture the source faithfully, transform later. This makes ingestion replayable and debuggable.
- **Schema-on-write contracts for critical sources, schema-on-read tolerance for exploratory ones.**
- **Idempotency & exactly-once** where the sink supports it; **dead-letter queues** where it doesn't.
- **Backpressure & buffering** for streaming so a slow sink can't drop events.

## Key decisions
- Batch vs. stream vs. CDC per source (latency need vs. source load vs. cost).
- Push (source emits) vs. pull (platform fetches) integration.
- Where the contract lives and who owns it (producer domain, per data-as-a-product).

## Anti-patterns
- Transforming during ingest ("clever" ETL) — destroys replayability and hides source issues.
- Polling operational DBs at scale instead of CDC — load and lag.
- No quarantine path — one malformed batch poisons downstream silently.

## Illustrative open tools
Kafka/Pulsar, Debezium (CDC), Airbyte/Meltano (connectors), Kafka Connect.
