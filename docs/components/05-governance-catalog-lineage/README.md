# 05 — Governance, Catalog & Lineage

**Role in OA:** the connective tissue. Make every asset discoverable, every dependency traceable, every contract enforceable, and every policy applied — automatically.

![Governance, Catalog & Lineage](assets/img-governance.png)

## Responsibilities
- **Catalog**: searchable inventory of tables, columns, dashboards, features, and models, with ownership and documentation.
- **Lineage**: automatic, ideally column-level, graph from source → transform → serving → model (OpenLineage events emitted by engines).
- **Data contracts**: producer-declared schema + semantics + freshness + quality thresholds, enforced in CI and at runtime.
- **Policy**: classification (PII/PCI), attribute-based access, masking, retention — defined centrally, enforced everywhere.

## Key patterns
- **Governance as a byproduct.** Lineage/metadata are emitted by pipelines as they run, not reconstructed by hand later.
- **Contracts as CI gates.** A schema-breaking change fails the producer's pipeline *before* it breaks consumers.
- **Policy-as-code.** Access and masking rules live in version control and are testable.
- **Federated governance (mesh).** Global standards (naming, classification, SLAs) + domain-local ownership.

## Key decisions
- Push vs. pull metadata (agents emitting events vs. crawlers scraping).
- Contract strictness per data product (critical vs. exploratory).
- Central catalog of record and how it federates across domains.

## Anti-patterns
- Quarterly manual lineage — already stale the day it's produced.
- Access policy scattered per-engine (drift, gaps, shadow access).
- A catalog nobody updates — discovery dies, and so does trust.

## Illustrative open tools
OpenMetadata, DataHub, Amundsen (catalog); OpenLineage / Marquez (lineage); Open Policy Agent (policy).
