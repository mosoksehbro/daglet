# Desktop Rules (`daglet`)

Load only when Tauri, Electron, .NET, Qt, or CMake desktop targets are detected.

- **`DESK-01` — OS Matrix Isolation**: Cross-OS builds (`windows-latest`, `macos-latest`, `ubuntu-latest`) must use `strategy.matrix` with `fail-fast: false` so one OS failure does not abort other OS builds.
- **`DESK-02` — Code Signing & Notarization**: Production installers (`.exe`, `.msi`, `.dmg`, `.AppImage`) must include code signing / notarization steps or be flagged as a `RISK` node if unsigned.
- **`DESK-03` — Deterministic Draft Release**: Tag-triggered builds (`v*.*.*`) must upload all OS binaries into a single Draft GitHub Release before publishing.
- **`DESK-04` — Rust / Cargo Quota Protection**: For Rust/Tauri repos, enforce `Swatinem/rust-cache` or `sccache`, run fast `cargo check`/`cargo test` on PRs, and restrict heavy `cargo build --release` & multi-OS matrices to `main` or `v*.*.*` tags to avoid burning GitHub Actions free-tier minutes.
