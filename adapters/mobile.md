# Mobile Adapter (`daglet`)

## Detection Signals
- Flutter: `pubspec.yaml` + `android/` or `ios/`
- React Native / Expo: `package.json` + `app.json` / `eas.json`
- Native: `android/build.gradle*`, `ios/*.xcodeproj`, `ios/*.xcworkspace`

## Default Graph Topology
- Android (`tier-1x`): `trigger` -> `analyze-test` -> `build-aab (ubuntu-latest)` -> `upload-artifact / play-store`
- iOS (`tier-10x`): `trigger (tag/dispatch only)` -> `build-ipa (macos-latest)` -> `upload-artifact / testflight`

## Required Checks
- Apply `MOB-01`, `MOB-02`, `MOB-03` alongside `global-rules.md`.
- Decode signing keys to `$RUNNER_TEMP` and remove them with `if: always()` (`SEC-03`).
