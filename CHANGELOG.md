# Changelog

All notable changes to this project are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.0.0] — 2026-06-20

### Added

- Synthetic transaction data generator with four injected fraud archetypes:
  card testing, account takeover, money-mule rings, synthetic identity
  (`datasets/scripts/generate_synthetic_dataset.py`).
- Causal feature engineering pipeline (velocity windows, expanding z-scores)
  with leakage tests (`ml/src/features/`, `ml/tests/`).
- Model suite: Isolation Forest + Gradient Boosting (trained and verified in
  this environment), with XGBoost/LightGBM code paths that activate
  automatically when those packages are installed.
- Weighted ensemble scoring with calibrated 0–100 risk score and 5-tier
  risk categories (Safe → Critical Risk).
- Graph-based fraud ring detection via NetworkX directed-cycle analysis,
  validated at 100% recall / 0% false-positive rate against synthetic
  ground truth (`ml/src/graph/`).
- Explainability layer: SHAP TreeExplainer with a fully-functional
  permutation-importance fallback when `shap` isn't installed
  (`ml/src/explainability/`).
- FastAPI backend: JWT auth, RBAC (admin/analyst/auditor), rate limiting,
  single + batch (CSV/XLSX) transaction scoring, alerting (email real,
  SMS mocked), graph analytics endpoints, Prometheus metrics.
- WebSocket-based live transaction feed (simulation by default; real Kafka
  consumer relay available via `KAFKA_ENABLED=true`).
- Optional Kafka producer/consumer for real streaming deployments.
- React + TypeScript + Tailwind dashboard: Overview, Live Monitoring,
  Analytics, Graph Analysis, Explainability pages.
- Docker Compose stack: Postgres, Redis, backend, frontend, Prometheus,
  Grafana, plus an opt-in `streaming` profile for Kafka/Zookeeper.
- GitHub Actions CI (lint, test, build) and a CodeQL/pip-audit security
  workflow.

### Known limitations (see [SECURITY.md](SECURITY.md) and [ROADMAP.md](ROADMAP.md))

- SMS alerting is a logging stub, not a wired Twilio/SNS integration.
- Audit logging table exists but isn't yet called from every route.
- Reported model metrics reflect synthetic data, not real-world fraud rates.
- No autoencoder / GNN model is active by default (PyTorch is a heavy
  optional dependency); the graph module's classical cycle-detection
  approach is the production path, with a documented GNN extension point.

## [Unreleased]

See [ROADMAP.md](ROADMAP.md) for planned work.
