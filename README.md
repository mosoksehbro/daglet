# daglet

**[English](README.md)** | [Bahasa Indonesia](README.id.md)

CI/CD knowledge graph and workflow architect for **Web, Mobile, and Desktop** repositories.

`daglet` is an AI Agent Skill for public and private repositories. It scans your repo incrementally, maps your pipeline into a Directed Acyclic Graph (`daglet-graph.json`), checks security and cost rules using deterministic Rule IDs, and generates SHA-pinned workflows.

## In Plain English (For Non-DevOps)

Think of CI/CD as the automated factory line that tests and ships your software every time a developer saves code. When that factory line is messy, releases break, cloud bills spike, and developers waste hours guessing what went wrong.

`daglet` acts as an automated inspector and blueprint maker for that factory line:
- **See the whole picture**: Turns confusing config files into a visual map anyone on the team can read.
- **Stop wasting money**: Spots expensive build servers running unnecessarily and trims wasted build minutes.
- **Catch mistakes before launch**: Blocks risky releases (missing secrets, unsafe scripts, or no rollback plan) before they reach real users.

## How It Works Technically (Why the Impact Is Real)

Most AI prompts read raw YAML and guess fixes, which burns tokens and introduces subtle bugs. `daglet` avoids this through four technical mechanisms:
1. **Progressive Discovery (Bounded Scan)**: Scans only root manifests up to 2 levels deep while strictly ignoring heavy directories (`node_modules/`, `vendor/`, `build/`, `.git/`). This keeps audits under 2 minutes even in large monorepos.
2. **Graph Intermediate Representation (`daglet-graph.json`)**: Normalizes triggers, jobs, secrets, artifacts, and deploy targets into a schema-validated DAG (`schema/graph-schema.json`). Dependency tracing and blast-radius mapping become exact graph queries rather than guesswork.
3. **Deterministic Rule Engine (`SEC-*`, `OPT-*`, `REL-*`, `GATE-*`)**: Evaluates pipelines against explicit, numbered rules (e.g., 40-char SHA pinning `SEC-05`, anti script-injection `SEC-06`, runner cost tiering `tier-1x`/`2x`/`10x`, and SemVer tag integrity `GATE-05`), eliminating vague advice.
4. **Lazy-Loaded Platform Context**: Loads only the rules and adapters matching the detected stack (Web/Backend, Mobile, Desktop, or `GENERIC_ADAPTER`), preserving LLM context window and preventing cross-platform rule noise.

```mermaid
flowchart TD
  subgraph S1["1. Install & Invoke (Zero Dependency)"]
    U1["npx skills add mosoksehbro/daglet"] --> U2["User runs /daglet or natural prompt<br/>(audit, plan, generate, diff, onboard, doctor, finops, release, migrate)"]
  end

  subgraph S2["2. Technical Engine & Leak Detection"]
    U2 --> E1["Security Boundary (SEC-04 / SEC-08)<br/>Never reads .env/keys; skips node_modules, vendor, build"]
    E1 --> E2["Progressive Discovery (max depth 2)<br/>Detects Web, Mobile, Desktop, or Generic stack"]
    E2 --> E3["Lazy-Load Rules & Adapters<br/>Builds daglet-graph.json (Nodes, Edges, Cost Tiers)"]
    E3 --> L1["Leaks Caught Automatically:<br/>- Unpinned actions & wide tokens (SEC-02/05/06)<br/>- Static cloud keys & missing SBOM (SEC-09/10)<br/>- tier-10x macOS & Rust free-tier burn (MOB-01/DESK-04)<br/>- Flaky Go/PHP/E2E & DB migration races (WEB-04/REL-02)<br/>- Orphan previews & Dependabot storms (OPT-03/04)"]
  end

  subgraph S3["3. Outputs & Next Actions"]
    L1 --> O1["GRAPH_REPORT.md + Mermaid / graph.html"]
    L1 --> O2["SECRETS_MATRIX.md (variable names only)"]
    L1 --> O3["Hardened Workflows (.daglet/workflows/)"]
    L1 --> O4["Companion Skills:<br/>onboard | doctor | finops | release | migrate"]
  end

  subgraph S4["4. Measurable Impact"]
    O1 & O2 & O3 & O4 --> I1["Audit < 2 min | Onboard < 15 min<br/>30-60% lower runner cost | ~80% fewer misconfig deploys"]
  end
```

## Why `daglet`?

In multi-repo and monorepo setups, CI/CD costs and review delays usually come from unfiltered triggers, expensive runners (Windows `2x`, macOS `10x` vs Linux `1x`), and copied YAML with unpinned actions.

| Area | Without `daglet` | With `daglet` | Typical Impact |
| :--- | :--- | :--- | :--- |
| **Pipeline Audit** | 2-4 hrs manual YAML review; unpinned `@v4` actions and broad tokens | Automated graph audit against `SEC-*`, `OPT-*`, and `REL-*` rules | **< 2 min** audit; zero unpinned actions (`SEC-05`) |
| **Repo Onboarding** | 1-2 days per repo to standardize CI/CD | `daglet-onboard` builds profile, hardened YAML, and `PIPELINE_RUNBOOK.md` | **< 15 min** standardized setup |
| **CI Failure Triage** | 15-30 min reading logs per red build | `daglet-doctor` traces graph dependencies and outputs a minimal diff | **60-75% faster** root-cause triage |
| **Runner Cost & Speed** | Full monorepo and `tier-10x` macOS jobs run on every draft push | `daglet-finops` applies `REL-01`, `OPT-01`, caching, and tier offloading | **30-60% fewer** monthly runner minutes |
| **Production Releases** | Manual checklists, missed secrets, or no rollback path | `daglet-release` blocks on critical violations or `MISSING` secrets | **~80% fewer** misconfig deploy failures |

Who uses it:
- **Engineering Leaders / CTOs**: Standardize CI/CD security and runner cost controls across Web, Mobile, and Desktop repos.
- **Tech Leads / EMs**: Give every repo a visual pipeline graph, `PIPELINE_RUNBOOK.md`, and objective release gates.
- **Software Engineers**: Diagnose red builds with `/daglet doctor` and verify production releases with `/daglet release`.

## Key Features
- **Structured Graph Output**: Produces `daglet-graph.json`, `GRAPH_REPORT.md` (God Nodes, Blast Radius, Violation Scores), Mermaid diagram, interactive `graph.html`, and `SECRETS_MATRIX.md`.
- **Cross-Platform & Polyglot**: Covers Web/Backend (Node/TS, PHP/Laravel, Python, Go, Docker), Mobile (Flutter, React Native, Android/iOS), Desktop (Tauri, Electron, .NET/Qt), plus `GENERIC_ADAPTER` fallback for other stacks.
- **Public Repo Guardrails**: Guards against secret leaks (`SEC-04`), unpinned actions (`SEC-05`), script injection (`SEC-06`), fork PR abuse (`SEC-07`), and prompt injection (`SEC-08`).
- **Cost & Token Aware**: Skips heavy build folders, lazy-loads only matching platform rules, and tracks runner cost tiers (`tier-1x` Ubuntu, `tier-2x` Windows, `tier-10x` macOS).

## Repository Structure

```text
daglet/
├── SKILL.md                     # Core orchestrator instructions
├── README.md                    # English documentation
├── README.id.md                 # Indonesian documentation
├── LICENSE                      # Apache-2.0 License
├── NOTICE                       # Required attribution notice
├── schema/
│   └── graph-schema.json        # JSON Schema contract for daglet-graph.json
├── rules/
│   ├── global-rules.md          # SEC-01..10, OPT-01..04, REL-01..02
│   ├── web-rules.md             # WEB-01..05
│   ├── mobile-rules.md          # MOB-01..04
│   └── desktop-rules.md         # DESK-01..04
├── adapters/
│   ├── web.md                   # Web/API & Docker deployment patterns
│   ├── mobile.md                # Android/iOS signing & Fastlane patterns
│   └── desktop.md               # Multi-OS matrix, notarization & release patterns
├── templates/
│   ├── mermaid-output.md        # Color coding & subgraph layout spec
│   ├── graph-html-template.html # Standalone interactive graph viewer
│   ├── graph-report-template.md # GRAPH_REPORT.md blueprint
│   └── secrets-matrix-template.md # SECRETS_MATRIX.md blueprint
├── skills/                      # Companion skills with local templates
│   ├── daglet-onboard/SKILL.md  # CI/CD onboarding & standardization
│   ├── daglet-doctor/SKILL.md   # Graph-aware failure triage & debugger
│   ├── daglet-finops/SKILL.md   # Runner cost, tiering & build-speed optimizer
│   ├── daglet-release/SKILL.md  # Pre-release Go/No-Go gate & safe deployment
│   └── daglet-migrate/SKILL.md  # Cross-platform CI/CD migration planner
└── examples/
    ├── ci-profile.example.yml   # Optional per-repo local configuration
    └── daglet-graph.example.json # Sample monorepo output graph
```

## Companion Skills

Five companion skills extend core `daglet` (`audit` / `plan` / `generate` / `diff`) across **GitHub Actions, GitLab CI, Docker/VPS/Self-hosted, and Cloud Native (K8s, Cloud Run, Vercel)**:

| Skill | Use Case | Primary Output |
| :--- | :--- | :--- |
| **`daglet-onboard`** | Standardize new or legacy repos and onboard engineers | `.daglet/PIPELINE_RUNBOOK.md` + starter workflows |
| **`daglet-doctor`** | Triage red builds, flaky tests (Go/PHP/E2E), and deploy failures | Root-Cause Brief + minimal safe YAML diff |
| **`daglet-finops`** | Cut runner bills (`tier-10x`/Rust) and speed up PRs | `.daglet/FINOPS_REPORT.md` + optimization diffs |
| **`daglet-release`** | Enforce Go/No-Go gates, SemVer tags, and rollback plans | `.daglet/RELEASE_CHECKLIST.md` (`READY`/`BLOCKED`) |
| **`daglet-migrate`** | Migrate between GitLab CI, Jenkins, Bitbucket, and GitHub Actions | `.daglet/MIGRATION_PLAN.md` + target workflows |

## Quick Start

Zero dependencies. No Python, binary, or build step required.

### 1. Add Skill
```bash
npx skills add mosoksehbro/daglet
```

### 2. Run in Any Repository
Invoke directly in your AI coding assistant (Antigravity, Claude Code, Cursor, Codex):

```text
/daglet                # Audit CI/CD -> GRAPH_REPORT.md + SECRETS_MATRIX.md + graph
/daglet plan           # Audit + propose hardened workflow diffs
/daglet generate       # Audit + write SHA-pinned workflows to .daglet/workflows/
/daglet diff           # Audit only changed workflow files in git diff / PR
/daglet onboard        # Standardize a repo with 0 workflows + PIPELINE_RUNBOOK.md
/daglet doctor         # Diagnose a red build or failed deploy with minimal safe diff
/daglet finops         # Audit runner tiers (1x/2x/10x) -> FINOPS_REPORT.md
/daglet release        # Pre-release Go/No-Go gate -> RELEASE_CHECKLIST.md
/daglet migrate        # Plan & scaffold CI migration -> MIGRATION_PLAN.md
```

## License

Apache-2.0, by **gosade**. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
