# Digiflazz Product Manager v2.3.0 (Python)

Automated product management tool for Digiflazz buyers. Monitors product health, auto-diagnoses issues, intelligently switches sellers, detects changes in real-time, proactively finds better sellers, manages zone-based seller assignment, and provides a web dashboard — all with automated browser-based login (including VNC for headless environments).

## Highlights

- **Auto-login** — browser terbuka, kamu login manual (termasuk 2FA), cookies otomatis tersimpan dan terenkripsi
- **VNC Login** — di environment headless (Docker/server), login via browser virtual (noVNC) tanpa perlu sync cookies manual
- **Auto re-login** — saat session expired, browser otomatis terbuka lagi
- **Switch Account** — ganti akun Digiflazz dengan satu klik, otomatis hapus session dan cache
- **Cloudflare bypass** — menggunakan StealthyFetcher (Camoufox + Playwright)
- **Async** — semua I/O async untuk performance optimal
- **Zone Management** — atur seller per zona geografis/regional, auto-assign seller berdasarkan pattern matching di deskripsi seller
- **Change Detection** — diff-based tracking perubahan harga, seller, dan status produk antar scan cycle
- **Proactive Seller Detection** — otomatis cari seller lebih murah/baik untuk produk yang sedang aktif
- **Seller Rating & List** — global seller list dengan rating, favorite toggle, preferred/blocked management
- **Review Bonus Scoring** — rating seller otomatis jadi faktor scoring saat pilih seller
- **Smart Intervals** — kategori prioritas tinggi di-scan lebih sering
- **Full Config Editor** — semua config bisa diedit via web dashboard, termasuk hot-reload dan re-init service
- **Web dashboard** — monitoring realtime via browser dengan SSE log streaming, tab Products, Sellers, Changes, Zones
- **Docker ready** — termasuk Dockerfile dan docker-compose

---

## Daftar Isi

- [Requirements](#requirements)
- [Instalasi](#instalasi)
- [Konfigurasi](#konfigurasi)
- [Login & Autentikasi](#login--autentikasi)
- [CLI Commands](#cli-commands)
- [Seller List & Rating](#seller-list--rating)
- [Change Detection](#change-detection)
- [Proactive Seller Detection](#proactive-seller-detection)
- [Zone Management](#zone-management)
- [Web Dashboard](#web-dashboard)
- [Docker](#docker)
- [Arsitektur](#arsitektur)
- [Business Logic](#business-logic)
- [API Endpoints](#api-endpoints)
- [Troubleshooting](#troubleshooting)

---

## Requirements

- Python 3.10+
- Node.js (untuk Playwright browser binaries)

## Instalasi

### Lokal

```bash
cd python

# Install dependencies
pip install -e .

# Install browser binaries (Playwright + Camoufox)
scrapling install

# Copy dan edit config
cp config.example.json config.json
```

### Docker

```bash
cd python

# Edit config
cp config.example.json config.json
# edit config.json sesuai kebutuhan

# Build dan jalankan
docker compose up -d --build

# Dashboard tersedia di http://localhost:3001
```

---

## Konfigurasi

File `config.json`:

```json
{
  "auth": {
    "csrfToken": "",
    "xsrfToken": "",
    "cookies": ""
  },
  "api": {
    "baseUrl": "https://member.digiflazz.com/api/v1/buyer/product",
    "rateLimitPerMinute": 100,
    "requestTimeoutMs": 30000,
    "retryAttempts": 3,
    "retryDelayMs": 2000
  },
  "monitor": {
    "intervalSeconds": 300,
    "categories": []
  },
  "scoring": {
    "weights": {
      "price": 0.4,
      "connectionType": 0.3,
      "sla": 0.2,
      "stock": 0.1
    },
    "connectionTypeScores": { "IP": 100, "H2H": 70 },
    "slaScores": { "H+0": 100, "H+1": 60, "H+2": 30 },
    "maxPriceIncreasePercent": 10,
    "preferredSellers": [],
    "blockedSellers": [],
    "reviewBonusEnabled": true,
    "reviewBonusMax": 15.0
  },
  "sellerCache": {
    "filePath": "data/sellers.json",
    "expireMinutes": 30
  },
  "behavior": {
    "dryRun": true,
    "autoSwitch": false,
    "preserveMaxPrice": true
  },
  "alerts": {
    "console": true,
    "logFile": "logs/digiflazz.log"
  },
  "dashboard": {
    "port": 3000,
    "username": "admin",
    "password": "changeme",
    "sessionSecret": "",
    "allowedOrigins": []
  },
  "changeDetection": {
    "enabled": true,
    "dbPath": "data/changes.db",
    "maxHistoryHours": 168,
    "pruneIntervalHours": 24,
    "categoryPriorities": {},
    "alertOnPriceIncreasePercent": 5.0,
    "alertOnPriceDecrease": true,
    "alertOnSellerDown": true,
    "alertOnNewProduct": false
  },
  "proactiveScan": {
    "enabled": false,
    "batchSize": 50,
    "minSavingsPercent": 5.0,
    "cooldownHours": 24,
    "diffTriggered": true,
    "diffTriggerPriceIncreasePercent": 3.0
  }
}
```

### Penjelasan Section

| Section | Deskripsi |
|---------|-----------|
| `auth` | Cookies untuk API calls. **Opsional** — akan terisi otomatis saat login via browser. Bisa diisi manual sebagai fallback (misalnya di Docker). |
| `api` | Base URL dan pengaturan rate limit/retry. |
| `monitor` | Interval scan continuous dan filter kategori. `categories: []` = scan semua. |
| `scoring` | Bobot scoring seller, skor per tipe koneksi/SLA, daftar seller preferred/blocked, dan review bonus. `reviewBonusEnabled: true` = rating seller jadi faktor scoring. `reviewBonusMax: 15` = bonus maksimal untuk rating 5.0. |
| `sellerCache` | Cache untuk global seller list. `expireMinutes: 30` = cache valid 30 menit. |
| `behavior` | `dryRun: true` = preview saja, `autoSwitch: false` = tidak otomatis ganti seller. `preserveMaxPrice: true` = max_price selalu >= harga baru. |
| `alerts` | Output console dan path log file. |
| `dashboard` | Port, credentials, dan session secret untuk web dashboard. `sessionSecret` auto-generated jika kosong. |
| `changeDetection` | Diff-based change detection. `categoryPriorities` untuk smart intervals (lihat [Change Detection](#change-detection)). |
| `proactiveScan` | Proactive better seller detection (lihat [Proactive Seller Detection](#proactive-seller-detection)). Default off. |

---

## Login & Autentikasi

### Pertama Kali

```bash
python -m src.main validate
```

1. Browser (Camoufox) terbuka ke halaman login Digiflazz
2. Kamu login **secara manual** — isi email, password, 2FA
3. Setelah masuk ke dashboard (`/buyer-area`), cookies otomatis diambil
4. Cookies dienkripsi dan disimpan ke `~/.digiflazz/session.enc`
5. Browser tertutup, tools siap digunakan

### Session Tersimpan

- Lokasi: `~/.digiflazz/session.enc` (Windows: `C:\Users\<user>\.digiflazz\session.enc`)
- Enkripsi: Fernet (AES-128-CBC) dengan key dari machine-specific seed
- Isi: CSRF tokens, cookie header string, raw Playwright cookies
- Otomatis dimuat saat app start — tidak perlu login ulang

### Re-login Otomatis

Saat API return 401/403:
1. Session file dihapus
2. Browser terbuka lagi untuk login manual
3. Maksimal 2 percobaan, setelah itu error

### Headless / Docker

Di environment tanpa display (Docker, server), ada 4 opsi:

**Opsi 1: VNC Login (Recommended)**
1. Buka dashboard, klik **Login Digiflazz**
2. Sistem otomatis start virtual display (Xvfb) + VNC server (noVNC)
3. Browser baru terbuka ke `http://server:6080/vnc.html`
4. Login di browser virtual seperti biasa (termasuk 2FA)
5. Setelah berhasil, VNC otomatis ditutup dan cookies tersimpan

Environment variables (opsional):
| Variable | Default | Deskripsi |
|----------|---------|-----------|
| `DIGIFLAZZ_VNC_PORT` | `6080` | Port untuk noVNC websockify |
| `DIGIFLAZZ_VNC_DISPLAY` | `:99` | Xvfb virtual display |

**Opsi 2: Sync session dari host**
```bash
python -m src.main validate    # Login di host
.\sync-session.ps1             # Copy ke container (Windows)
bash sync-session.sh           # Copy ke container (Linux)
```

**Opsi 3: Via dashboard web UI**
- Update cookies di Settings > Auth Cookies

**Opsi 4: Isi di config.json**
- Isi section `auth` di `config.json` dengan cookies dari browser

### Switch Account

Ganti akun Digiflazz dengan menghapus semua session dan cache:

```bash
# CLI
python -m src.main switch-account

# Dengan hapus history perubahan
python -m src.main switch-account --clear-history
```

Atau klik **Switch Account** di dashboard (tab Overview > Account).

Proses switch account:
1. Hapus session file (`session.enc`)
2. Hapus auth tokens di config
3. Invalidate seller cache dan product cache
4. Opsional: hapus change history database

---

## CLI Commands

```bash
# Semua command dijalankan dari folder python/
python -m src.main <command> [options]

# Atau jika sudah pip install -e .
digiflazz <command> [options]
```

### Commands

| Command | Deskripsi |
|---------|-----------|
| `validate` | Test auth — auto-login jika belum ada session |
| `scan [--category ID]` | One-time scan produk. Tanpa `--category` = scan semua kategori |
| `closed` | Scan produk gangguan via endpoint `/closed` (lebih efisien) |
| `activate [--category ID]` | Aktifkan produk nonaktif (status=false) |
| `delete [--category ID] [--no-alternative-only]` | Hapus produk gangguan. `--no-alternative-only` = hanya hapus yang tidak punya seller alternatif |
| `monitor` | Continuous monitoring loop. Ctrl+C untuk stop |
| `sellers <productId>` | Lihat dan ranking semua seller untuk suatu produk |
| `switch <productId> [--seller SKU]` | Info switch seller. `--seller` untuk pilih manual |
| `status` | Tampilkan config dan rate limit info |
| `balance` | Cek saldo akun |
| `open [--url URL]` | Buka Digiflazz di browser dengan session tersimpan. Default: `/buyer-area` |
| `dashboard` | Start web dashboard |
| `products` | Interactive product management menu (list, filter, max price, activate, switch seller, delete) |
| `changes [--hours N] [--type TYPE] [--severity SEV] [--product ID]` | Lihat riwayat perubahan produk. Default 24 jam terakhir |
| `list-sellers [--sort FIELD] [--min-rating N] [--faktur] [--favorites]` | List semua seller dengan rating. Sort: rating/products/name/last-seen |
| `switch-account [--clear-history]` | Hapus session, auth, dan cache untuk ganti akun. `--clear-history` = hapus juga database perubahan |

### Global Flags

| Flag | Deskripsi |
|------|-----------|
| `--auto-switch` | Aktifkan auto-switch seller |
| `--no-dry-run` | Matikan dry-run mode (terapkan perubahan) |
| `--dry-run` | Aktifkan dry-run mode (preview saja) |
| `--debug` | Tampilkan stack trace saat error |
| `--verbose`, `-v` | Set log level ke DEBUG |
| `--config PATH` | Path ke config.json (default: `./config.json`) |

### Contoh Penggunaan

```bash
# Login pertama kali
python -m src.main validate

# Scan semua kategori (dry-run, preview saja)
python -m src.main scan

# Scan kategori tertentu dengan auto-switch aktif
python -m src.main scan --category KWy9W4 --auto-switch --no-dry-run

# Scan produk gangguan dan otomatis switch seller
python -m src.main closed --auto-switch --no-dry-run

# Monitor terus-menerus (scan setiap 5 menit)
python -m src.main monitor --auto-switch --no-dry-run

# Lihat ranking seller untuk suatu produk
python -m src.main sellers qA2jYZ

# Cek saldo
python -m src.main balance

# Buka Digiflazz di browser (sudah login)
python -m src.main open

# Hapus produk gangguan yang tidak punya alternatif
python -m src.main delete --no-alternative-only --no-dry-run

# Aktifkan semua produk nonaktif
python -m src.main activate --no-dry-run

# Start web dashboard
python -m src.main dashboard

# List seller dengan rating terbaik
python -m src.main list-sellers

# List seller rating >= 4.0, sort by jumlah produk
python -m src.main list-sellers --min-rating 4.0 --sort products

# List seller favorit saja
python -m src.main list-sellers --favorites

# List seller yang ada faktur pajak
python -m src.main list-sellers --faktur
```

---

## Seller List & Rating

Fitur untuk melihat semua seller di Digiflazz beserta rating, jumlah produk, dan mengelola favorite/preferred/blocked seller.

### Data Seller

Data diambil dari endpoint `GET /api/v1/buyer/seller` dan di-cache ke `data/sellers.json` (default 30 menit).

| Field | Deskripsi |
|-------|-----------|
| `company_name` | Nama perusahaan seller |
| `review_avg` | Rata-rata rating dari buyer (0-5) |
| `product_qty` | Jumlah produk yang disediakan |
| `faktur_pajak` | Menyediakan faktur pajak |
| `is_seller_favorite` | Status favorit (toggle via API) |
| `last_seen` | Terakhir online |

### Review Bonus (Scoring Integration)

Rating seller (`reviewAvg`) otomatis jadi faktor bonus dalam scoring saat memilih seller untuk produk:

```
review_bonus = (reviewAvg / 5.0) × reviewBonusMax
```

| Rating | Bonus (max=15) |
|--------|----------------|
| 5.0 | +15.0 |
| 4.0 | +12.0 |
| 3.0 | +9.0 |
| 2.0 | +6.0 |
| 1.0 | +3.0 |
| 0 | 0 |

Configurable via `scoring.reviewBonusEnabled` (default: true) dan `scoring.reviewBonusMax` (default: 15).

### CLI

```bash
# List semua seller (sort by rating)
python -m src.main list-sellers

# Filter & sort
python -m src.main list-sellers --min-rating 4.0 --sort products
python -m src.main list-sellers --faktur --favorites
```

### Dashboard

Tab **Sellers** di sidebar dashboard menampilkan:
- Tabel seller dengan rating (visual stars), jumlah produk, faktur, last seen
- Filter: search, min rating, sort, faktur only, favorites only
- Action per seller: **Toggle Favorite** (hit API Digiflazz), **Add/Remove Preferred**, **Add/Remove Blocked**
- Cache indicator dan tombol force refresh

---

## Change Detection

Sistem diff-based yang membandingkan snapshot produk antar scan cycle untuk mendeteksi perubahan secara otomatis.

### Jenis Perubahan yang Dideteksi

| Tipe | Severity | Deskripsi |
|------|----------|-----------|
| `price_changed` | WARNING (naik) / INFO (turun) | Harga seller berubah |
| `seller_changed` | WARNING | Seller yang terpasang berubah |
| `seller_status_changed` | CRITICAL (down) / INFO (pulih) | Status seller berubah (aktif/nonaktif) |
| `product_added` | INFO | Produk baru muncul di kategori |
| `product_removed` | CRITICAL | Produk hilang dari kategori |
| `max_price_changed` | INFO | Max price berubah |
| `product_status_changed` | WARNING (nonaktif) / INFO (aktif) | Status produk berubah |
| `better_seller_available` | WARNING | Ada seller lebih murah tersedia (dari proactive scan) |

### Smart Intervals (Category Priorities)

Kategori bisa diberi prioritas untuk frekuensi scan berbeda:

```json
"changeDetection": {
  "categoryPriorities": {
    "KWy9W4": "critical",
    "bg4dgB": "low"
  }
}
```

| Priority | Frekuensi | Contoh |
|----------|-----------|--------|
| `critical` | Setiap cycle | Pulsa, Data — perubahan harga cepat |
| `normal` (default) | Setiap 2 cycle | Kategori biasa |
| `low` | Setiap 4 cycle | Kategori jarang berubah |

### Storage

- SQLite database di `data/changes.db`
- Snapshot: hanya 2 terakhir per kategori (untuk diffing)
- Change log: disimpan selama `maxHistoryHours` (default 7 hari)
- Auto-pruning setiap `pruneIntervalHours` (default 24 jam)

### CLI

```bash
# Lihat perubahan 24 jam terakhir
python -m src.main changes

# Filter per tipe
python -m src.main changes --type price_changed

# Filter severity
python -m src.main changes --severity critical

# 48 jam terakhir, maks 100 hasil
python -m src.main changes --hours 48 --limit 100

# History per produk
python -m src.main changes --product qA2jYZ
```

---

## Proactive Seller Detection

Secara proaktif mencari seller yang lebih murah/baik untuk produk yang sedang aktif (sehat). Dua strategi:

### Strategy 1: Diff-Triggered (default ON)

Saat change detection mendeteksi **harga produk naik** melebihi threshold, otomatis fetch seller options dan cek apakah ada seller lebih murah.

- Trigger: harga naik >= `diffTriggerPriceIncreasePercent` (default 3%)
- Cost: ~0-10 request tambahan per cycle (hanya saat ada kenaikan harga)
- Selalu aktif jika `diffTriggered: true`

### Strategy 2: Rotational Sampling (default OFF)

Setiap scan cycle, ambil batch produk sehat yang belum dicek (atau sudah melewati cooldown), fetch seller options untuk masing-masing.

- Batch size: `batchSize` produk per cycle (default 50)
- Cooldown: tidak re-check produk sebelum `cooldownHours` (default 24 jam)
- Rotasi sampai semua produk tercakup
- Cost: ~50 request tambahan per cycle

### Konfigurasi

```json
"proactiveScan": {
  "enabled": true,
  "batchSize": 50,
  "minSavingsPercent": 5.0,
  "cooldownHours": 24,
  "diffTriggered": true,
  "diffTriggerPriceIncreasePercent": 3.0
}
```

| Field | Default | Deskripsi |
|-------|---------|-----------|
| `enabled` | `false` | Aktifkan rotational sampling (strategy 2) |
| `batchSize` | `50` | Jumlah produk yang dicek per cycle |
| `minSavingsPercent` | `5.0` | Threshold minimum selisih harga untuk alert (%) |
| `cooldownHours` | `24` | Jangan re-check produk sebelum N jam |
| `diffTriggered` | `true` | Aktifkan auto-check saat harga naik (strategy 1) |
| `diffTriggerPriceIncreasePercent` | `3.0` | Threshold kenaikan harga yang trigger check (%) |

### Budget Rate Limit

Dengan rate limit 100 req/min dan scan interval 5 menit:

| Komponen | Request/cycle |
|----------|---------------|
| Category scan | ~17 |
| Diff-triggered (strategy 1) | ~0-10 |
| Rotational sampling (strategy 2) | ~50 |
| **Total** | **~67-77** |
| **Sisa budget** | **~23-33/min** |

### Melihat Hasil

```bash
# CLI: filter hanya better seller findings
python -m src.main changes --type better_seller_available

# Dashboard: tab Changes, filter Type = "Better Seller"

# API: dedicated endpoint
GET /api/changes/better-sellers?hours=24
```

---

## Zone Management

Sistem untuk mengelola pembagian seller berdasarkan zona (geografis, regional, dll). Berguna saat satu produk dasar (misalnya "Mobile Legends Weekly Pass") dijual ke beberapa zona dengan seller yang berbeda-beda.

> Dokumentasi detail: [docs/ZONES.md](docs/ZONES.md)

### Konsep

| Komponen | Deskripsi |
|----------|-----------|
| **Rule** | Filter pattern yang harus cocok dengan deskripsi seller. Contoh: Rule "Zona Sumatra" = `["sumatra", "all region"]` |
| **Group** | Kumpulan produk sibling yang berbagi `product_id` dasar yang sama. Contoh: "ML Weekly Pass Zones" |
| **Assignment** | Menghubungkan satu buyer product ke satu group + satu rule |

### Cara Kerja

1. **Buat Rule** — definisikan pattern yang harus ada di deskripsi seller (semua pattern harus cocok, case-insensitive)
2. **Buat Group** — berdasarkan `product_id` dasar yang sama
3. **Assign produk** — hubungkan setiap buyer product ke group dan rule-nya
4. **Auto-filtering** — saat scan/modal seller, sistem otomatis:
   - Filter seller yang deskripsinya cocok dengan pattern zona
   - Exclude seller yang sudah dipakai oleh produk sibling lain

### Contoh

```
Product ID dasar: "MLWP_BASE" (ML Weekly Pass)

Buyer Products:
├── MLWP_SUM → Rule "Zona Sumatra" (patterns: ["sumatra"])
├── MLWP_JAV → Rule "Zona Jawa" (patterns: ["jawa", "java"])
└── MLWP_ALL → Rule "All Region" (patterns: ["all region"])

Saat MLWP_SUM bermasalah:
1. Ambil seller list untuk MLWP_BASE (1 API call)
2. Filter seller yang deskripsinya mengandung "sumatra"
3. Exclude seller yang sudah dipakai MLWP_JAV dan MLWP_ALL
4. Pilih seller terbaik dari yang tersisa (scoring tetap berlaku)
```

### Dashboard

- Tab **Zones** di sidebar — kelola Rules dan Groups
- Tab **Products** — tombol **Zone** per produk untuk assign zona langsung
- **Seller Modal** — otomatis menampilkan seller yang sesuai zona (jika produk ter-assign)
- **Preview** — preview seller yang cocok per zone rule di dalam group

### Integrasi dengan Scoring

Zone filtering adalah **pre-filter** sebelum scoring. Seller yang lolos zona tetap di-scoring dengan formula lengkap (harga 40%, koneksi 30%, SLA 20%, stok 10%, bonus preferred/review).

---

## Web Dashboard

### Start

```bash
python -m src.main dashboard
# Dashboard: http://localhost:3000
# Auto-login URL ditampilkan di terminal
```

### Fitur

**Tab Overview:**
- **Saldo** — tampilan saldo akun dengan tombol refresh
- **Account** — Login Digiflazz (VNC di headless), Switch Account
- **Monitor** — start/stop continuous monitoring
- **Aksi** — tombol: Validate Auth, Scan Closed, Auto-Switch, Activate All, Delete Gangguan, Open Digiflazz
- **Last Scan Summary** — total, sehat, gangguan (breakdown), diperbaiki, tanpa alternatif, better seller findings
- **Recent Logs** — SSE streaming log dari semua operasi

**Tab Products:**
- **Filter & Search** — filter by kategori, brand, status, seller, range harga, pencarian teks
- **Batch Operations** — select all, set max price, activate, deactivate, delete
- **Detail & Seller Modal** — lihat detail produk, ranking seller (zone-aware), switch seller manual
- **Zone Assignment** — tombol Zone per produk untuk assign zona langsung
- **Expandable Seller Description** — klik seller row di modal untuk lihat deskripsi lengkap

**Tab Sellers:**
- **Filter Bar** — search nama, min rating, sort (rating/products/name/last seen), faktur only, favorites only
- **Seller Table** — nama, rating (visual stars + angka), jumlah produk, faktur, last seen (relative time)
- **Actions per row** — toggle favorite (hit API Digiflazz), add/remove preferred seller, add/remove blocked seller
- **Cache** — data di-cache 30 menit, tombol Refresh untuk force fetch

**Tab Changes:**
- **Stats Cards** — total changes, critical, warning, info
- **By Type** — breakdown per tipe perubahan
- **Top Products** — 10 produk dengan perubahan terbanyak
- **Filter** — by hours (1h/6h/24h/48h/7d), type, severity, product search
- **Change Table** — time, severity badge, type, product, field, old/new value, % indicator untuk harga
- **Auto-refresh** — update otomatis setiap 30 detik saat tab aktif

**Tab Zones:**
- **Rules** — buat, edit, hapus zone rules (pattern matching global)
- **Product Groups** — buat group berdasarkan product_id, assign buyer products ke group + rule
- **Group Detail** — lihat assignments, assign/remove produk, preview seller matching
- **Seller Preview** — preview seller yang cocok per zone rule (live API call)

**Tab Logs:**
- **Realtime Logs** — full-page SSE streaming log

**Settings (modal):**
- **Full Config Editor** — semua section config bisa diedit via collapsible panels (Behavior, API, Monitor, Scoring, Product Cache, Seller Cache, Alerts, Dashboard, Change Detection, Proactive Scan)
- **Scoring Panel** — modal terpisah dengan slider weights, review bonus toggle, connection/SLA scores, preferred/blocked sellers (tag-style)
- **Save All** — simpan semua perubahan config ke file
- **Re-init Service** — hot-reload HTTP client untuk perubahan API settings (base URL, rate limit, timeout)
- **Auth Cookies** — form input manual cookies (backward compat)

### Dashboard API Routes

| Method | Path | Deskripsi |
|--------|------|-----------|
| POST | `/api/login` | Login dashboard (username/password) |
| POST | `/api/logout` | Logout dashboard |
| GET | `/api/status` | Status monitor, config, rate limit |
| GET | `/api/balance` | Saldo akun |
| POST | `/api/cookies` | Update auth cookies |
| POST | `/api/config` | Update dryRun/autoSwitch |
| GET | `/api/config/full` | Full config (sensitive fields masked) |
| PUT | `/api/config/full` | Update config (deep merge, Pydantic validated, hot-reload) |
| POST | `/api/action/reinit` | Re-initialize HTTP client (apply API settings) |
| POST | `/api/action/validate` | Validate auth |
| POST | `/api/action/scan-closed` | Scan produk gangguan |
| POST | `/api/action/auto-switch` | Auto-switch seller |
| POST | `/api/action/activate` | Activate semua produk |
| POST | `/api/action/delete` | Delete produk gangguan |
| POST | `/api/action/open-browser` | Buka browser dengan session |
| POST | `/api/monitor/start` | Start monitor |
| POST | `/api/monitor/stop` | Stop monitor |
| GET | `/api/logs` | SSE log stream |
| GET | `/api/changes` | Riwayat perubahan (params: hours, type, severity, product_id, limit, offset) |
| GET | `/api/changes/stats` | Statistik perubahan agregat (params: hours) |
| GET | `/api/changes/product/{id}` | Riwayat perubahan per produk |
| GET | `/api/changes/better-sellers` | Shortcut untuk better-seller-available changes |
| GET | `/api/products` | List produk dengan filter & pagination |
| GET | `/api/products/filters` | Opsi filter yang tersedia |
| GET | `/api/products/{id}/sellers` | Ranking seller untuk produk |
| POST | `/api/products/max-price` | Batch update max_price |
| POST | `/api/products/activate` | Batch activate produk |
| POST | `/api/products/deactivate` | Batch deactivate produk |
| POST | `/api/products/switch-seller` | Switch seller produk |
| POST | `/api/products/delete` | Batch delete produk |
| GET | `/api/sellers` | List semua seller (params: sort, min_rating, search, faktur, favorites, force_refresh) |
| POST | `/api/sellers/{id}/favorite` | Toggle seller favorite (body: {action: "add"/"remove"}) |
| GET | `/api/summary` | Scan summary dari product cache (tanpa API call) |
| POST | `/api/action/vnc-login` | Login Digiflazz via VNC (headless) atau browser (display) |
| GET | `/api/vnc/status` | Status VNC server (running/port) |
| POST | `/api/action/switch-account` | Hapus session, auth, cache untuk ganti akun |
| POST | `/api/ext/sync-cookies` | Sync cookies dari browser extension (auth: X-Dashboard-Password) |
| POST | `/api/ext/sync-curl` | Parse cURL command untuk extract cookies (auth: X-Dashboard-Password) |
| GET | `/api/zones/rules` | List semua zone rules |
| POST | `/api/zones/rules` | Buat zone rule baru |
| PUT | `/api/zones/rules/{id}` | Update zone rule |
| DELETE | `/api/zones/rules/{id}` | Hapus zone rule (cascade ke assignments) |
| GET | `/api/zones/groups` | List semua zone groups |
| GET | `/api/zones/groups/{id}` | Detail group + assignments |
| POST | `/api/zones/groups` | Buat zone group |
| PUT | `/api/zones/groups/{id}` | Rename zone group |
| DELETE | `/api/zones/groups/{id}` | Hapus zone group (cascade ke assignments) |
| POST | `/api/zones/assignments` | Assign produk ke group + rule |
| DELETE | `/api/zones/assignments/{buyer_product_id}` | Remove assignment |
| GET | `/api/zones/product/{buyer_product_id}` | Zone info + available groups/rules untuk produk |
| GET | `/api/zones/groups/{id}/preview` | Preview seller matching per zone rule (live API call) |

### Auto-login URL

Saat dashboard start, auto-login URL ditampilkan di terminal:
```
Auto-login URL: http://localhost:3000/?token=<hash>
```
Buka URL ini untuk langsung masuk tanpa login.

---

## Docker

### Build & Run

```bash
cd python

# Build dan jalankan
docker compose up -d --build

# Dashboard: http://localhost:3001
```

### docker-compose.yml

```yaml
services:
  digiflazz:
    build: .
    container_name: digiflazz-products
    restart: unless-stopped
    ports:
      - "3001:3000"       # Dashboard
      - "6080:6080"       # VNC login (noVNC)
    volumes:
      - ./config.json:/app/config.json:ro    # Config (edit di host)
      - digiflazz-data:/data                  # Session persistence
      - ./logs:/app/logs                      # Log files
    environment:
      - DIGIFLAZZ_SESSION_DIR=/data
      - NODE_OPTIONS=--no-deprecation
```

### Login untuk Docker

Docker container tidak punya GUI browser. Ada 4 opsi:

**Opsi 1: VNC Login (Recommended)**
1. Buka dashboard di `http://localhost:3001`
2. Klik **Login Digiflazz** — otomatis start VNC server
3. Tab baru terbuka ke `http://localhost:6080/vnc.html`
4. Login di browser virtual (termasuk 2FA)
5. Setelah berhasil, VNC otomatis ditutup

> Port VNC bisa diubah via environment variable `DIGIFLAZZ_VNC_PORT` (default: 6080). Pastikan port ini juga di-expose di docker-compose.

**Opsi 2: Sync session dari host**
```bash
python -m src.main validate    # Login di host
.\sync-session.ps1             # Copy ke container (Windows)
bash sync-session.sh           # Copy ke container (Linux)
```

**Opsi 3: Isi cookies manual via dashboard**
1. Buka dashboard, login
2. Settings > Auth Cookies, isi dari browser DevTools

**Opsi 4: Isi di config.json**
Isi section `auth` di `config.json` dengan cookies dari browser, lalu restart container.

### Commands di Docker

```bash
# Scan
docker compose run --rm digiflazz python -m src.main scan --category KWy9W4

# Balance
docker compose run --rm digiflazz python -m src.main balance

# Monitor
docker compose run --rm digiflazz python -m src.main monitor --auto-switch --no-dry-run

# Logs
docker compose logs -f
```

---

## Arsitektur

### File Structure

```
python/
├── src/
│   ├── main.py              # CLI entry point (argparse + asyncio)
│   ├── auth.py              # Browser login + encrypted session
│   ├── client.py            # httpx API client + retry + rate limit
│   ├── config.py            # Pydantic config & data models
│   ├── rate_limiter.py      # Async token bucket (100 req/min)
│   ├── seller_optimizer.py  # Multi-factor seller scoring
│   ├── product_updater.py   # Payload builder + batch operations
│   ├── product_monitor.py   # Scan / diagnose / resolve / monitor loop
│   ├── product_manager.py   # Interactive product management + product/seller cache
│   ├── change_models.py     # Pydantic models untuk change detection
│   ├── change_store.py      # SQLite persistence (snapshots, changes, samples)
│   ├── change_detector.py   # Diff engine: extract, compare, classify
│   ├── seller_scanner.py    # Proactive better seller detection
│   ├── zone_store.py        # Zone management (SQLite: rules, groups, assignments)
│   ├── alerter.py           # Rich console notifications
│   ├── logger.py            # Python logging + SSE broadcaster
│   └── web/
│       ├── app.py           # FastAPI app + auth middleware
│       ├── routes.py        # API routes + SSE + change history
│       ├── templates/       # Jinja2 HTML (index, login)
│       └── static/          # CSS, JS (dashboard frontend)
├── data/
│   ├── products.json        # Product cache (auto-generated)
│   ├── sellers.json         # Seller list cache (auto-generated)
│   ├── changes.db           # SQLite change history (auto-generated)
│   └── zones.db             # SQLite zone management (auto-generated)
├── config.json              # Runtime config
├── config.example.json      # Template config
├── pyproject.toml           # Dependencies
├── requirements.txt         # Pip requirements
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── .gitignore
├── sync-session.sh          # Copy session ke Docker (bash)
└── sync-session.ps1         # Copy session ke Docker (PowerShell)
```

### Tech Stack

| Package | Fungsi |
|---------|--------|
| `scrapling[fetchers]` | Browser automation (Camoufox + Playwright) untuk login & anti-bot |
| `httpx[http2]` | Async HTTP client untuk API calls |
| `fastapi` + `uvicorn` | Web dashboard (async) |
| `sse-starlette` | Server-Sent Events untuk realtime logs |
| `jinja2` | Dashboard HTML templating |
| `rich` | Colored CLI output, tables, prompts |
| `pydantic` | Config validation & data models |
| `cryptography` | Fernet encryption untuk session storage |
| `aiosqlite` | Async SQLite untuk change detection storage |

### Module Flow

```
main.py (CLI)
  ├── auth.py (AuthManager)
  │   ├── StealthyFetcher (browser login)
  │   └── Fernet (session encryption)
  ├── client.py (DigiflazzClient)
  │   ├── httpx.AsyncClient (HTTP requests)
  │   └── rate_limiter.py (token bucket)
  ├── seller_optimizer.py (scoring & ranking + review bonus)
  ├── product_updater.py (payloads & batch ops)
  ├── product_manager.py (interactive menu + product/seller cache)
  ├── product_monitor.py (scan/diagnose/resolve)
  │   ├── change_detector.py (diff-based change detection)
  │   │   └── change_store.py (SQLite: snapshots, changes)
  │   ├── seller_scanner.py (proactive better seller detection)
  │   └── zone_store.py (zone-aware seller selection)
  ├── alerter.py (rich console output)
  ├── logger.py (logging + SSE broadcast)
  └── web/ (FastAPI dashboard)
```

---

## Business Logic

### Diagnosa Produk

Setiap produk diperiksa kesehatannya. Produk **sehat** jika:
- `status_sellerSku == 1` (seller aktif)
- `seller_sku_id` ada (seller terpasang)

Produk **bermasalah** didiagnosa ke salah satu dari 3 penyebab:

| Penyebab | Kondisi | Aksi |
|----------|---------|------|
| `NO_SELLER` | `price` null, atau `seller` = "-", atau `seller_sku_code` null | Cari seller terbaik (ignore price ceiling) |
| `PRICE_EXCEEDS_MAX` | `price > max_price` | Cari seller lebih murah, atau naikkan max_price |
| `PRODUCT_INACTIVE` | Seller valid tapi `status_sellerSku != 1` | Cari seller aktif lain |

### Scoring Seller

Formula scoring multi-faktor:

```
Total = (price × 0.4) + (connection × 0.3) + (sla × 0.2) + (stock × 0.1)
      + review bonus
      + preferred seller bonus (+20)
```

| Faktor | Skor | Bobot/Bonus |
|--------|------|-------------|
| **Price** | 100 jika termurah, berkurang proporsional | 40% |
| **Connection** | IP=100, H2H=70 | 30% |
| **SLA** | H+0=100, H+1=60, H+2=30 | 20% |
| **Stock** | 100 jika unlimited/ada stok, 0 jika habis | 10% |
| **Review** | `(reviewAvg / 5.0) × reviewBonusMax`. Rating 5.0 = +15, rating 2.5 = +7.5 | Bonus (default max +15) |
| **Preferred** | +20 bonus jika seller masuk daftar preferred | Bonus +20 |

Review bonus bisa di-enable/disable dan max bonus bisa di-tune via config `scoring.reviewBonusEnabled` dan `scoring.reviewBonusMax`.

Jika score sama, seller diurutkan berdasarkan **harga termurah** (tiebreaker).

### Filter Seller

Sebelum scoring, seller difilter:
1. Harus aktif (`status_sellerSku == 1`)
2. Tidak di-block (`blockedSellers`)
3. Harga dalam batas (`price <= current_price × (1 + maxPriceIncreasePercent/100)`)

Untuk produk bermasalah (NO_SELLER, PRICE_EXCEEDS_MAX, PRODUCT_INACTIVE), filter harga (#3) diabaikan.

### Zone-Aware Seller Selection

Jika produk memiliki zone assignment, ada filter tambahan:
1. **Zone pattern matching** — hanya seller yang deskripsinya cocok dengan semua match patterns zona
2. **Sibling exclusion** — exclude seller yang sudah dipakai produk sibling (product_id sama)

Proses untuk grup zona:
1. **Satu API call** — semua sibling berbagi product_id yang sama, jadi cukup 1 fetch seller list
2. **Per-sibling filtering** — masing-masing sibling difilter berdasarkan rule zona-nya
3. **Progressive exclusion** — setelah seller dipilih untuk sibling A, seller tersebut di-exclude dari pilihan sibling B
4. **Full scoring** — seller yang lolos zona tetap di-scoring dengan formula lengkap

Lihat [docs/ZONES.md](docs/ZONES.md) untuk detail teknis.

### Batch Processing

- Maksimal **20 produk per request** (limitasi API Digiflazz)
- Buffer diisi sampai 20, lalu flush ke API
- Berlaku untuk: switch seller, activate, dan delete

### Preserve Max Price

Jika `preserveMaxPrice: true` (default):
```
max_price baru = max(max_price lama, harga seller baru)
```
Ini mencegah error `PRICE_EXCEEDS_MAX` di masa depan.

---

## API Endpoints Digiflazz

Base URL: `https://member.digiflazz.com/api/v1/buyer/product`

| Method | Path | Deskripsi |
|--------|------|-----------|
| GET | `/category` | Daftar kategori |
| GET | `/brand` | Daftar brand |
| GET | `/type` | Daftar tipe |
| GET | `/category/{id}/` | Produk per kategori (id=0 untuk semua, ~5.7MB) |
| GET | `/closed` | Produk bermasalah (server-filtered, efisien) |
| GET | `/seller/{productId}` | Daftar seller tersedia (~110KB) |
| POST | `/` | Update produk single |
| POST | `/update/multiple` | Batch update (max 20) |
| POST | `/multiple/delete` | Batch delete (max 20) |
| GET | `../account/balance` | Cek saldo (base path berbeda) |
| GET | `../seller` | List semua seller dengan rating (base path berbeda) |
| POST | `../favorite/seller/add/{id}` | Tambah seller ke favorit |
| POST | `../favorite/seller/remove/{id}` | Hapus seller dari favorit |

### Rate Limiting

- Server limit: 120 req/min
- Client limit: 100 req/min (safety margin)
- Token bucket pattern dengan sliding window
- Respects header `x-ratelimit-remaining` dari server
- Pause otomatis jika server remaining < 5
- Retry dengan exponential backoff: 2s, 4s, 8s (3 attempts)

---

## Troubleshooting

### "Playwright Sync API inside asyncio loop"
Login browser harus jalan di thread terpisah. Ini sudah dihandle otomatis via `run_in_executor`. Jika masih muncul, pastikan menggunakan versi terbaru.

### "SessionMiddleware must be installed"
Middleware ordering di FastAPI. Pastikan `AuthMiddleware` di-add **sebelum** `SessionMiddleware` (karena add_middleware LIFO).

### "Cannot open browser in headless environment"
Di Docker/server tanpa display. Solusi:
1. Login di host, sync session: `.\sync-session.ps1`
2. Isi cookies via dashboard web UI
3. Isi `auth` section di `config.json`

### "Max re-login attempts exceeded"
Session expired dan re-login gagal 2x. Restart app dan login ulang.

### Port 3000 sudah dipakai
Edit `docker-compose.yml` port mapping atau `config.json` dashboard port.

### Deprecation warning dari Node.js
Set environment variable: `NODE_OPTIONS=--no-deprecation`

### Browser redirect ke seller-area bukan buyer-area
Saat `open`, browser navigate explicit ke URL target setelah inject cookies. Jika masih redirect, coba:
```bash
python -m src.main open --url https://member.digiflazz.com/buyer-area/product
```
