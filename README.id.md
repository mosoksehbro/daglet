# daglet

> [English](README.md) | **[Bahasa Indonesia](README.id.md)**

> Arsitek workflow & knowledge graph CI/CD berbasis keamanan untuk repository **Web, Mobile, dan Desktop** di berbagai bahasa pemrograman.

`daglet` adalah AI Agent Skill yang dirancang untuk repository publik maupun privat. Alih-alih langsung men-generate file YAML monolitik secara membabi buta, `daglet` melakukan **progressive discovery**, memetakan pipeline ke dalam **Directed Acyclic Graph (`daglet-graph.json`)**, mengaudit celah keamanan & biaya menggunakan Rule ID yang deterministik, lalu menghasilkan workflow siap pakai yang sudah *SHA-pinned*.

## Kenapa `daglet`? (Dampak Terukur untuk Tim Engineering)

Di tim *multi-repo* maupun *monorepo*, pipeline CI/CD sering membocorkan biaya dan jam kerja engineer karena trigger tanpa filter, salah pilih tier runner (Windows `2x`, macOS `10x` vs Linux `1x`), dan YAML hasil *copy-paste* yang belum diamankan.

| Dimensi | Tanpa `daglet` | Dengan `daglet` Suite | Dampak Terukur |
| :--- | :--- | :--- | :--- |
| **Audit Pipeline & Keamanan** | 2–4 jam review YAML manual; action `@v4` tidak di-pin & token terlalu lebar | Scan graf otomatis berbasis rule deterministik `SEC-*` / `OPT-*` / `REL-*` | **< 2 menit** audit penuh; *zero* unpinned actions (`SEC-05`) |
| **Onboarding Repo** | 1–2 hari per service baru/lama untuk standarisasi CI/CD | `daglet-onboard` menghasilkan profil, YAML *hardened*, & `PIPELINE_RUNBOOK.md` | **< 15 menit** setup seragam lintas tim |
| **Troubleshooting CI Gagal** | 15–30 menit *context-switching* setiap kali build merah | `daglet-doctor` melacak dependensi graf & memberi *minimal safe diff* | **60–75% lebih cepat** menemukan akar masalah |
| **Biaya Runner & Kecepatan PR** | Seluruh monorepo & job macOS `tier-10x` jalan di setiap draft push | `daglet-finops` menerapkan `REL-01`, `OPT-01`, caching & offloading tier | **30–60% hemat** menit runner bulanan |
| **Rilis Produksi** | Checklist manual, lupa secret, atau tanpa jalur rollback | `daglet-release` *hard-block* jika ada risiko kritis atau secret `MISSING` | **~80% lebih sedikit** insiden gagal deploy karena misconfig |

**Dirancang untuk:**
- **Engineering Leaders / CTO**: Standarisasi keamanan CI/CD dan kontrol biaya runner lintas repo Web, Mobile, dan Desktop tanpa harus merekrut tim DevOps khusus per squad.
- **Tech Leads / EM**: Berikan setiap repo graf visual pipeline, `PIPELINE_RUNBOOK.md`, dan *Go/No-Go release gate* yang objektif.
- **Software Engineers**: Berhenti membuang waktu debug YAML—diagnosa build merah lewat `/daglet doctor` dan rilis aman lewat `/daglet release`.

## Fitur Utama
- **Structured Graph Output**: Menghasilkan `daglet-graph.json`, `GRAPH_REPORT.md` (God Nodes, Blast Radius, Skor Pelanggaran), diagram Mermaid, viewer interaktif `graph.html`, dan `SECRETS_MATRIX.md`.
- **Lintas Platform & Polyglot**: Mendukung Web/Backend (Node/TS, PHP/Laravel, Python, Go, Docker), Mobile (Flutter, React Native, Native Android/iOS), Desktop (Tauri, Electron, .NET/Qt), serta fallback `GENERIC_ADAPTER` untuk stack lainnya.
- **Aman untuk Repo Publik**: Proteksi bawaan terhadap kebocoran secret (`SEC-04`), unpinned actions (`SEC-05`), script injection (`SEC-06`), penyalahgunaan Fork PR (`SEC-07`), dan prompt injection (`SEC-08`).
- **Hemat Biaya & Token**: Progressive scanning (strict ignore list), lazy-loaded platform rules, dan pemetaan biaya runner eksplisit (`tier-1x` Ubuntu, `tier-2x` Windows, `tier-10x` macOS).

## Paket Companion Skills

Selain core `daglet` (`audit` / `plan` / `generate`), tersedia 4 companion skill untuk kebutuhan harian tim lintas **GitHub Actions, GitLab CI, Docker/VPS/Self-hosted, dan Cloud Native (K8s, Cloud Run, Vercel)**:

| Skill | Kegunaan | Output Utama |
| :--- | :--- | :--- |
| **`daglet-onboard`** | Standarisasi repo baru/lama & onboarding engineer | `.daglet/PIPELINE_RUNBOOK.md` + starter workflows |
| **`daglet-doctor`** | Triage build merah, test flaky (Go/PHP/E2E), & gagal deploy | Root-Cause Brief + *minimal safe YAML diff* |
| **`daglet-finops`** | Pangkas tagihan runner (`tier-10x`/Rust) & percepat PR | `.daglet/FINOPS_REPORT.md` + optimization diffs |
| **`daglet-release`** | Terapkan Go/No-Go gate, SemVer tag, & rencana rollback | `.daglet/RELEASE_CHECKLIST.md` (`READY`/`BLOCKED`) |

## Mulai Cepat (Quick Start)

Zero dependency — tidak butuh Python, binary, atau proses build apapun.

### 1. Tambahkan Skill (Satu Perintah)
```bash
npx skills add mosoksehbro/daglet
```

### 2. Jalankan di Repository Mana Saja
Panggil langsung di AI coding assistant kamu (Antigravity, Claude Code, Cursor, Codex):

```text
/daglet                # Audit CI/CD -> GRAPH_REPORT.md + SECRETS_MATRIX.md + graf
/daglet plan           # Audit + usulan diff workflow yang sudah diamankan
/daglet generate       # Audit + tulis workflow SHA-pinned ke .daglet/workflows/
/daglet onboard        # Standarisasi repo tanpa CI + buat PIPELINE_RUNBOOK.md
/daglet doctor         # Diagnosa build merah / gagal deploy dengan minimal safe diff
/daglet finops         # Audit tier runner (1x/2x/10x) -> FINOPS_REPORT.md
/daglet release        # Pre-release Go/No-Go gate -> RELEASE_CHECKLIST.md
```

## Lisensi

Apache-2.0 — dibuat oleh **gosade**. Lihat [LICENSE](LICENSE) dan [NOTICE](NOTICE) untuk ketentuan atribusi.
