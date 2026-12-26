# daglet

[English](README.md) | **[Bahasa Indonesia](README.id.md)**

Arsitek workflow dan knowledge graph CI/CD untuk repository **Web, Mobile, dan Desktop**.

`daglet` adalah AI Agent Skill untuk repository publik maupun privat. Skill ini memindai repo secara bertahap, memetakan pipeline menjadi Directed Acyclic Graph (`daglet-graph.json`), memeriksa aturan keamanan dan biaya dengan Rule ID yang deterministik, lalu menghasilkan workflow yang sudah *SHA-pinned*.

## Penjelasan Sederhana (Untuk Orang Awam)

Bayangkan CI/CD seperti jalur pabrik otomatis yang mengetes dan merilis aplikasi setiap kali developer mengubah kode. Kalau jalur pabrik ini berantakan, rilis sering gagal, tagihan server membengkak, dan developer habis waktu berjam-jam hanya untuk mencari penyebab error.

`daglet` bekerja seperti inspektur dan pembuat cetak biru otomatis untuk jalur pabrik tersebut:
- **Melihat gambaran utuh**: Mengubah file konfigurasi yang rumit menjadi peta visual yang mudah dipahami seluruh tim.
- **Mencegah pemborosan biaya**: Mendeteksi server build mahal yang jalan tanpa perlu dan memangkas menit build yang terbuang.
- **Mencegah error sebelum rilis**: Memblokir rilis berisiko (secret kurang, skrip tidak aman, atau belum ada rencana rollback) sebelum berdampak ke pengguna.

## Cara Kerja Teknis (Kenapa Dampaknya Nyata)

Prompt AI biasa membaca YAML mentah lalu menebak perbaikan, yang boros token dan rawan salah. `daglet` menghindari hal itu lewat empat mekanisme teknis:
1. **Progressive Discovery (Scan Terbatas)**: Hanya memindai manifest hingga kedalaman 2 level dan melewati folder berat (`node_modules/`, `vendor/`, `build/`, `.git/`). Audit tetap selesai di bawah 2 menit bahkan di monorepo besar.
2. **Graph Intermediate Representation (`daglet-graph.json`)**: Mengubah trigger, job, secret, artifact, dan target deploy menjadi graf tervalidasi (`schema/graph-schema.json`). Pelacakan dependensi dan *blast radius* dilakukan lewat struktur graf yang pasti, bukan tebakan.
3. **Rule Engine Deterministik (`SEC-*`, `OPT-*`, `REL-*`, `GATE-*`)**: Memeriksa pipeline terhadap aturan bernomor yang tegas (seperti SHA pinning 40 karakter `SEC-05`, anti script-injection `SEC-06`, pemetaan biaya runner `tier-1x`/`2x`/`10x`, dan integritas tag SemVer `GATE-05`).
4. **Lazy-Loaded Platform Context**: Hanya memuat aturan dan adapter sesuai stack yang terdeteksi (Web/Backend, Mobile, Desktop, atau `GENERIC_ADAPTER`), sehingga hemat konteks LLM dan bebas *noise* dari platform lain.

```mermaid
flowchart TD
  subgraph S1["1. Install & Panggil (Zero Dependency)"]
    U1["npx skills add mosoksehbro/daglet"] --> U2["User panggil /daglet atau prompt natural<br/>(audit, plan, generate, diff, onboard, doctor, finops, release, migrate)"]
  end

  subgraph S2["2. Mesin Teknis & Deteksi Leak"]
    U2 --> E1["Security Boundary (SEC-04 / SEC-08)<br/>Tidak pernah baca .env/key; lewati node_modules, vendor, build"]
    E1 --> E2["Progressive Discovery (maks kedalaman 2)<br/>Deteksi stack Web, Mobile, Desktop, atau Generic"]
    E2 --> E3["Lazy-Load Rules & Adapters<br/>Susun daglet-graph.json (Nodes, Edges, Cost Tiers)"]
    E3 --> L1["Leak yang Ditangkap Otomatis:<br/>- Action unpinned & token terlalu lebar (SEC-02/05/06)<br/>- Static cloud key & belum ada SBOM (SEC-09/10)<br/>- Boros macOS tier-10x & compile Rust (MOB-01/DESK-04)<br/>- Test Go/PHP/E2E flaky & race migrasi DB (WEB-04/REL-02)<br/>- Preview orphan & badai PR Dependabot (OPT-03/04)"]
  end

  subgraph S3["3. Output & Kelanjutan"]
    L1 --> O1["GRAPH_REPORT.md + Mermaid / graph.html"]
    L1 --> O2["SECRETS_MATRIX.md (hanya nama variabel)"]
    L1 --> O3["Workflow Hardened (.daglet/workflows/)"]
    L1 --> O4["Companion Skills:<br/>onboard | doctor | finops | release | migrate"]
  end

  subgraph S4["4. Dampak Terukur"]
    O1 & O2 & O3 & O4 --> I1["Audit < 2 mnt | Onboard < 15 mnt<br/>Hemat 30-60% biaya runner | ~80% lebih sedikit gagal deploy"]
  end
```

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

Lima companion skill melengkapi core `daglet` (`audit` / `plan` / `generate` / `diff`) untuk **GitHub Actions, GitLab CI, Docker/VPS/Self-hosted, dan Cloud Native (K8s, Cloud Run, Vercel)**:

| Skill | Kegunaan | Output Utama |
| :--- | :--- | :--- |
| **`daglet-onboard`** | Standarisasi repo baru/lama dan onboarding engineer | `.daglet/PIPELINE_RUNBOOK.md` + starter workflows |
| **`daglet-doctor`** | Triage build merah, test flaky (Go/PHP/E2E), dan gagal deploy | Root-Cause Brief + *minimal safe YAML diff* |
| **`daglet-finops`** | Pangkas tagihan runner (`tier-10x`/Rust) dan percepat PR | `.daglet/FINOPS_REPORT.md` + optimization diffs |
| **`daglet-release`** | Terapkan Go/No-Go gate, SemVer tag, dan rencana rollback | `.daglet/RELEASE_CHECKLIST.md` (`READY`/`BLOCKED`) |
| **`daglet-migrate`** | Migrasi antar GitLab CI, Jenkins, Bitbucket, dan GitHub Actions | `.daglet/MIGRATION_PLAN.md` + target workflows |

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
/daglet diff           # Audit khusus perubahan workflow pada git diff / PR
/daglet onboard        # Standarisasi repo tanpa CI + buat PIPELINE_RUNBOOK.md
/daglet doctor         # Diagnosa build merah / gagal deploy dengan minimal safe diff
/daglet finops         # Audit tier runner (1x/2x/10x) -> FINOPS_REPORT.md
/daglet release        # Pre-release Go/No-Go gate -> RELEASE_CHECKLIST.md
/daglet migrate        # Rencana & migrasi antar platform CI -> MIGRATION_PLAN.md
```

## Lisensi

Apache-2.0, oleh **gosade**. Lihat [LICENSE](LICENSE) dan [NOTICE](NOTICE).
