# daglet

[English](README.md) | **[Bahasa Indonesia](README.id.md)**

Arsitek workflow dan knowledge graph CI/CD untuk repository **Web, Mobile, dan Desktop**.

`daglet` adalah AI Agent Skill untuk repository publik maupun privat. Skill ini memindai repo secara bertahap, memetakan pipeline menjadi Directed Acyclic Graph (`daglet-graph.json`), memeriksa aturan keamanan dan biaya dengan Rule ID yang deterministik, lalu menghasilkan workflow yang sudah *SHA-pinned*.

## Kenapa `daglet`?

Di tim *multi-repo* maupun *monorepo*, biaya CI/CD dan waktu tunggu PR biasanya membengkak karena trigger tanpa filter, salah pilih tier runner (Windows `2x`, macOS `10x` dibanding Linux `1x`), serta YAML hasil *copy-paste* yang belum diamankan.

| Area | Tanpa `daglet` | Dengan `daglet` | Dampak Terukur |
| :--- | :--- | :--- | :--- |
| **Audit Pipeline** | 2-4 jam review YAML manual; action `@v4` tidak di-pin dan token terlalu lebar | Audit graf otomatis berdasarkan rule `SEC-*`, `OPT-*`, dan `REL-*` | **< 2 menit** audit; *zero* unpinned actions (`SEC-05`) |
| **Onboarding Repo** | 1-2 hari per repo untuk standarisasi CI/CD | `daglet-onboard` membuat profil, YAML *hardened*, dan `PIPELINE_RUNBOOK.md` | **< 15 menit** setup seragam lintas tim |
| **Triage CI Gagal** | 15-30 menit membaca log setiap build merah | `daglet-doctor` melacak dependensi graf dan memberi *minimal safe diff* | **60-75% lebih cepat** menemukan akar masalah |
| **Biaya & Kecepatan** | Seluruh monorepo dan job macOS `tier-10x` jalan di setiap draft push | `daglet-finops` menerapkan `REL-01`, `OPT-01`, caching, dan offloading tier | **30-60% hemat** menit runner bulanan |
| **Rilis Produksi** | Checklist manual, lupa secret, atau tanpa jalur rollback | `daglet-release` memblokir rilis jika ada pelanggaran kritis atau secret `MISSING` | **~80% lebih sedikit** gagal deploy karena misconfig |

Cocok untuk:
- **Engineering Leaders / CTO**: Standarisasi keamanan CI/CD dan kontrol biaya runner lintas repo Web, Mobile, dan Desktop.
- **Tech Leads / EM**: Memberikan graf visual pipeline, `PIPELINE_RUNBOOK.md`, dan release gate objektif di setiap repo.
- **Software Engineers**: Diagnosa build merah lewat `/daglet doctor` dan cek kesiapan produksi lewat `/daglet release`.

## Fitur Utama
- **Structured Graph Output**: Menghasilkan `daglet-graph.json`, `GRAPH_REPORT.md` (God Nodes, Blast Radius, Skor Pelanggaran), diagram Mermaid, viewer interaktif `graph.html`, dan `SECRETS_MATRIX.md`.
- **Lintas Platform & Polyglot**: Mendukung Web/Backend (Node/TS, PHP/Laravel, Python, Go, Docker), Mobile (Flutter, React Native, Android/iOS), Desktop (Tauri, Electron, .NET/Qt), serta fallback `GENERIC_ADAPTER` untuk stack lain.
- **Aman untuk Repo Publik**: Proteksi bawaan terhadap kebocoran secret (`SEC-04`), unpinned actions (`SEC-05`), script injection (`SEC-06`), penyalahgunaan Fork PR (`SEC-07`), dan prompt injection (`SEC-08`).
- **Hemat Biaya & Token**: Melewati folder build berat, memuat rule hanya untuk platform yang terdeteksi, dan memetakan tier biaya runner (`tier-1x` Ubuntu, `tier-2x` Windows, `tier-10x` macOS).

## Paket Companion Skills

Empat companion skill melengkapi core `daglet` (`audit` / `plan` / `generate`) untuk **GitHub Actions, GitLab CI, Docker/VPS/Self-hosted, dan Cloud Native (K8s, Cloud Run, Vercel)**:

| Skill | Kegunaan | Output Utama |
| :--- | :--- | :--- |
| **`daglet-onboard`** | Standarisasi repo baru/lama dan onboarding engineer | `.daglet/PIPELINE_RUNBOOK.md` + starter workflows |
| **`daglet-doctor`** | Triage build merah, test flaky (Go/PHP/E2E), dan gagal deploy | Root-Cause Brief + *minimal safe YAML diff* |
| **`daglet-finops`** | Pangkas tagihan runner (`tier-10x`/Rust) dan percepat PR | `.daglet/FINOPS_REPORT.md` + optimization diffs |
| **`daglet-release`** | Terapkan Go/No-Go gate, SemVer tag, dan rencana rollback | `.daglet/RELEASE_CHECKLIST.md` (`READY`/`BLOCKED`) |

## Mulai Cepat

Zero dependency. Tidak butuh Python, binary, atau proses build tambahan.

### 1. Tambahkan Skill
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

Apache-2.0, oleh **gosade**. Lihat [LICENSE](LICENSE) dan [NOTICE](NOTICE).
