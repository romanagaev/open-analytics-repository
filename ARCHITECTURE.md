# Open Analytics (OA) — Comprehensive Reference Architecture

**Author:** Roman Agaev
**Status:** Open reference architecture (public patterns synthesis)

This document is the full write-up of the Open Analytics reference architecture: the problem it solves, the design tenets, each of the nine components in depth, cross-cutting concerns, maturity stages, and anti-patterns. It is deliberately vendor-neutral; where tools are named, they are widely-adopted open-source or open-standard projects used only as illustrative examples.

---

## 1. The problem OA solves

Most analytics estates evolve into one of two failure modes:

- **The monolithic warehouse** — one proprietary engine that couples storage and compute, locks data into a closed format, and becomes a central team's bottleneck. Cheap to start, expensive to change, impossible to leave.
- **The unmanaged lake** — cheap object storage with no contracts, no catalog, and no quality gates. It becomes a "data swamp": nobody trusts it, lineage is folklore, and ML models train on data no one can vouch for.

OA is the synthesis that avoids both: the **governed, open lakehouse with data-as-a-product and native MLOps**. Open formats give you the lake's economics and flexibility; contracts, catalog, and quality gates give you the warehouse's trustworthiness; the mesh model removes the central bottleneck.

```mermaid
flowchart LR
  subgraph WH["Monolithic warehouse"]
    direction TB
    W1["Storage + compute coupled"]
    W2["Closed format / lock-in"]
    W3["Central-team bottleneck"]
  end
  subgraph SW["Unmanaged lake (swamp)"]
    direction TB
    L1["Cheap object storage"]
    L2["No contracts / no catalog"]
    L3["No quality gates → distrust"]
  end
  subgraph OA["Open Analytics — the synthesis"]
    direction TB
    O1["Open formats → lake economics"]
    O2["Contracts + catalog + quality → warehouse trust"]
    O3["Mesh → no central bottleneck"]
  end
  WH -->|"keep the trust,<br/>drop the lock-in"| OA
  SW -->|"keep the openness,<br/>add governance"| OA
```

---

## 2. Design tenets (expanded)

1. **Decoupled storage/compute.** Data at rest lives in open table formats on object storage. Compute engines (SQL, batch, stream, ML) attach to the same tables. Consequence: you can run multiple engines over one copy of data, scale them independently, and swap any of them.
2. **Open table formats as the contract layer.** Iceberg/Delta/Hudi provide ACID transactions, schema evolution, time travel, and hidden partitioning over object storage. This is the keystone: it is what lets many engines share one governed copy safely.
3. **Medallion refinement.** Bronze (raw, immutable), Silver (cleansed, conformed), Gold (business-level aggregates/marts). Each promotion is a governed, tested transformation with explicit quality expectations.
4. **Data as a product.** Each domain publishes data products with an owner, a contract, an SLA, discoverability, and quality guarantees. Consumers depend on the contract, not the producer's internals.
5. **Declarative contracts at boundaries.** Schema + semantics + freshness + quality thresholds are declared in machine-readable form and enforced on ingest and on consumption.
6. **Governance as a byproduct.** Lineage, metadata, and policy decisions are emitted automatically by the pipelines and engines (e.g., OpenLineage events), not hand-maintained.
7. **MLOps native.** The feature/model lifecycle reuses the same storage, lineage, and quality machinery as data. Features are versioned data products; models are versioned artifacts with provenance.
8. **Zero-trust security.** Identity is bound to the request and verified at every hop; least privilege everywhere; no trust inherited from network position.
9. **Reproducibility.** Code + config + input snapshot ⇒ deterministic re-creation of any dataset, feature set, or model.

---

## 3. The nine components in depth

The full component interaction — flow layers (01→06) with the four cross-cutting concerns (04, 05, 08, 09) spanning every layer:

```mermaid
flowchart TB
  subgraph SOURCES["Sources"]
    OP["Operational DBs"]; EV["Events / Streams"]; SA["SaaS / APIs"]; FI["Files"]
  end
  OP & EV & SA & FI --> ING["01 Ingestion & Integration<br/>batch · streaming · CDC · edge contracts"]
  subgraph LAKE["02 Storage & Lakehouse — open table formats"]
    direction LR
    BRZ["Bronze<br/>raw / immutable"] --> SLV["Silver<br/>cleansed / conformed"] --> GLD["Gold<br/>business marts"]
  end
  ING --> BRZ
  PROC["03 Processing & Transformation<br/>batch + stream · ELT · transformation-as-code"] <--> LAKE
  GLD --> SERVE["06 Serving & Semantic Layer<br/>query engines · governed metrics"]
  GLD --> ML["07 MLOps<br/>feature store · train · registry · serve · monitor · CT"]
  ML --> SERVE
  SERVE --> BI["BI / Dashboards"]
  SERVE --> API["Data APIs"]
  SERVE --> RETL["Reverse ETL"]
  ORCH["04 Orchestration & Workflow"] -. schedules / backfills .-> ING & PROC & ML
  GOV["05 Governance / Catalog / Lineage"] -. metadata · contracts · policy .-> LAKE & PROC & ML & SERVE
  OBS["08 Observability & Data Quality"] -. SLOs · quality gates .-> ING & LAKE & ML & SERVE
  SEC["09 Security & Zero-Trust"] -. authz · mTLS · masking .-> ING & LAKE & PROC & ML & SERVE
```

### 01 — Ingestion & Integration
- **Batch**: scheduled/full/incremental loads from operational databases, files, and SaaS APIs via connectors.
- **Streaming**: event backbone (e.g., Kafka/Pulsar) for real-time intake; log-based **Change Data Capture (CDC)** to mirror operational DB changes without dual-writes.
- **Contract-at-the-edge**: reject or quarantine data that violates the declared input contract, so bad data never silently enters bronze.
- **Idempotency & exactly-once semantics** where the sink supports it; dead-letter queues for the rest.

```mermaid
flowchart LR
  DB["Operational DBs"] -->|"CDC (log-based)"| GATE
  EVT["Events / streams"] -->|streaming| GATE
  API["SaaS / APIs / files"] -->|"batch connectors"| GATE
  GATE{{"Contract at the edge<br/>schema · semantics"}}
  GATE -->|valid| BRONZE["Bronze (raw, immutable)"]
  GATE -->|invalid| DLQ["Quarantine / dead-letter"]
```

### 02 — Storage & Lakehouse
- Object storage (S3/GCS/Azure-Blob/MinIO) as the durable substrate.
- **Open table format** on top for ACID, schema evolution, time travel, compaction, and partition evolution.
- **Medallion zones** as separate namespaces with different retention, access, and quality policies.
- Table maintenance (compaction, snapshot expiry, orphan cleanup) as scheduled housekeeping.

```mermaid
flowchart TB
  subgraph OBJ["Object storage"]
    subgraph TBL["Open table format — ACID · schema evolution · time travel"]
      direction LR
      B["Bronze"] --> S["Silver"] --> G["Gold"]
    end
  end
  SQL["SQL engine"] --> TBL
  BATCH["Batch (Spark)"] --> TBL
  STREAM["Stream (Flink)"] --> TBL
  ML["ML training"] --> TBL
  NOTE["One governed copy — many engines"] -.- TBL
```

### 03 — Processing & Transformation
- **ELT over ETL**: land first, transform in-place with pushdown to elastic compute.
- **Batch** (Spark/dbt) for heavy transforms; **stream** (Flink/Spark Structured Streaming) for low-latency.
- Transformations are **version-controlled, tested, and typed** (dbt tests, data diffs) — a transformation is code, reviewed like code.

```mermaid
flowchart LR
  BR["Bronze"] -->|"ELT: cleanse · conform<br/>tested · versioned"| SI["Silver"]
  SI -->|"aggregate · business logic"| GO["Gold"]
  BA["Batch (Spark/dbt)"] -.-> SI & GO
  ST["Stream (Flink)"] -.-> SI
  CI{{"CI: data tests + diffs"}} -. gates .-> SI & GO
```

### 04 — Orchestration & Workflow
- DAG scheduler (Airflow/Dagster/Prefect) that is **dependency- and asset-aware**: it knows which datasets exist, which are stale, and what must rebuild.
- First-class **backfills**, retries with backoff, SLAs per task, and lineage-aware selective re-runs.

```mermaid
flowchart LR
  TRIG["Triggers<br/>schedule · new-partition sensor"] --> SCHED{{"Asset-aware scheduler"}}
  SCHED --> A1["Ingest asset"] --> A2["Silver asset"] --> A3["Gold asset"] --> A4["Model asset"]
  CHG["Upstream change"] -.->|selective re-run| A2
  SCHED -. "retries · backfills · SLAs" .-> A1 & A3
```

### 05 — Governance, Catalog & Lineage
- **Catalog** (OpenMetadata/DataHub/Amundsen-style): searchable inventory of every table, column, dashboard, feature, and model.
- **Lineage** (OpenLineage): automatic column-level graph from source → transform → serving → model.
- **Data contracts**: producer-declared schema/semantics/SLAs, enforced in CI and at runtime.
- **Policy**: attribute-based access, classification (PII/PCI), masking, and retention — enforced centrally, applied everywhere.

```mermaid
flowchart LR
  PIPE["Pipelines / engines"] -->|"emit events (OpenLineage)"| META[("Metadata plane<br/>catalog · lineage")]
  CONTR["Data contracts"] -->|"CI gate before merge"| PIPE
  META --> DISC["Discovery / search"]
  META --> LIN["Column-level lineage"]
  POL{{"Policy-as-code<br/>classification · masking · access"}} -. enforced everywhere .-> PIPE
```

### 06 — Serving, Semantic Layer & Consumption
- **Query engines** (Trino/Presto/DuckDB/warehouse) over the same open tables — no data copy per consumer.
- **Semantic layer**: single, governed definitions of metrics ("revenue," "active user") so every dashboard agrees.
- **Consumption modes**: BI dashboards, governed **data APIs**, and **reverse ETL** back into operational systems.

```mermaid
flowchart LR
  GOLD["Gold tables"] --> SEM["Semantic layer<br/>one governed definition per metric"]
  SEM --> ENG["Query engines"]
  ENG --> BI["BI / dashboards"]
  ENG --> API["Data APIs"]
  ENG --> RETL["Reverse ETL → operational systems"]
```

### 07 — MLOps *(deep-dived in `07-mlops/`)*
- **Feature store** (online + offline) to kill training-serving skew.
- **Training** pipelines with experiment tracking and reproducible runs.
- **Model registry** with versioning, stage promotion, and lineage to the exact data/code.
- **Serving** (batch, online, streaming) with canary/shadow rollout.
- **Monitoring**: data drift, concept drift, performance decay, with automated **continuous training (CT)** triggers.
- **Governance**: model cards, approval gates, audit, rollback.

```mermaid
flowchart LR
  DATA[("Governed data")] --> FE["Feature engineering"] --> FS[("Feature store<br/>offline + online")]
  FS --> TR["Train + track"] --> REG["Registry<br/>versioned · staged"] --> SRV["Serve<br/>batch / online / stream"]
  SRV --> MON["Monitor<br/>data drift · concept drift · decay"]
  MON -.->|"CT trigger"| TR
  GOV{{"Approval gates · audit · rollback"}} -. governs .-> REG & SRV
```

### 08 — Observability & Data Quality
- The four data-quality signals: **freshness, volume, schema, distribution**.
- Quality expectations as code (Great-Expectations/Soda-style) gating promotion between medallion zones.
- **Data SLOs** and **data incident** response, mirroring SRE practice for data.

```mermaid
flowchart LR
  SIG["Signals<br/>freshness · volume · schema · distribution"] --> EXP{{"Quality expectations<br/>as code"}}
  EXP -->|pass| PROMO["Promote zone<br/>bronze → silver → gold"]
  EXP -->|fail| BLOCK["Block promotion + alert + incident"]
  LIN["Lineage"] -.->|blast radius| BLOCK
```

### 09 — Security, Access & Multi-tenancy
- **Zero-trust**: authenticate/authorize every request; identity bound to the request (token exchange / on-behalf-of), not the network.
- **mTLS** between services; **RBAC + ABAC** for data; column/row-level security and dynamic masking.
- **Secrets management**, key rotation, encryption at rest and in transit.
- **Tenant isolation**: per-tenant namespaces, quotas, and policy — physical or logical depending on assurance needs.

```mermaid
flowchart LR
  REQ["Request + identity token"] --> H1["Service A"]
  H1 -->|"token exchange (on-behalf-of)"| H2["Service B"]
  H2 -->|"token exchange"| H3["Data layer"]
  POL{{"Policy engine<br/>RBAC / ABAC"}} -. "authorize every hop" .-> H1 & H2 & H3
  H3 --> MASK["Row/column security<br/>+ dynamic masking"]
  MTLS["mTLS between services"] -. encrypts .-> H1 & H2 & H3
```

---

## 4. Cross-cutting concerns

- **Cost governance (FinOps)**: elastic compute means cost is a first-class SLO — per-query/per-pipeline attribution, autoscaling, and workload isolation.
- **Metadata as the connective tissue**: catalog + lineage + contracts + quality all read/write a shared metadata plane; that plane is what makes the platform *governable*.
- **Reproducibility & time travel**: open table snapshots + versioned code + pinned configs = auditable, replayable history.

---

## 5. Maturity stages (how teams actually get here)

| Stage | Storage | Governance | ML | Typical failure it fixes |
|---|---|---|---|---|
| **S0 Swamp** | Files on object store | None | Notebooks | "Nobody trusts the data" |
| **S1 Lakehouse** | Open table format | Catalog + basic lineage | Ad-hoc | Format lock-in / no ACID |
| **S2 Governed** | + contracts + quality gates | Column lineage + policy | Registry + tracking | Silent data breakage |
| **S3 Mesh** | Domain data products | Federated governance | Feature store + CT | Central-team bottleneck |
| **S4 Self-serving** | + automated remediation | Policy-as-code, SLOs | Governed CT + drift-driven retrain | Manual toil, drift-in-prod |

```mermaid
flowchart LR
  S0["S0 Swamp<br/>files · no governance"] --> S1["S1 Lakehouse<br/>open table format + catalog"]
  S1 --> S2["S2 Governed<br/>contracts · quality gates · column lineage"]
  S2 --> S3["S3 Mesh<br/>domain data products · feature store · CT"]
  S3 --> S4["S4 Self-serving<br/>policy-as-code · SLOs · drift-driven retrain"]
```

---

## 6. Anti-patterns (what OA explicitly rejects)

- **"Lakehouse = just a lake with a query engine."** Without contracts and quality gates it's still a swamp.
- **Central team owns all data.** Recreates the warehouse bottleneck under a new name.
- **MLOps as a separate island.** Features/models detached from data lineage guarantee training-serving skew and un-auditable models.
- **Security bolted on after.** Network-perimeter trust + shared service accounts = the confused-deputy and lateral-movement problems.
- **Governance as periodic audit.** If lineage is reconstructed quarterly by hand, it is already wrong.

---

## 7. References (public)

- Lakehouse: Armbrust et al., "Lakehouse: A New Generation of Open Platforms…" (CIDR 2021).
- Open table formats: Apache Iceberg, Delta Lake, Apache Hudi project docs.
- Data mesh: Dehghani, *Data Mesh* (O'Reilly, 2022).
- Lineage: OpenLineage / Marquez project docs.
- Data contracts & quality: Great Expectations, Soda, dbt tests documentation.
- MLOps: Google Cloud, "MLOps: Continuous delivery and automation pipelines in ML"; Sculley et al., "Hidden Technical Debt in Machine Learning Systems" (NeurIPS 2015).
- Zero-trust: NIST SP 800-207, *Zero Trust Architecture*.
