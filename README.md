# Open Analytics (OA)

[![License: CC BY 4.0](https://img.shields.io/badge/docs-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Code: Apache-2.0](https://img.shields.io/badge/code-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Type](https://img.shields.io/badge/type-reference%20architecture-teal.svg)](#)

**A vendor-neutral reference architecture for a modern, open analytics & ML platform.**

Open Analytics (OA) synthesizes publicly documented, industry-standard patterns — lakehouse, data mesh, MLOps, and zero-trust — into one coherent, composable design: storage decoupled from compute on open table formats, data treated as a product, and governance, MLOps, and security as first-class citizens rather than bolt-ons.

![The Open Analytics stack](assets/img-oa-architecture.png)

> **Clean-room & open.** This is a synthesis of public patterns and the author's own architectural experience. It contains **no proprietary or organization-specific material**, and cites public sources throughout.

---

## Why this exists

Most "modern data platform" material is one of two things: vendor marketing (*buy our product*) or an academic survey (*here are all the options*). Neither tells you **how to decide** or **what actually breaks in production**.

Open Analytics is my opinionated synthesis — how I think a modern analytics + ML platform should be composed if you care about openness, governance, and not repainting the same data swamp every three years. It's deliberately vendor-neutral and built from public, industry-standard patterns, but the **opinions, trade-offs, anti-patterns, and the "MLOps is a first-class citizen, not a bolt-on island" stance are mine** — earned from building and operating systems at platform scale.

It is **not a product and not a novel invention.** It's a practitioner's map: laid out cleanly, opinionated on purpose, and open to critique. If you disagree with a call, open an issue — that's the point.

---

## The nine components

| # | Component | Responsibility |
|---|---|---|
| 01 | Ingestion & Integration | Batch + streaming intake, CDC, contracts at the edge |
| 02 | Storage & Lakehouse | Object storage + open table formats; bronze/silver/gold |
| 03 | Processing & Transformation | Distributed compute, ELT, transformation-as-code |
| 04 | Orchestration & Workflow | Asset-aware DAGs, backfills, selective re-runs |
| 05 | Governance, Catalog & Lineage | Metadata, lineage, contracts, policy-as-code |
| 06 | Serving, Semantic Layer & Consumption | Query engines, semantic layer, BI, data APIs |
| 07 | **MLOps** | Feature store, registry, drift-driven continuous training, governed rollback |
| 08 | Observability & Data Quality | Freshness/volume/schema/distribution SLOs |
| 09 | Security, Access & Multi-tenancy | Zero-trust, mTLS, RBAC/ABAC, tenant isolation |

Each component has its own folder with a focused research README (`docs/components/`). Start with [`ARCHITECTURE.md`](ARCHITECTURE.md) for the full write-up.

## Principles

1. Decouple storage and compute (open table formats as the contract layer).
2. Data as a product (mesh) — domains own products behind contracts.
3. Governance by design, emitted as a byproduct of running pipelines.
4. MLOps native — features/models flow through the same governed lifecycle as data.
5. Zero-trust throughout — identity travels with the request.
6. Everything reproducible — code + config + input snapshot ⇒ deterministic re-creation.

## Featured deep-dive: MLOps

See [`docs/components/07-mlops/`](docs/components/07-mlops/) — the MLOps lifecycle (S⁶ loop), the four failure modes a better algorithm never fixes, the L0–L4 maturity ladder, and why MLOps belongs *inside* the data platform.

## How to cite

```bibtex
@misc{agaev_open_analytics,
  title  = {Open Analytics (OA): A Vendor-Neutral Reference Architecture for Modern Analytics and ML},
  author = {Agaev, Roman},
  note   = {Open reference architecture; synthesis of public patterns},
  howpublished = {\url{https://github.com/<your-handle>/open-analytics}}
}
```

## License
Docs: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Reference code (if added): [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0). Share and adapt with attribution.
