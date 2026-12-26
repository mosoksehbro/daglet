---
name: daglet-migrate
description: Safe CI/CD platform migration (GitLab CI, Jenkins, Bitbucket, CircleCI <-> GitHub Actions) using daglet-graph.json as a neutral intermediate representation.
version: 1.1.0
---

# daglet-migrate — Cross-Platform CI/CD Migration

## 0. Security Boundary (Mandatory)
- Inherit all core `daglet` boundaries (`SEC-01`..`SEC-10`).
- Never read or copy raw secret values during migration; map only secret names and scopes in `SECRETS_MATRIX.md`.
- Never delete or overwrite the legacy CI file (`Jenkinsfile`, `.gitlab-ci.yml`, `bitbucket-pipelines.yml`, `.circleci/config.yml`) until the target pipeline passes parity verification.

## 1. Purpose & When to Use
Use when migrating a repository between CI/CD platforms:
- GitLab CI -> GitHub Actions (or GitHub Actions -> GitLab CI)
- Jenkins / Bitbucket Pipelines / CircleCI -> GitHub Actions or GitLab CI

## 2. Step-by-Step Migration Pipeline

### Step 1: Extract Legacy Graph
- Run `daglet` `audit` on the source CI configuration to normalize stages, jobs, triggers, caches, artifacts, secrets, and deploy targets into `.daglet/daglet-graph.json`.
- Tag every legacy job with its equivalent runner `cost_tier` (`tier-1x` | `tier-2x` | `tier-10x`).

### Step 2: Map Concepts & Flag Gaps
Translate source primitives to target primitives while enforcing `daglet` rules:
- **Triggers & Filters**: `rules:changes` / `only:changes` <-> `on.push.paths` (`REL-01`).
- **Concurrency**: `interruptible: true` <-> `concurrency.cancel-in-progress: true` (`OPT-01`).
- **Secrets & Environments**: Protected CI Variables <-> GitHub `environment: production` + OIDC (`WEB-03`, `SEC-10`).
- **Artifacts & Retention**: `expire_in` <-> `retention-days` (`OPT-03`).
- Flag any non-portable plugins (e.g., proprietary Jenkins plugins) as `MISSING` or `INFERRED` for manual review.

### Step 3: Output `MIGRATION_PLAN.md` & Target Workflows
1. Generate `.daglet/MIGRATION_PLAN.md` following `templates/migration-plan.md`.
2. Write hardened target workflows to `.daglet/workflows/` (SHA-pinned per `SEC-05`, least-privilege `permissions` per `SEC-02`).
3. Include a **Parallel Run Cutover Checklist** so both old and new pipelines can run side-by-side before decommissioning the legacy CI.

---
<sub>Companion skill for daglet · spec by gosade</sub>
