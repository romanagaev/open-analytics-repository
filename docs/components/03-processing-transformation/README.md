# 03 — Processing & Transformation

**Role in OA:** turn raw bronze into trustworthy silver and gold — as versioned, tested, typed code.

![Processing & Transformation](assets/img-processing.png)

## Responsibilities
- **Batch transformation** (Spark/dbt) for heavy conformance, joins, and aggregates.
- **Stream processing** (Flink / Spark Structured Streaming) for low-latency derivations.
- **ELT** — land first, transform in place with pushdown to elastic compute.
- Data tests and typing on every transform (a transform is code, reviewed like code).

## Key patterns
- **Transformation-as-code**: SQL/dbt models or typed jobs in version control, with PR review, CI tests, and data diffs.
- **Declarative models over imperative scripts** — the tool resolves dependencies and rebuilds only what's stale.
- **Idempotent, deterministic transforms** — same input snapshot ⇒ same output.
- **Unify batch & stream semantics** where possible (a change should not mean two divergent codebases).

## Key decisions
- Batch vs. stream per derivation (freshness need vs. complexity/cost).
- dbt-style SQL modeling vs. programmatic (Spark) for complex logic.
- Where quality gates sit (see component 08) between zones.

## Anti-patterns
- Untested, unversioned "notebook in production."
- Recomputing everything nightly instead of incremental/asset-aware builds.
- Two separate implementations of the same metric for batch and stream (guaranteed drift).

## Illustrative open tools
Apache Spark, Apache Flink, dbt, DuckDB (local/dev), Trino (federated transforms).
