# Mobile Rules (`daglet`)

Load only when Android, iOS, Flutter, or React Native manifests are detected.

- **`MOB-01` — macOS Runner Cost Guard (`tier-10x`)**: Jobs using `macos-latest` must NEVER run on every push to `dev` or feature branches. Restrict them to `tags: ['v*']`, `release/*` branches, or `workflow_dispatch`.
- **`MOB-02` — Signing Secret Separation**: Release keystores, `.p12` certificates, and provisioning profiles must be stored as `Environment Secrets` isolated from debug/staging jobs.
- **`MOB-03` — Consistent Artifact Naming**: Release artifacts (`.aab`, `.apk`, `.ipa`) must follow `<app>-<version>-<build>.<ext>` and be explicitly uploaded or published to a release track.
- **`MOB-04` — Signing Expiry & Runner Memory Guard**: Validate Apple/Android certificate & provisioning profile expiry dates before build, and pass explicit JVM/Gradle memory flags (`--no-daemon`, `-Xmx`) to prevent runner OOM crashes.
