# daglet

> **[English](README.md)** | [Bahasa Indonesia](README.id.md)

> Security-hardened CI/CD knowledge graph & workflow architect for **Web, Mobile, and Desktop** repositories across any language.

`daglet` is a reusable AI Agent Skill designed for public and private repositories. Instead of blindly generating monolithic YAML files, `daglet` performs **progressive discovery**, normalizes your pipeline into a **Directed Acyclic Graph (`daglet-graph.json`)**, audits security & cost violations using deterministic Rule IDs, and outputs actionable, SHA-pinned workflows.

## Why `daglet`? (Measurable Engineering Impact)

Across multi-repo and monorepo teams, CI/CD pipelines silently drain budget and engineering hours through unpruned triggers, mis-tiered runners (Windows `2x`, macOS `10x` vs Linux `1x`), and copy-pasted YAML with unpinned actions.

| Dimension | Without `daglet` | With `daglet` Suite | Expected Impact |
| :--- | :--- | :--- | :--- |
| **Pipeline Audit & Security** | 2–4 hrs manual YAML review; unpinned `@v4` actions & wide tokens | Automated graph scan against deterministic `SEC-*` / `OPT-*` / `REL-*` rules | **< 2 min** full audit; zero unpinned actions (`SEC-05`) |
| **Repo Onboarding** | 1–2 days per new/legacy service to standardize CI/CD | `daglet-onboard` generates profile, hardened YAML & `PIPELINE_RUNBOOK.md` | **< 15 min** standardized setup across teams |
| **CI Failure Triage** | 15–30 min context-switching per red build | `daglet-doctor` traces graph dependencies & outputs minimal safe diff | **60–75% faster** root-cause diagnosis |
| **Runner Cost & PR Speed** | Full monorepo & `tier-10x` macOS jobs triggered on every draft push | `daglet-finops` enforces `REL-01`, `OPT-01`, caching & tier offloading | **30–60% lower** monthly runner minutes |
| **Production Releases** | Manual checklists, missed secrets, or missing rollback paths | `daglet-release` hard-blocks on critical risks or `MISSING` secrets | **~80% fewer** misconfiguration deploy incidents |

**Who it's built for:**
- **Engineering Leaders / CTOs**: Standardize CI/CD security and runner cost governance across Web, Mobile, and Desktop repos without hiring a dedicated DevOps team per squad.
- **Tech Leads / EMs**: Give every repo a visual pipeline graph, `PIPELINE_RUNBOOK.md`, and objective Go/No-Go release gates.
- **Software Engineers**: Stop debugging cryptic YAML—diagnose red builds with `daglet-doctor` and ship safely with `daglet-release`.

## Key Features
- **Structured Graph Output**: Generates `daglet-graph.json`, `GRAPH_REPORT.md` (God Nodes, Blast Radius, Violation Scores), Mermaid diagram, interactive `graph.html` template, and `SECRETS_MATRIX.md`.
- **Cross-Platform & Polyglot**: Supports Web/Backend (Node/TS, PHP/Laravel, Python, Go, Docker), Mobile (Flutter, React Native, Native Android/iOS), Desktop (Tauri, Electron, .NET/Qt), and graceful `GENERIC_ADAPTER` fallback for unknown stacks.
- **Secure-by-Default for Public Repos**: Built-in guards against secret leakage (`SEC-04`), unpinned actions (`SEC-05`), script injection (`SEC-06`), fork PR abuse (`SEC-07`), and prompt injection (`SEC-08`).
- **Cost & Token Efficient**: Progressive scanning (strict ignore list), lazy-loaded platform rules, and explicit runner cost tiering (`tier-1x` Ubuntu, `tier-2x` Windows, `tier-10x` macOS).

## Repository Structure

```text
daglet/
├── SKILL.md                     # Core orchestrator skill instructions
├── README.md                    # Documentation & quick start
├── LICENSE                      # Apache-2.0 License
├── NOTICE                       # Required attribution notice
├── schema/
│   └── graph-schema.json        # JSON Schema contract for daglet-graph.json
├── rules/
│   ├── global-rules.md          # SEC-01..08, OPT-01..02, REL-01
│   ├── web-rules.md             # WEB-01..03
│   ├── mobile-rules.md          # MOB-01..03
│   └── desktop-rules.md         # DESK-01..03
├── adapters/
│   ├── web.md                   # Web/API & Docker deployment patterns
│   ├── mobile.md                # Android/iOS signing & Fastlane patterns
│   └── desktop.md               # Multi-OS matrix, notarization & release patterns
├── templates/
│   ├── mermaid-output.md        # Color coding & subgraph layout spec
│   ├── graph-html-template.html # Standalone interactive graph viewer
│   ├── graph-report-template.md # Executive GRAPH_REPORT.md blueprint
│   └── secrets-matrix-template.md # SECRETS_MATRIX.md blueprint
├── skills/                      # Companion skills for day-to-day engineering
│   ├── daglet-onboard/SKILL.md  # Zero-friction CI/CD onboarding & standardization
│   ├── daglet-doctor/SKILL.md   # Graph-aware CI/CD failure triage & debugger
│   ├── daglet-finops/SKILL.md   # Runner cost, tiering & build-speed optimizer
│   └── daglet-release/SKILL.md  # Pre-release Go/No-Go gate & safe deployment
└── examples/
    ├── ci-profile.example.yml   # Optional per-repo local configuration
    └── daglet-graph.example.json # Sample monorepo output graph
```

## Companion Skills Suite

Beyond core `daglet` (`audit` / `plan` / `generate`), four companion skills support cross-team engineering workflows across **GitHub Actions, GitLab CI, Docker/VPS/Self-hosted, and Cloud Native (K8s, Cloud Run, Vercel)**:

| Skill | Use Case | Primary Output |
| :--- | :--- | :--- |
| **`daglet-onboard`** | Standardize new/legacy repos & onboard engineers | `.daglet/PIPELINE_RUNBOOK.md` + starter workflows |
| **`daglet-doctor`** | Triage red builds, flaky jobs, & deploy failures | Root-Cause Brief + minimal safe YAML diff |
| **`daglet-finops`** | Cut runner bills (`tier-10x`/`tier-2x`) & speed up PRs | `.daglet/FINOPS_REPORT.md` + optimization diffs |
| **`daglet-release`** | Enforce pre-release Go/No-Go gates & rollback plans | `.daglet/RELEASE_CHECKLIST.md` (`READY`/`BLOCKED`) |

## Quick Start

Zero dependencies — no Python, binary, or build step required.

### 1. Add Skill (One Command)
```bash
npx skills add mosoksehbro/daglet
```

### 2. Run in Any Repository
Invoke directly in your AI coding assistant (Antigravity, Claude Code, Cursor, Codex):

```text
/daglet                # Audit CI/CD -> GRAPH_REPORT.md + SECRETS_MATRIX.md + graph
/daglet plan           # Audit + propose hardened workflow diffs
/daglet generate       # Audit + write SHA-pinned workflows to .daglet/workflows/
/daglet onboard        # Standardize a repo with 0 workflows + PIPELINE_RUNBOOK.md
/daglet doctor         # Diagnose a red build or failed deploy with minimal safe diff
/daglet finops         # Audit runner tiers (1x/2x/10x) -> FINOPS_REPORT.md
/daglet release        # Pre-release Go/No-Go gate -> RELEASE_CHECKLIST.md
```

## License

Apache-2.0 — crafted by **gosade**. See [LICENSE](LICENSE) and [NOTICE](NOTICE) for attribution requirements.
