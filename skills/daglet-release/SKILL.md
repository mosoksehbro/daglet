---
name: daglet-release
description: Pre-release readiness gate and safe deployment orchestrator powered by daglet for Web, Mobile, Desktop, Docker/VPS, and Cloud Native releases.
version: 1.0.0
---

# daglet-release — Pre-Release Gate & Safe Deployment

## 0. Security Boundary (Mandatory)
- Inherit all `daglet` rules (`SEC-01`..`SEC-08`).
- **Hard Block**: Never approve or trigger a production release if `daglet-graph.json` contains unresolved `critical` security violations or `MISSING` production secrets.
- Never auto-deploy to production without an explicit human confirmation gate (`WEB-03`).

## 1. Purpose & When to Use
Use before cutting a release tag or promoting staging to production across:
- **Web / Backend**: Docker/VPS, Kubernetes, Cloud Run, Vercel.
- **Mobile**: Play Store / App Store / TestFlight / EAS.
- **Desktop**: Windows / macOS (notarization) / Linux GitHub Releases.

## 2. Step-by-Step Release Gate

### Step 1: Pre-Flight Graph Verification
- Refresh `.daglet/daglet-graph.json` and `.daglet/SECRETS_MATRIX.md`.
- Evaluate **Go / No-Go Gates**:
  - `GATE-01 (Security)`: Zero `critical` violations (`SEC-01`..`SEC-08`).
  - `GATE-02 (Secrets)`: Zero `MISSING` secrets required by production `deploys_to` targets.
  - `GATE-03 (Protection)`: Production job declares `environment: production` (GitHub) or protected environment/branch (GitLab) per `WEB-03`.
  - `GATE-04 (Recovery)`: Post-deploy healthcheck and rollback procedure defined (`WEB-02`).
  - `GATE-05 (Versioning & Tag Integrity)`: Enforce SemVer tag (`vX.Y.Z`), verify version parity across manifests (`package.json`, `Cargo.toml`, `pubspec.yaml`, `tauri.conf.json`), block duplicate/overwritten tags, and generate structured release notes/changelog.

### Step 2: Platform-Specific Readiness Checks
- **Docker / VPS / Self-Hosted**: Verify immutable image tag (SHA/semver, never `:latest`), backup/migration step, and container healthcheck URL.
- **Cloud Native (K8s / Cloud Run / Vercel)**: Verify rollout strategy (canary/blue-green/revision traffic split) and instant rollback command.
- **Mobile**: Verify version bump, signing key cleanup in `$RUNNER_TEMP` (`SEC-03`), and release track (internal/beta/production).
- **Desktop**: Verify multi-OS matrix artifacts, code signing/notarization secrets, and checksum generation.

### Step 3: Output `RELEASE_CHECKLIST.md`
Generate `.daglet/RELEASE_CHECKLIST.md` following `templates/release-checklist.md` with:
1. **Release Verdict**: `READY` | `BLOCKED` (with exact blocking Rule IDs / Gate IDs).
2. **Deployment Topology**: Exact jobs, artifacts, and targets involved in this release.
3. **Verification & Rollback Commands**: Copy-pasteable post-deploy healthcheck and rollback steps tailored to the detected deploy target.

---
<sub>Companion skill for daglet · spec by gosade</sub>
