# Web & Backend Rules (`daglet`)

Load only when Web, Frontend, API, or Backend manifests are detected.

- **`WEB-01` — Dependency & Layer Caching**: Enable package-manager caching (`pnpm`/`npm`/`composer`/`pip`/`go`) or Docker Buildx cache (`type=gha`) to minimize build times.
- **`WEB-02` — Healthcheck & Rollback**: Production deploy jobs must execute a post-deploy healthcheck (HTTP status / container readiness). Failed checks must trigger rollback or alert.
- **`WEB-03` — Environment Protection**: Production deployments must declare `environment: production` to support manual approvals and scoped secrets.
- **`WEB-04` — Deterministic Go & PHP Unit Testing**:
  - **Go**: Run `go test -race ./...` with `go-build` & module caching; isolate integration tests via build tags (`-tags=integration`) or ephemeral service containers.
  - **PHP / Laravel**: Pin exact PHP version & extensions (`shivammathur/setup-php`), validate `composer.lock`, generate ephemeral `APP_KEY` / `.env.testing`, and use in-memory SQLite or dedicated DB service containers so `phpunit`/`pest` never fails from host-env drift.
- **`WEB-05` — Immutable Image Tags & Vulnerability Scan**: Tag production container images with immutable Git SHA or SemVer digests (never deploy mutable `:latest`) and run a fast vulnerability scan (e.g., Trivy) blocking `CRITICAL` CVEs before production rollout.
