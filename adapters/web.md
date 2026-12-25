# Web & Backend Adapter (`daglet`)

## Detection Signals
- `package.json` (Next.js, Vite, React, NestJS, Express)
- `composer.json` (Laravel, Symfony)
- `pyproject.toml` / `requirements.txt` (FastAPI, Django, Flask)
- `go.mod`, `Cargo.toml`, `Dockerfile`, `docker-compose.yml`

## Default Graph Topology
`trigger (push/PR)` -> `lint-and-test (tier-1x)` -> `build-image (tier-1x)` -> `deploy-staging/prod (tier-1x)` -> `healthcheck`

## Required Checks
- Apply `WEB-01`, `WEB-02`, `WEB-03` alongside `global-rules.md`.
- Prefer multi-stage Docker builds and GHCR (`ghcr.io`) for image registries.
