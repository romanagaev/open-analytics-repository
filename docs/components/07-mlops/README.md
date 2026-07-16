# 07 — MLOps (Open Analytics)

**Role in OA:** make the model lifecycle as governed, reproducible, and observable as the data lifecycle — reusing the same storage, lineage, contracts, and quality machinery. MLOps is not a bolt-on island; in OA it is a first-class citizen of the platform.

> **The thesis:** most ML failures in production are not model-quality failures. They are *operations* failures — training-serving skew, silent data drift, un-auditable models, and no path to safe rollback. MLOps is the discipline that turns a model from a notebook artifact into a governed production capability.

---

## The MLOps lifecycle (S⁶ loop)

**Sense → Feature → Train → Register → Serve → Monitor** — closing back to Sense via continuous training.

```mermaid
flowchart LR
  DATA[(Governed data<br/>lakehouse)] --> FE[Feature engineering]
  FE --> FS[(Feature Store<br/>offline + online)]
  FS --> TR[Training + experiment tracking]
  TR --> REG[Model Registry<br/>versioned + staged]
  REG --> SRV[Serving<br/>batch / online / streaming]
  SRV --> MON[Monitoring<br/>data drift · concept drift · perf decay]
  MON -.->|drift/decay triggers| CT[Continuous Training]
  CT --> TR
  GOV[Governance: model cards · approval gates · audit · rollback] -.-> REG & SRV
```

---

## The seven building blocks

### 1. Feature Store (offline + online)
The single most impactful MLOps component, because it kills **training-serving skew** — the #1 cause of "great in the notebook, broken in production."
- **Offline store**: point-in-time-correct historical features for training (no label leakage).
- **Online store**: low-latency features for inference, computed by the *same* definitions as offline.
- Features are **versioned data products** with lineage back to source tables (reuses OA governance).

### 2. Training & Experiment Tracking
- Reproducible runs: code + config + **pinned data snapshot** (open-table time travel) ⇒ identical re-runs.
- Track params, metrics, artifacts, and environment per run; compare and promote.
- Pipelines, not notebooks — training is orchestrated (component 04) and tested.

### 3. Model Registry
- Versioned models with **stage promotion** (dev → staging → prod) behind approval gates.
- Every model carries **lineage** to the exact data, features, and code that produced it.
- Model cards (intended use, metrics, limitations, fairness) as first-class metadata.

### 4. Serving
- **Batch** (score a table), **online** (low-latency API), **streaming** (score events) — same registered artifact.
- **Progressive delivery**: shadow (score without acting), canary (small % of traffic), gradual rollout, instant rollback.
- Serving reads features from the **online store** to guarantee train/serve parity.

### 5. Monitoring & Observability
- **Data drift**: input distributions move away from training data.
- **Concept drift**: the input→output relationship itself changes.
- **Performance decay**: accuracy/AUC/business KPI degradation (once labels arrive).
- **Operational**: latency, throughput, error rate, cost.
- Ties into OA observability (component 08) — models are monitored like any production service, with SLOs.

### 6. Continuous Training (CT)
- The property that makes the loop *closed*: drift/decay **triggers** a governed retrain, not a human remembering to.
- Retraining runs the same tested pipeline; the candidate must pass evaluation gates before it can be promoted.
- Guardrails against **feedback loops** and objective-hacking (a retrained model that games its own metric).

### 7. Governance & Safety
- Approval gates for promotion; **no model self-promotes**.
- Full audit: who trained/approved/deployed, on what data, when.
- Reproducibility + rollback: any production model can be re-created and reverted.
- Reuses OA security (component 09): model/feature access under RBAC/ABAC, zero-trust serving.

---

## MLOps maturity levels

| Level | What's automated | Typical failure it fixes |
|---|---|---|
| **L0 Manual** | Nothing; notebook → handoff → ops | "Works on my machine"; no reproducibility |
| **L1 Pipelines** | Training pipeline + experiment tracking | Un-reproducible training |
| **L2 CI/CD for ML** | Automated build/test/deploy of pipelines & models | Slow, error-prone releases |
| **L3 CT** | Drift-triggered continuous training | Silent decay; stale models in prod |
| **L4 Governed CT** | CT + approval gates + drift-driven retrain + audit | Objective-hacking; un-auditable autonomy |

OA targets **L4**: automation with governance — the machine does the labor, humans approve at gates.

---

## The failure modes OA-MLOps is designed against
1. **Training-serving skew** → feature store with shared definitions.
2. **Silent data drift** → monitoring with drift detection + CT triggers.
3. **Un-auditable models** → registry + lineage + model cards.
4. **No rollback** → versioned artifacts + progressive delivery.
5. **Objective-hacking under autonomy** → evaluation gates + human approval + audit.
6. **Security afterthought** → zero-trust serving, RBAC on features/models.

---

## References (public)
- Sculley et al., "Hidden Technical Debt in Machine Learning Systems," NeurIPS 2015.
- Google Cloud, "MLOps: Continuous delivery and automation pipelines in machine learning."
- Feature stores: Feast project documentation.
- Experiment tracking / registry: MLflow project documentation.
- Drift & monitoring: Evidently AI documentation; "monitoring ML models in production" literature.
- Serving: KServe / Seldon Core project docs.

---

## Diagrams in this folder
- `assets/img-mlops-lifecycle.png` — the S⁶ MLOps lifecycle loop.
- `assets/img-mlops-failures.png` — the four failure modes and their fixes.
- `assets/img-mlops-maturity.png` — the L0–L4 maturity ladder.
