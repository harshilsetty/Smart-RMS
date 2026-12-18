# Smart RMS

**An industry-grade, human-in-the-loop AI Operations & Service Request Resolution Platform that helps operations staff triage, redact PII, retrieve policy evidence, draft grounded responses, and govern ML models with full human oversight.**

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?style=flat-square)
![React](https://img.shields.io/badge/React-18%2B-61DAFB?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-5%2B-3178C6?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Release](https://img.shields.io/badge/Release-v1.0.0-purple?style=flat-square)

> **Core Principle:** *AI Assists. Humans Decide.*  
> *Note: This repository ships with synthetic seed datasets, mock institutional adapters (`MockRMSAdapter`), and deterministic fallback providers for safe local evaluation and development.*

---

## Live Demo

![Smart RMS Live Demo](docs/media/demo-preview.gif)

**[Watch Full Walkthrough Video (MP4)](docs/media/demo-walkthrough.mp4)**

---

## Overview & Problem Space

High-volume administrative and service operations teams process hundreds of unstructured requests daily across finance, IT, facilities, examination, and policy-governed desks. Manual triage creates severe operational bottlenecks:

- **Routing Ambiguity:** Multi-issue requests frequently bounce between departments, inflating resolution times.
- **Policy Verification Burden:** Operators must cross-check shifting regulations and statutory clauses before issuing official replies.
- **Privacy & Compliance Risk:** Raw submissions contain sensitive identifiers (transaction IDs, phone numbers, registration numbers, emails) that must never leak to external LLMs or vector indexes.
- **Autonomous AI Risk:** Unconstrained chatbots risk fabricating exceptions or making unauthorized commitments.

**Smart RMS** resolves this by placing a deterministic privacy perimeter, tiered NLP triage engine, grounded RAG retriever, and claim-verification guardrail in front of a human-reviewed **Staff Copilot**. Every resolution draft is traceable to approved policy clauses and requires explicit operator approval before dispatch.

---

## System Architecture

![Smart RMS System Architecture](docs/media/Smart_RMS_Architecture.png)

### End-to-End Resolution Pipeline

1. **Ingestion & Adapter Boundary:** Abstracts upstream service portals via `UniversitySystemAdapter` (currently backed by `MockRMSAdapter` for synthetic workflows).
2. **Privacy & PII Redaction Perimeter:** `PIIDetector` and `PIIRedactor` scrub registration numbers, phone numbers, emails, transaction IDs, MAC addresses, and national IDs into `[REDACTED_*]` placeholders before NLP, RAG, or LLM invocation, while preserving authorized staff access through an ephemeral session vault.
3. **Tiered NLP Triage Engine:** Extracts intent, target department, operational priority (`LOW`–`CRITICAL`), temporal urgency (`LOW`–`IMMEDIATE`), structured domain entities, and ambiguity/confidence signals using `TF-IDF + Calibrated Linear SVM` (with `SentenceTransformer`, `TF-IDF + Logistic Regression`, and deterministic rule fallbacks).
4. **Grounded Policy RAG:** Hybrid semantic and lexical retrieval over versioned, clause-preserving policy chunks in ChromaDB / local vector stores, enforcing a strict **No-Source → No-Answer** refusal guardrail.
5. **Copilot Draft & Claim Grounding:** Generates editable resolution drafts and checks atomic claims against retrieved evidence, surfacing `INSUFFICIENT_EVIDENCE` or contradiction flags directly to the operator.
6. **Human-in-the-Loop Desk & SLA Workflow:** Enforces a strict finite state machine (`NEW` → `INGESTED` → `ANALYZED` → `ROUTED` → `STAFF_REVIEW` → `RESOLVED` → `CLOSED`), SLA risk tracking (`ON_TRACK`, `AT_RISK`, `BREACHED`), escalations, and an append-only audit trail.
7. **Active Learning & Model Registry:** Captures human overrides as candidate feedback events for offline validation, contamination-checked challenger training, and manual `PRODUCTION` / `CHALLENGER` / `ARCHIVED` promotion.

---

## Product Gallery

| Staff Workstation & Routing | Privacy & PII Redaction |
| :---: | :---: |
| ![Staff Workstation and Routing](docs/media/01_staff_workstation_routing.png) | ![PII Redaction View](docs/media/02_pii_redaction_view.png) |
| *Queue triage, NLP intent/department extraction, entity chips, explainability evidence, and RAG citations.* | *Automated PII scrubbing at the AI perimeter with authorized staff-vault inspection.* |

| RAG Copilot & Grounding Guardrail | Operations Analytics & SLA |
| :---: | :---: |
| ![RAG Copilot and Claim Grounding](docs/media/03_rag_copilot_grounding_hitl.png) | ![Operations Analytics and SLA](docs/media/04_operations_analytics_sla.png) |
| *Mandatory human review editor with claim grounding verification and explicit approval controls.* | *Departmental workload distribution, SLA status, resolution latency, and PII redaction telemetry.* |

| NLP Evaluation Dashboard | Active Learning & Model Registry |
| :---: | :---: |
| ![NLP Evaluation Dashboard](docs/media/05_nlp_evaluation_dashboard.png) | ![Active Learning and Model Registry](docs/media/06_active_learning_registry.png) |
| *Runtime benchmark metrics, review trigger rates, no-source adherence, and error analysis.* | *High-value AI review queue, feedback validation metrics, and model lifecycle governance.* |

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend API** | Python 3.10+, FastAPI, Pydantic, Uvicorn |
| **Frontend UI** | React 18+, TypeScript 5+, Vite, Tailwind CSS |
| **ML & NLP** | Scikit-Learn (`TF-IDF`, `LinearSVC`, `LogisticRegression`), SentenceTransformers, Joblib |
| **RAG & Vector Search** | ChromaDB, `LocalVectorStore`, clause-aware `SemanticDocumentChunker` |
| **Testing & CI** | Pytest, GitHub Actions, Vite production builds |
| **Containers** | Docker, Docker Compose |

---

## Benchmark & Evaluation Snapshot

> *All metrics below were measured on the included synthetic evaluation datasets in controlled local runs and reflect benchmark behavior rather than live production performance.*

- **NLP Classification & Routing (`evaluation_rms.json`, 60 balanced synthetic tickets):** 95.0% intent accuracy, 100.0% department routing accuracy, 88.33% priority accuracy.
- **Model Comparison (`split_test.json`, frozen stratified split):** `TF-IDF + Calibrated Linear SVM` achieved 100.00% split accuracy (1.0000 Macro F1) at 1.81 ms P95 latency, outperforming deterministic and baseline models in calibration (`ECE: 0.1634`).
- **RAG Policy Retrieval:** 94.64% Precision@1, 100.0% Recall@3, 0.9732 MRR, and 100.0% no-source refusal adherence.
- **500-Ticket End-to-End Copilot Benchmark:** 180.18 tickets/sec throughput, 9.648 ms P95 latency, 0 autonomous dispatches.

---

## Repository Structure

```text
Smart-RMS/
├── .github/
│   ├── ISSUE_TEMPLATE/         # Bug & feature issue templates
│   ├── workflows/ci.yml        # Automated CI pipeline
│   └── pull_request_template.md
├── backend/
│   ├── app/
│   │   ├── ai/                 # AI provider abstractions (Gemini & Mock)
│   │   ├── api/v1/endpoints/   # REST routes (RMS, NLP, RAG, analytics, active learning, models)
│   │   ├── grounding/          # Claim extraction, evidence matching & NLI verification
│   │   ├── integrations/       # Institutional adapter interfaces & MockRMSAdapter
│   │   ├── nlp/                # Classifiers, entity extraction, preprocessing & models
│   │   ├── privacy/            # PII detection, redaction & policy validation
│   │   ├── rag/                # Chunker, embeddings, ChromaDB & local vector store
│   │   ├── schemas/            # Canonical Pydantic contracts
│   │   ├── services/           # RMS, active learning & model registry services
│   │   ├── telemetry/          # Operational telemetry service
│   │   ├── workflows/          # Finite-state ticket workflow & SLA engine
│   │   ├── config.py
│   │   └── main.py
│   ├── ml/                     # Challenger evaluation & feedback retraining pipelines
│   ├── tests/                  # Automated backend unit & integration suite
│   ├── Dockerfile
│   ├── pytest.ini
│   └── requirements.txt
├── data/
│   ├── knowledge-base/         # Synthetic policy corpus documentation
│   └── mock/                   # Synthetic tickets, departments, users & knowledge fixtures
├── docs/
│   ├── media/                  # Demo GIF/MP4, architecture diagram & UI screenshots
│   ├── active-learning/        # Active learning & governance implementation reports
│   ├── api/                    # REST API overview
│   ├── architecture/           # System, AI pipeline, RAG, privacy & integration blueprints
│   ├── copilot/                # Copilot architecture, human review & safety specs
│   ├── decisions/              # Architecture Decision Records (ADR-001)
│   ├── evaluation/             # NLP evaluation notes
│   ├── grounding/              # Claim grounding documentation
│   ├── ml/                     # ML benchmarks & model comparison
│   ├── nlp/                    # Classification, taxonomy, confidence & entity specs
│   ├── operations/             # Lifecycle, SLA, escalation & audit trail specs
│   ├── product/                # Product overview, roles, user stories & roadmap
│   ├── rag/                    # Chunking, ingestion, retrieval & grounding docs
│   └── README.md               # Full documentation index
├── evaluation/
│   ├── confusion_matrices/     # Stored model confusion matrices
│   ├── datasets/               # Frozen train/test splits & claim grounding datasets
│   ├── metrics/                # Classification, retrieval, routing & grounding metrics
│   ├── reports/                # Benchmark & readiness reports
│   └── results/                # Serialized evaluation outputs
├── feedback/                   # Local store for active-learning overrides & telemetry
├── frontend/
│   ├── src/
│   │   ├── components/         # TicketQueue, TicketDetail, AIAnalysisCard, RAGSourcesCard, ResponseDraftCard
│   │   ├── pages/              # Dashboard, Analytics, Evaluation, ActiveLearning
│   │   ├── services/           # API client
│   │   └── types/              # TypeScript domain contracts
│   ├── Dockerfile
│   ├── package.json
│   └── vite.config.ts
├── ml/                         # Offline dataset prep, training, evaluation & model artifacts
├── scripts/                    # Dataset generation, knowledge ingestion, benchmarks & health checks
├── .env.example
├── CONTRIBUTING.md
├── docker-compose.yml
├── LICENSE
├── Makefile
└── SECURITY.md
```

---

## Quick Start

### Option 1: Docker Compose

```bash
git clone https://github.com/harshilsetty/Smart-RMS.git
cd Smart-RMS
cp .env.example .env
docker-compose up --build
```

- **Frontend UI:** `http://localhost:5173`
- **Backend API & Swagger Docs:** `http://localhost:8000/docs`
- **Readiness Probe:** `http://localhost:8000/ready`

*(Add `--profile storage` to `docker-compose` to launch optional ChromaDB and PostgreSQL containers.)*

### Option 2: Local Development

**1. Configure environment**
```bash
git clone https://github.com/harshilsetty/Smart-RMS.git
cd Smart-RMS
cp .env.example .env
```

**2. Run Backend**
```bash
cd backend
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

**3. Run Frontend**
```bash
cd frontend
npm install
npm run dev
```

### Makefile Workflows

```bash
make install            # Install backend and frontend dependencies
make seed               # Seed and validate synthetic RMS data
make dev-backend        # Run FastAPI backend on port 8000
make dev-frontend       # Run Vite frontend on port 5173
make test               # Run backend pytest suite
make ml-train           # Prepare dataset and train ML classifiers
make ml-benchmark       # Evaluate trained ML models
make copilot-benchmark  # Run 500-ticket end-to-end copilot benchmark
make health             # Check local API health
```

---

## REST API Overview

Interactive OpenAPI / Swagger documentation is available at `http://localhost:8000/docs` when the backend is running.

| Area | Prefix / Route | Purpose |
| :--- | :--- | :--- |
| **Readiness** | `/ready` | Startup validation for adapter, AI provider, and vector store configuration |
| **RMS Operations** | `/api/v1/rms` | Ticket ingestion, triage, staff assignment, override, escalation, and resolution |
| **NLP Intelligence** | `/api/v1/nlp` | Intent, department, priority, urgency, and entity analysis |
| **Knowledge & RAG** | `/api/v1/knowledge` | Policy document ingestion and grounded retrieval queries |
| **Departments** | `/api/v1/departments` | Department taxonomy and SLA policies |
| **Analytics** | `/api/v1/analytics` | Workload distribution, SLA compliance, and PII redaction telemetry |
| **Evaluation** | `/api/v1/evaluation` | Runtime NLP and retrieval evaluation summaries |
| **Active Learning** | `/api/v1/active-learning` | Staff override review queue and feedback validation |
| **Model Registry** | `/api/v1/models` | Challenger comparison, manual promotion, and rollback |

---

## Development & Verification

```bash
# Validate synthetic datasets
python scripts/seed_mock_data.py

# Run backend test suite
cd backend
pytest tests/ -v

# Verify frontend production bundle
cd ../frontend
npm run build
```

---

## Security & Governance

- **Human-in-the-Loop Enforcement:** High-impact decisions (financial refunds, grade/attendance adjustments, disciplinary actions, sensitive disclosures) never execute autonomously.
- **No-Source → No-Answer:** Draft generation halts with `INSUFFICIENT_EVIDENCE` when authoritative policy support is unavailable.
- **Synthetic Data Policy:** Never commit real user records, API keys, or production credentials. See [SECURITY.md](SECURITY.md) for full disclosure and RBAC guidelines.
- **Documentation Index:** Explore detailed architecture blueprints and evaluation reports in [docs/README.md](docs/README.md).

---

## Contributing & License

Contributions are welcome — please review [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.  
Released under the [MIT License](LICENSE).
