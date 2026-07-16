# 04 — Orchestration & Workflow

**Role in OA:** run the pipelines in the right order, know what's stale, rebuild only what's needed, and make failures visible and recoverable.

![Orchestration & Workflow](assets/img-orchestration.png)

## Responsibilities
- DAG scheduling with dependency resolution.
- **Asset-/data-aware orchestration**: the scheduler knows which datasets exist and which are stale, and triggers on data availability, not just clocks.
- Retries with backoff, per-task SLAs, alerting, and **backfills** as a first-class operation.
- Lineage-aware **selective re-runs** (rebuild only downstream of what changed).

## Key patterns
- **Assets, not just tasks**: model the *data products* the pipeline produces, so orchestration and lineage align.
- **Event/sensor triggers** (new partition landed) alongside schedules.
- **Idempotent tasks** so retries and backfills are safe.
- Environments (dev/stage/prod) parameterized from the same DAG definitions.

## Key decisions
- Time-based vs. event-based triggering per pipeline.
- Granularity of tasks/assets (too coarse = wasteful reruns; too fine = overhead).
- Ownership model: central platform DAGs vs. domain-owned pipelines (mesh).

## Anti-patterns
- Cron soup: dozens of disconnected schedules with implicit ordering.
- "Rebuild the world" nightly instead of incremental, dependency-aware runs.
- No backfill story — history fixes become heroic manual efforts.

## Illustrative open tools
Apache Airflow, Dagster (asset-aware), Prefect.
