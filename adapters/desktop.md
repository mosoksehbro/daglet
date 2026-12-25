# Desktop Adapter (`daglet`)

## Detection Signals
- Tauri: `tauri.conf.json` / `src-tauri/Cargo.toml`
- Electron: `electron-builder.yml` / `electron-builder.json`
- .NET / Qt: `*.csproj` with desktop target, `CMakeLists.txt`

## Default Graph Topology
`trigger (tag v*.*.*)` -> `build-matrix [ubuntu (1x), windows (2x), macos (10x)]` -> `draft-release`

## Required Checks
- Apply `DESK-01`, `DESK-02`, `DESK-03` alongside `global-rules.md`.
- Always set `fail-fast: false` on OS matrix strategies.
