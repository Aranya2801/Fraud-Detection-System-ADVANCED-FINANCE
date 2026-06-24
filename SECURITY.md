# Security Policy

## Reporting a vulnerability

If you discover a security vulnerability in this project, please report it
privately rather than opening a public GitHub issue:

- Open a [GitHub Security Advisory](../../security/advisories/new) on this
  repository (preferred), or
- Email the maintainer listed on the repository's profile page.

Please include: a description of the issue, steps to reproduce, and the
potential impact. We aim to acknowledge reports within 5 business days.

## Supported versions

| Version | Supported |
|---|---|
| `main` (latest) | ✅ |
| Older tags | ❌ |

This is an actively developed reference project rather than a long-term-support
product; only the latest `main` branch receives fixes.

## Security measures implemented

This section is intentionally specific about what's actually in place, not
a generic checklist:

- **Authentication**: JWT (HS256) via `python-jose`, issued on login,
  validated on every protected route (`backend/app/core/security.py`,
  `backend/app/core/deps.py`).
- **Password storage**: bcrypt via `passlib`, never stored or logged in
  plaintext.
- **Role-based access control**: three roles (`admin` > `analyst` >
  `auditor`) with a strict hierarchy enforced server-side on every mutating
  endpoint via `require_role()` — verified with unit tests in
  `backend/tests/test_security.py`.
- **Rate limiting**: sliding-window limiter backed by Redis
  (`backend/app/core/rate_limit.py`), with an in-process fallback when Redis
  is unreachable. **Caveat**: the in-process fallback does not share state
  across multiple worker processes — if you run more than one Uvicorn/Gunicorn
  worker without Redis, each worker enforces its own independent limit. Use
  Redis in any multi-worker deployment.
- **Audit logging**: an `AuditLog` table (`backend/app/models/database.py`)
  is provisioned for recording sensitive actions; wiring it into every route
  is tracked in [ROADMAP.md](ROADMAP.md) and is not yet complete on every
  endpoint — don't rely on it for compliance today without extending it.
- **Input validation**: Pydantic v2 schemas validate every request body
  (e.g. transaction `amount` must be positive and under a sanity ceiling —
  see `backend/app/schemas/schemas.py`).
- **CORS**: explicit allow-list (`CORS_ORIGINS` in config), not a wildcard.
- **Secrets**: read from environment variables / `.env` (gitignored), never
  hardcoded. `SECRET_KEY`'s shipped default is clearly marked
  "change-me-in-production" and must be rotated before any real deployment.

## Known limitations / things NOT to assume

Being direct about gaps matters more than looking complete:

- **No HTTPS termination is configured in `docker-compose.yml`.** Put this
  behind a reverse proxy (nginx, Caddy, or a cloud load balancer) with TLS
  before exposing it beyond localhost.
- **The SMS alert path is a logging stub**, not a real Twilio/SNS
  integration (see `backend/app/services/alerting.py`) — don't assume
  critical alerts are reaching anyone's phone until you wire in a real
  provider.
- **The synthetic dataset is not real financial data.** Model metrics
  reported in `docs/MODEL_CARD.md` reflect performance on synthetic,
  cleanly-separable fraud patterns and will not transfer directly to
  production fraud rates — see that document for the full caveat.
- **No automated secret scanning is configured beyond CodeQL** (see
  `.github/workflows/security.yml`); consider adding `gitleaks` or GitHub's
  native secret scanning if this becomes a real deployment.
- **JWT tokens are not currently revocable** (no server-side denylist) —
  a stolen token remains valid until expiry (`ACCESS_TOKEN_EXPIRE_MINUTES`,
  default 60 minutes). For production use, add a Redis-backed denylist on
  logout/compromise.

## Dependency scanning

`.github/workflows/security.yml` runs CodeQL (Python + TypeScript) on every
push/PR and a weekly `pip-audit` scan. Dependabot can be enabled in repo
settings for automated dependency PRs (not enabled by default in this
template — add a `.github/dependabot.yml` if you want it).
