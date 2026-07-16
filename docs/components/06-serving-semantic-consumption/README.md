# 06 — Serving, Semantic Layer & Consumption

**Role in OA:** deliver trustworthy answers to humans and systems — over the same governed tables, with one agreed definition of every metric.

![Serving, Semantic Layer & Consumption](assets/img-serving.png)

## Responsibilities
- **Query engines** (Trino/Presto/DuckDB/warehouse) reading the open tables directly — no per-consumer copy.
- **Semantic layer**: single, governed definitions of metrics and entities ("revenue," "active user"), so every dashboard and API agrees.
- **Consumption modes**: BI dashboards, governed **data APIs**, and **reverse ETL** (push curated data back to operational/SaaS systems).

## Key patterns
- **Headless BI / semantic layer as the source of truth** for metrics, decoupled from any single BI tool.
- **Query federation** across tables/sources without moving data.
- **Caching & materialization** of hot aggregates for latency, transparently maintained.
- Consumption **through contracts** — APIs and dashboards depend on gold data products, not raw tables.

## Key decisions
- Interactive engine choice (concurrency, latency, cost profile).
- Where metrics are defined (semantic layer) vs. re-implemented per dashboard (don't).
- API vs. dashboard vs. reverse-ETL per consumption need.

## Anti-patterns
- Every dashboard redefining "revenue" — guaranteed disagreement in the boardroom.
- Copying gold tables into each BI tool's private store — lineage/cost/version drift.
- Exposing raw bronze/silver directly to consumers — no contract, no stability.

## Illustrative open tools
Trino/Presto, DuckDB, Apache Superset, Cube / dbt Semantic Layer (semantic), GraphQL/REST data-API layers.
