# CLAUDE.md — Project context for CarbonCoach

## What we're building
CarbonCoach: an AI carbon-footprint assistant for the "urban daily commuter" persona.
It does Understand → Track → Reduce, with a what-if simulator, a 90-day reduction
roadmap, "show the math" explainability, and Gemini insights with a deterministic fallback.

## HARD RULES (a violation = disqualification)
- Repo MUST stay under 10 MB. Never commit node_modules, dist, .venv, __pycache__, build output.
- Public repo, single branch (main) only. Do not create other branches.
- The app MUST run locally with NO cloud credentials and NO API key (graceful fallback).
- Every external call (Gemini, Firestore, Pub/Sub) is wrapped in try/except and is optional.

## Stack
- Frontend: React 18 + TypeScript (strict) + Vite + Zustand + Recharts. Tests: Vitest.
- Backend: Python 3.11 + FastAPI + Pydantic v2 + SlowAPI. Tests: pytest.
- AI: Gemini 1.5 Flash (temperature 0.4, JSON output, schema-validated, repair+retry).
- Cloud (optional, for deploy): Cloud Run, Cloud Build, Secret Manager, Firestore, Pub/Sub, BigQuery.

## Layout
backend/app/{main.py,schemas.py,config.py,carbon_engine/,insight_engine/}
frontend/src/{store.ts,api.ts,components/}
.github/workflows/ci.yml, Dockerfile, cloudbuild.yaml, README.md

## Quality bar
- carbon_engine is PURE (no I/O) and fully unit-tested.
- WCAG 2.1 AA, verified with axe-core in CI.
- Zero PII: history keyed by a client-generated random device UUID.
- Strict input validation, CORS allowlist, rate limiting, secrets only from env/Secret Manager.

## Working style
- Build in the phases I give you. After each phase: run tests, then commit and push.
- Keep diffs small and readable. Ask before adding any new dependency.
