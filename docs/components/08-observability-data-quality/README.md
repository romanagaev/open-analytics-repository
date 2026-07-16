# 08 — Observability & Data Quality

**Role in OA:** treat data like a production system — with SLOs, monitoring, and incident response — so breakage is caught before consumers (and models) are hurt.

![Observability & Data Quality](assets/img-observability.png)

## Responsibilities
- Monitor the four core signals: **freshness, volume, schema, distribution**.
- **Quality expectations as code** (Great-Expectations/Soda-style) gating promotion between medallion zones.
- **Data SLOs** (e.g., "gold.revenue is fresh within 2h, 99% of days") with error budgets.
- **Data incident** detection, alerting, triage, and postmortems — SRE practice applied to data.

## Key patterns
- **Gate, don't just alert.** Failing expectations *block* promotion bronze→silver→gold rather than merely notifying after the fact.
- **Anomaly detection on metrics** (row counts, null rates, cardinality, distribution shift) to catch silent breakage.
- **Lineage-aware blast-radius**: when a table fails, know exactly which dashboards, APIs, and models are affected.
- **Contracts + tests + monitors** form a defense-in-depth trio (compile-time, deploy-time, run-time).

## Key decisions
- Which datasets get hard gates vs. soft alerts (criticality tiering).
- SLO targets and error budgets per data product.
- Build vs. adopt for quality/observability tooling.

## Anti-patterns
- "We found out because a VP's dashboard was wrong" — detection downstream of consumers.
- Alerts with no owner and no runbook — alert fatigue, ignored signals.
- Quality checks that log but never block.

## Illustrative open tools
Great Expectations, Soda, dbt tests, Elementary, OpenLineage (blast-radius).
