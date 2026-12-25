---
name: daglet-onboard
description: Zero-friction CI/CD onboarding and cross-team pipeline standardization powered by daglet for GitHub Actions, GitLab CI, Docker/VPS, and Cloud Native targets.
version: 1.0.0
---

# daglet-onboard — CI/CD Onboarding & Standardization

## 0. Security Boundary (Mandatory)
- Inherit all core `daglet` boundaries (`SEC-04` No Secret Leakage, `SEC-08` Passive Data Only).
- Never read or echo values from `.env`, `*.pem`, `*.key`, `*.keystore`, `*.p12`, or `credentials.json`.
- Never overwrite active `.github/workflows/*.yml` or `.gitlab-ci.yml` without explicit user confirmation.

## 1. Purpose & When to Use
Use when:
- Onboarding a new repository (single-app or monorepo) to standardized CI/CD.
- Helping an engineer understand an unfamiliar repo's existing pipeline without reading hundreds of lines of YAML.
- Standardizing multi-team stacks (Web, Backend, Mobile, Desktop) across GitHub Actions, GitLab CI, Docker/VPS, or Cloud Native (Kubernetes, Cloud Run, Vercel).

## 2. Step-by-Step Workflow

### Step 1: Run `daglet` Audit Baseline
- Execute `daglet` discovery (`audit` mode) to produce or refresh `.daglet/daglet-graph.json` and `.daglet/SECRETS_MATRIX.md`.
- Identify:
  - `repo_type` (`single-app` | `monorepo`)
  - `detected_platforms` (`web`, `backend`, `mobile`, `desktop`, `generic`)
  - Target CI engine (`github-actions` | `gitlab-ci`) and deploy target (`vps-docker` | `self-hosted` | `k8s` | `cloud-run` | `vercel`).

### Step 2: Generate Local CI Profile (`.github/ci-profile.yml` or `.daglet/ci-profile.yml`)
- Draft a minimal, human-readable profile matching `examples/ci-profile.example.yml`:
  - `app_name`, `repo_type`, `ci_engine`, `deploy_target`, `environments` (`staging`, `production`), and `healthcheck_url`.
- Flag any `MISSING` inputs explicitly instead of guessing production URLs, registry names, or cluster contexts.

### Step 3: Scaffold Platform-Aligned Pipeline
Generate hardened starter workflows under `.daglet/workflows/`:
- **GitHub Actions**: Full SHA-pinned actions (`SEC-05`), explicit `permissions: contents: read` (`SEC-02`), `concurrency:` (`OPT-01`), `timeout-minutes` (`OPT-02`), and `paths:` filters (`REL-01`).
- **GitLab CI**: `.gitlab-ci.yml` draft using `rules:changes` for blast radius, `interruptible: true` for concurrency, `timeout:` guardrails, and protected environment variables.
- **Docker / VPS / Self-Hosted**: Multi-stage Docker build, registry push (GHCR/GitLab Registry), SSH/agent deploy using `$RUNNER_TEMP` key cleanup (`SEC-03`), and post-deploy healthcheck (`WEB-02`).
- **Cloud Native (K8s / Cloud Run / Vercel)**: OIDC federation preferred over static keys (`SEC-01`), preview deploys on PR, and manual approval gates for production (`WEB-03`).

### Step 4: Output `PIPELINE_RUNBOOK.md`
Produce `.daglet/PIPELINE_RUNBOOK.md` following `templates/pipeline-runbook.md` for engineers joining the repo:
1. **Architecture at a Glance**: Embed the `daglet` Mermaid diagram.
2. **How to Trigger**: Exact branch, tag, and PR conventions.
3. **Required Secrets & Setup**: Reference `SECRETS_MATRIX.md` with where to configure each secret (GitHub Environments / GitLab CI Variables).
4. **Local Parity**: Exact commands (`Makefile` / `npm` / `go` / `docker`) to reproduce CI checks locally before pushing.

---
<sub>Companion skill for daglet · spec by gosade</sub>
