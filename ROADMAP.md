# Roadmap

A realistic view of what's next, grouped by horizon. PRs welcome on any of these.

## Near-term (hardening what exists)

- [ ] Wire `AuditLog` writes into every state-changing route (currently the
      table exists but isn't populated automatically — see SECURITY.md).
- [ ] Add a JWT denylist (Redis-backed) so tokens can be revoked before
      natural expiry.
- [ ] Replace the SMS alerting stub with a real Twilio integration behind a
      feature flag.
- [ ] Add Alembic migration scripts instead of `create_all()` at startup,
      for safer schema evolution in production.
- [ ] Expand backend test coverage toward the 90% target stated in the
      original project brief — current coverage is strong on the ML
      pipeline (`ml/tests/`) and the auth/RBAC logic, lighter on the
      batch-upload and graph-analytics routes.

## Mid-term (model quality)

- [ ] Benchmark against real public datasets (Kaggle Credit Card Fraud,
      IEEE-CIS, PaySim — see `docs/DATASETS.md`) instead of synthetic data
      only, and publish honest before/after metrics in `docs/MODEL_CARD.md`.
- [ ] Add a PyTorch deep autoencoder anomaly-detection model as a fifth
      ensemble member (the brief's "Model 4"); deferred so far because it's
      a heavier dependency than the rest of the stack and needs its own
      training-stability tuning to be worth shipping rather than just
      checking a box.
- [ ] Add SMOTE / cost-sensitive learning comparison against the current
      `class_weight='balanced'` approach, with results written up rather
      than silently swapped in.
- [ ] Model monitoring: drift detection on the live feature distributions
      (Evidently AI or a custom KS-test job), surfaced in Grafana.

## Longer-term (architecture)

- [ ] GraphSAGE/GAT-based GNN fraud scorer using PyTorch Geometric, as
      sketched in `ml/src/graph/graph_fraud_detection.py`'s extension-point
      comment — would replace/augment the classical cycle-detection
      approach for catching subtler, non-cyclic ring structures.
- [ ] MLflow experiment tracking + model registry wired into
      `train_models.py` (currently artifacts are plain `joblib` files;
      MLflow folders are scaffolded but not yet the source of truth).
- [ ] DVC for dataset/model versioning once real (non-synthetic) training
      data is in regular use.
- [ ] Multi-tenancy: per-institution data isolation if this were to move
      beyond a single-bank deployment model.
- [ ] Kubernetes manifests (`deployment/k8s/`) for production orchestration,
      beyond the current Docker Compose setup which is appropriately scoped
      for single-host / small-team deployments.

## Explicitly out of scope (for now)

- Real-money payment processing integration — this is a fraud *scoring*
  system, not a payments platform; it doesn't move money.
- Mobile native apps — the dashboard is a responsive web app.
