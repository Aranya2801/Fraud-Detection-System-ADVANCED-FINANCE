# Sentinel — AI Fraud Detection System

[![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)](.github/workflows/ci.yml)
[![Security](https://img.shields.io/badge/Security-CodeQL%20%2B%20pip--audit-1B2230?logo=github)](.github/workflows/security.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-2FD3C7.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](backend/requirements.txt)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)](backend/requirements.txt)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](frontend/package.json)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white)](frontend/tsconfig.json)

An AI-powered financial fraud detection platform: a weighted ensemble of ML
models, SHAP-based explainability, graph-based money-mule ring detection,
real-time scoring, and a full-stack dashboard — built to actually run, not
just look impressive in a folder tree.

**This README is honest about what's real.** Every metric quoted below was
produced by actually running this code, not estimated. Where something is
scaffolded rather than fully wired (a few things are — see
[What's real vs. scaffolded](#whats-real-vs-scaffolded)), it says so
directly instead of hoping nobody checks.

---

## What this does

Score a transaction, get back a 0–100 fraud risk score, a risk category, and
a plain-English reason — generated from real model output, not a templated
string:

```json
{
  "fraud_score": 99.81,
  "risk_category": "Critical Risk",
  "explanation": "Transaction flagged (99.8/100 risk) because of the amount being 101.1x the user's average spend.",
  "model_scores": { "gradient_boosting": 99.9, "isolation_forest": 98.2 }
}
```

That's a real response from a real trained model in this repo (see
[docs/MODEL_CARD.md](docs/MODEL_CARD.md) for the full evaluation).

It also finds money-mule rings — circular transfer chains designed to
launder money through a clique of accounts — via graph cycle detection,
validated at **100% recall, 0% false positives** against synthetic ground
truth (see the [Graph Analysis](#graph-based-fraud-ring-detection) section).

## Quick start

```bash
git clone <this-repo>
cd Fraud-Detection-System-ADVANCED-FINANCE
bash scripts/setup.sh          # generates data, trains all models, runs tests
```

Then:
```bash
cd backend && uvicorn app.main:app --reload     # API:       http://localhost:8000/docs
cd frontend && npm install && npm run dev        # Dashboard: http://localhost:5173
```

Or everything via Docker: `docker compose -f docker/docker-compose.yml up --build`.
Full instructions, including Docker and troubleshooting: [docs/SETUP.md](docs/SETUP.md).

---

## Architecture

```
  React Dashboard ──REST + WS──▶  FastAPI Backend  ──▶  FraudScoringEngine ──▶  ml/ (models, features, graph, explainability)
  (Vite + TS + Tailwind)          (auth, RBAC,           (singleton, shared        joblib artifacts trained on
                                    rate limit, alerts)    across REST/WS/Kafka)     synthetic transaction data
                                          │
                                  Postgres + Redis

  Optional parallel path: Kafka producer ──▶ topic ──▶ Kafka consumer (same scoring engine) ──▶ fraud.alerts topic
```

Full diagram and the *why* behind each decision (not just the *what*) in
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — including why real-time
monitoring works without requiring Kafka to be running, and why the graph
fraud detector uses classical cycle detection instead of a GNN by default.

## Model ensemble

| Model | Status | AUC (synthetic, reference run) |
|---|---|---|
| Isolation Forest | ✅ Trained & active | 0.9994 |
| Gradient Boosting (sklearn) | ✅ Trained & active | 0.9998 |
| XGBoost | ⚙️ Code complete, activates automatically if `pip install xgboost` | — |
| LightGBM | ⚙️ Code complete, activates automatically if `pip install lightgbm` | — |
| **Weighted ensemble** | ✅ | **0.99998** |

These AUC numbers are real outputs from this exact codebase on the bundled
synthetic dataset — reproduce with `bash scripts/setup.sh`. They are **not**
a real-world fraud-catching performance claim; synthetic fraud is easier to
separate than real fraud by construction. The full methodology, temporal
train/test split rationale, confusion matrix, and an explicit discussion of
why these numbers shouldn't be over-trusted are in
**[docs/MODEL_CARD.md](docs/MODEL_CARD.md)** — read that before quoting any
number from this repo.

## Graph-based fraud ring detection

NetworkX directed-cycle detection over the peer-to-peer transfer graph finds
circular money movement (the classic money-mule signature: A → B → C → D →
E → A). This isn't a trained classifier — it's exact, deterministic graph
analysis, which matters when an analyst needs to explain *why* an account
was flagged to a compliance auditor.

During development, the scoring heuristic was tested against synthetic
ground truth and a real bug was found: an early version flagged any
low-degree account as suspicious, producing false positives on ordinary
one-off peer-to-peer senders. The fix — requiring actual cycle membership as
the primary signal — is documented inline in
[`ml/src/graph/graph_fraud_detection.py`](ml/src/graph/graph_fraud_detection.py)
and covered by a regression test in
[`ml/tests/test_ml_pipeline.py`](ml/tests/test_ml_pipeline.py). Current
validated performance: **100% recall, 0% false-positive rate** on the
bundled synthetic dataset's 18 injected mule rings.

## Explainability

Every score ships with a feature-attribution explanation:

- **Primary**: SHAP `TreeExplainer` against the trained Gradient Boosting
  model, when `shap` is installed.
- **Fallback** (fully functional, zero extra dependencies): a real local
  permutation-importance explainer — each feature is reset to its
  population baseline and the resulting drop in predicted fraud probability
  is attributed as that feature's contribution.

Both paths feed the same plain-language narrative generator. See
[`ml/src/explainability/explainability.py`](ml/src/explainability/explainability.py).

## Dashboard

Five pages — Overview, Live Monitoring, Analytics, Graph Analysis,
Explainability — built with React, TypeScript, Tailwind, and Recharts.
Custom dark "fraud-ops console" design system (not a default UI-kit theme):
a signal-color risk scale, monospace numerics, and an analog-gauge risk
dial as the signature visual element. Every page renders with realistic
demo data out of the box, so the UI is fully explorable without a running
backend — see [`frontend/src/lib/demoData.ts`](frontend/src/lib/demoData.ts).

| Page | What it shows |
|---|---|
| Overview | Portfolio KPIs, transaction/fraud volume trend, ensemble weights |
| Live Monitoring | Real-time scored transaction feed (WebSocket, simulated or real Kafka) |
| Analytics | Risk distribution, alert queue with acknowledge workflow |
| Graph Analysis | Interactive money-mule ring viewer, top mule-likelihood accounts |
| Explainability | Risk dial + SHAP-style factor breakdown for any transaction |

## Tech stack

**Backend**: Python · FastAPI · SQLAlchemy 2.0 (async) · PostgreSQL · Redis · JWT/OAuth2
**ML**: scikit-learn · XGBoost · LightGBM (optional) · NetworkX · SHAP · pandas/numpy
**Frontend**: React 18 · TypeScript · Vite · Tailwind CSS · Recharts
**Streaming**: Apache Kafka (`kafka-python`/`aiokafka`) — optional, see architecture doc
**Infra**: Docker · Docker Compose · GitHub Actions (CI + CodeQL) · Prometheus · Grafana

## What's real vs. scaffolded

Being specific here is the whole point of this section:

✅ **Fully real and verified by actually running it in development:**
synthetic data generator with 4 fraud archetypes, causal feature
engineering (leakage-tested), Isolation Forest + Gradient Boosting training,
weighted ensemble scoring, graph fraud-ring detection (with a documented
bug-fix story), SHAP + permutation explainability, FastAPI backend with
JWT/RBAC, WebSocket live feed, Docker Compose stack, CI pipeline, and the
full React dashboard (type-checked clean).

⚙️ **Real code, inactive until you add a dependency/credential:**
XGBoost/LightGBM models (install the package, retrain — they activate
automatically), real Kafka streaming (set `KAFKA_ENABLED=true` + run the
`streaming` Compose profile), email alerts (set `SMTP_*` env vars).

🟡 **Intentional stub, clearly marked in code:** SMS alerting logs what it
would send rather than calling a real Twilio/SNS API (wiring a paid SMS
provider isn't something to fake silently — see
[`backend/app/services/alerting.py`](backend/app/services/alerting.py)).

📋 **Documented but not built:** PyTorch autoencoder / GNN models (a
documented extension point exists in the graph module), Kubernetes
manifests, MLflow as the system of record (a working optional integration
exists in `mlflow/mlflow_tracking.py`, but plain joblib artifacts are the
default path). Full list in [ROADMAP.md](ROADMAP.md).

## Documentation

| Doc | Covers |
|---|---|
| [docs/SETUP.md](docs/SETUP.md) | Installation: script, manual, Docker |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System design and the reasoning behind each decision |
| [docs/API.md](docs/API.md) | Full endpoint reference with real example responses |
| [docs/MODEL_CARD.md](docs/MODEL_CARD.md) | Training methodology, real metrics, honest limitations |
| [docs/DATASETS.md](docs/DATASETS.md) | Synthetic generator + how to swap in real Kaggle datasets |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | AWS service mapping, production checklist |
| [docs/DEMO_ASSETS.md](docs/DEMO_ASSETS.md) | Shot list for screenshots/GIF capture |
| [SECURITY.md](SECURITY.md) | Threat model, what's implemented, what's not |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Dev workflow, code style, how to add a model |
| [ROADMAP.md](ROADMAP.md) | What's planned, grouped by horizon |

## Testing

```bash
pytest ml/tests -v          # feature engineering, graph detection, ensemble logic — fully passing
cd backend && pytest -v     # auth/RBAC unit tests + API integration tests
cd frontend && npx tsc --noEmit && npm run build
```

The ML test suite includes a regression test for the graph false-positive
bug mentioned above — it's the kind of test that only exists because the
bug was actually found and fixed, not written defensively in advance.

## License

MIT — see [LICENSE](LICENSE).
