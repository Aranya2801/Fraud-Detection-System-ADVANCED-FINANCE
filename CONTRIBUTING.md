# Contributing

Thanks for considering a contribution to the Fraud Detection System. This
document covers how to get a dev environment running and the conventions
used across the codebase.

## Getting started

```bash
git clone https://github.com/<your-username>/Fraud-Detection-System-ADVANCED-FINANCE.git
cd Fraud-Detection-System-ADVANCED-FINANCE
bash scripts/setup.sh
```

That script generates the synthetic dataset, builds features, and trains the
model suite. See [docs/SETUP.md](docs/SETUP.md) for the full breakdown and
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for how the pieces fit together.

## Project layout

| Path | What lives here |
|---|---|
| `backend/` | FastAPI service: routes, auth, DB models, ML serving layer |
| `ml/` | Feature engineering, model training, graph fraud detection, explainability |
| `frontend/` | React + TypeScript + Tailwind dashboard |
| `datasets/` | Synthetic data generator, real-dataset download helper, processed output |
| `kafka/` | Optional real-time streaming producer/consumer |
| `docker/` | Dockerfiles + docker-compose for local/prod orchestration |
| `monitoring/` | Prometheus scrape config, Grafana dashboard provisioning |

## Development workflow

1. **Branch from `develop`** for features/fixes; `main` is the stable, deployable branch.
2. **Write or update tests** alongside any code change:
   - ML/data logic → `ml/tests/`
   - API/auth logic → `backend/tests/`
3. **Run the test suite locally** before opening a PR:
   ```bash
   pytest ml/tests -v
   cd backend && pytest -v
   cd frontend && npx tsc --noEmit && npm run build
   ```
4. **Lint**: `ruff check backend/app` for Python, `npm run lint` for the frontend.
5. Open a PR against `develop`. CI (`.github/workflows/ci.yml`) runs the same
   checks automatically.

## Code style

- **Python**: standard library type hints, `ruff` for linting, docstrings on
  every non-trivial module explaining *why* (not just what) a design choice
  was made — see `ml/src/graph/graph_fraud_detection.py` for the expected
  level of detail.
- **TypeScript**: strict mode is on (`tsconfig.json`). No `any` unless
  genuinely unavoidable (and then it should be commented).
- **Commits**: present-tense, scoped messages, e.g. `ml: fix mule-score false positives on low-degree nodes`.

## Adding a new fraud model

The ensemble is intentionally pluggable. To add a model:

1. Implement a `train_<name>()` function in `ml/src/models/train_models.py`
   following the existing pattern (returns a fitted model, gracefully
   skips if its dependency isn't installed).
2. Add it to the `weights` dict in both `train_models.py` and
   `backend/app/ml/fraud_scoring_service.py` (keep the two in sync — the
   metadata JSON written by training is the single source of truth the
   serving layer reads from, but the weight *keys* must match).
3. Add a test in `ml/tests/test_ml_pipeline.py` asserting it improves
   (or at least doesn't regress) AUC/AP on the held-out temporal split.

## Reporting bugs / requesting features

Open a GitHub issue with:
- What you expected vs. what happened
- Repro steps (ideally a minimal script against `ml/` or a curl against the API)
- Environment (OS, Python/Node version, Docker or bare-metal)

## Security issues

Do **not** open a public issue for security vulnerabilities — see
[SECURITY.md](SECURITY.md) for responsible disclosure.
