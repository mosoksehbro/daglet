---
name: daglet-finops
description: CI/CD cost, runner-tier, and build-speed optimizer using daglet-graph.json across GitHub Actions, GitLab CI, self-hosted runners, and cloud builds.
version: 1.0.0
---

# daglet-finops — CI/CD Cost & Speed Optimizer

## 0. Security Boundary (Mandatory)
- Inherit `SEC-04` and `SEC-08`.
- Never sacrifice security checks (`SEC-*`), code signing, or production healthchecks (`WEB-02`) to save runner minutes.

## 1. Purpose & When to Use
Use when:
- Monthly CI/CD runner bills are climbing (especially `tier-10x` macOS or `tier-2x` Windows jobs).
- PR feedback loops are slow (>10–15 minutes) due to redundant monorepo builds or missing caches.
- Teams need a data-backed decision on migrating heavy jobs to self-hosted runners or optimizing matrix builds.

## 2. Step-by-Step Optimization Audit

### Step 1: Analyze `daglet-graph.json` Metrics
- Read `.daglet/daglet-graph.json` (or run `daglet` `audit` if absent).
- Compute runner distribution:
  - `tier-1x` (`ubuntu-latest` / Linux)
  - `tier-2x` (`windows-latest`)
  - `tier-10x` (`macos-latest`)
- Identify **Cost Hotspots**: jobs with high `cost_tier`, high fan-in (God Nodes), or missing `paths:` filters.

### Step 2: Run 5 FinOps Checks
1. **Blast Radius Pruning (`REL-01`)**: Ensure monorepo PRs only trigger jobs whose `source` paths actually changed.
2. **Concurrency Cancellation (`OPT-01`)**: Enforce `cancel-in-progress: true` (GitHub Actions) / `interruptible: true` (GitLab CI) on non-deploy PR workflows so rapid pushes don't burn parallel minutes.
3. **Cache & Layer Reuse (`WEB-01`)**: Verify package manager caches (`pnpm`/`npm`/`go`/`pip`/`composer`/`cargo`) and Docker Buildx cache (`type=gha` or registry cache).
4. **Tier Downgrade & Matrix Splitting**:
   - Move lint, unit tests, and static analysis off `tier-10x` (macOS) / `tier-2x` (Windows) onto `tier-1x` (Ubuntu).
   - Restrict full multi-OS / mobile signing matrices to `main` branch, release tags, or manual `workflow_dispatch` rather than every draft PR.
5. **Rust / Heavy Compile Free-Tier Guard (`DESK-04`)**:
   - Prevent Rust/Tauri/C++ builds from exhausting GitHub Actions' 2,000 min/month free tier: enforce `Swatinem/rust-cache` or `sccache`, run `cargo check` + `cargo-nextest` on PRs, defer `--release` builds to tags/main, and prefer `cargo-zigbuild`/`cross` on `tier-1x` Linux where feasible.
6. **Self-Hosted vs Hosted Tradeoff**: Flag heavy Docker/Rust/Android/Desktop builds (>20 min/run) as candidates for ephemeral self-hosted runners (with strict fork PR isolation per `SEC-07`).

### Step 3: Generate `FINOPS_REPORT.md`
Output `.daglet/FINOPS_REPORT.md` following `templates/finops-report.md` containing:
- **Current vs Projected Cost Profile** (table of jobs by `cost_tier` and estimated minute reduction).
- **Top 3 Quick Wins** ranked by ROI (effort vs minutes saved).
- **Actionable Diffs**: Ready-to-review YAML patches for GitHub Actions or GitLab CI.

---
<sub>Companion skill for daglet · spec by gosade</sub>
