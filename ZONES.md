# Dokumentasi Zone Management — Digiflazz Product Manager

## Daftar Isi

1. [Pendahuluan](#1-pendahuluan)
2. [Konsep & Terminologi](#2-konsep--terminologi)
3. [Database Schema](#3-database-schema)
4. [Zone Rules](#4-zone-rules)
5. [Zone Groups](#5-zone-groups)
6. [Zone Assignments](#6-zone-assignments)
7. [Zone-Aware Seller Selection](#7-zone-aware-seller-selection)
8. [API Endpoints](#8-api-endpoints)
9. [Dashboard UI](#9-dashboard-ui)
10. [Contoh Penggunaan](#10-contoh-penggunaan)
11. [Referensi Kode Sumber](#11-referensi-kode-sumber)

---

## 1. Pendahuluan

### Tujuan

Zone Management memungkinkan pembagian seller berdasarkan zona (geografis, regional, atau kriteria lain) untuk produk-produk yang memiliki **product_id dasar yang sama** (sibling products). Setiap sibling product di-assign ke zona tertentu, dan hanya seller yang cocok dengan zona tersebut yang bisa dipilih.

### Masalah yang Dipecahkan

Di Digiflazz, satu produk dasar (misalnya "Mobile Legends Weekly Pass") bisa memiliki beberapa buyer product yang menargetkan zona berbeda:

| Buyer Product ID | Target Zona | Seller yang Diinginkan |
|-----------------|-------------|----------------------|
| `MLWP_SUM` | Sumatra | Seller dengan deskripsi mengandung "sumatra" |
| `MLWP_JAV` | Jawa | Seller dengan deskripsi mengandung "jawa" |
| `MLWP_ALL` | All Region | Seller dengan deskripsi mengandung "all region" |

**Tanpa zone management:**
- Auto-switch bisa memilih seller yang sama untuk semua sibling → konflik
- Seller modal menampilkan semua seller tanpa filter → membingungkan
- User harus manual memastikan seller berbeda per zona

**Dengan zone management:**
- Auto-switch otomatis memfilter seller per zona dan menghindari duplikat
- Seller modal hanya menampilkan seller yang relevan
- Satu API call untuk semua sibling (efisien)

### File Terkait

| File | Peran |
|------|-------|
| `src/zone_store.py` | SQLite persistence — CRUD rules, groups, assignments, queries |
| `src/web/routes.py` | API endpoints untuk zone management + zone-aware seller filtering |
| `src/product_monitor.py` | Zone-aware scan loop — `_resolve_zone_group()` |
| `src/seller_optimizer.py` | `find_best_seller_for_zone()` — zone-aware scoring |
| `src/web/static/app.js` | Dashboard UI — Zones tab, zone modal, seller preview |
| `src/web/templates/index.html` | HTML template — Zones section |

---

## 2. Konsep & Terminologi

### Zone Rule

Filter pattern **reusable** yang didefinisikan secara global. Setiap rule berisi:
- **name** — nama deskriptif (contoh: "Zona Sumatra")
- **match_patterns** — array string yang **semua** harus cocok (AND logic) di deskripsi seller

Contoh:
```json
{
  "name": "Zona Sumatra",
  "match_patterns": ["sumatra"]
}
```

Pattern matching:
- **Case-insensitive** — "sumatra" cocok dengan "SUMATRA", "Sumatra", "All Region kecuali Sumatra"
- **Substring matching** — pattern "java" cocok dengan "jawa/java region"
- **AND logic** — semua pattern harus cocok. Pattern `["all region", "kecuali my"]` cocok dengan "All Region kecuali MY,SG" tapi tidak dengan "All Region" saja

### Zone Group

Kumpulan **sibling products** yang berbagi `product_id` dasar yang sama. Setiap group:
- **product_id** — base product ID dari Digiflazz (bukan buyer product ID)
- **name** — nama deskriptif
- **assignments** — daftar buyer products yang di-assign ke group beserta rule-nya

### Zone Assignment

Link antara satu buyer product, satu group, dan satu rule:
- **buyer_product_id** — ID unik buyer product (contoh: "MLWP_SUM")
- **group_id** — group yang berisi sibling products
- **zone_rule_id** — rule yang mendefinisikan zona untuk produk ini

Satu buyer product hanya bisa memiliki **satu assignment** (upsert behavior).

### Sibling Products

Produk-produk buyer yang memiliki `product_id` dasar yang sama. Contoh:

```
product_id: "gx8QBg" (Mobile Legends Weekly Pass)
├── Buyer ID: "MpJOx1" (zona Sumatra)
├── Buyer ID: "pre30788793" (zona Jawa)
└── Buyer ID: "KpL2m9" (zona All Region)
```

Semua sibling berbagi seller list yang sama (karena product_id sama), tapi masing-masing harus menggunakan seller yang berbeda sesuai zona-nya.

---

## 3. Database Schema

Database: `data/zones.db` (SQLite, WAL mode, foreign keys enabled)

### Tabel `zone_rules`

```sql
CREATE TABLE zone_rules (
    id              TEXT PRIMARY KEY,       -- UUID
    name            TEXT NOT NULL,          -- Nama rule
    match_patterns  TEXT NOT NULL,          -- JSON array of lowercase strings
    created_at      REAL NOT NULL           -- Unix timestamp
);
```

### Tabel `zone_groups`

```sql
CREATE TABLE zone_groups (
    id          TEXT PRIMARY KEY,           -- UUID
    product_id  TEXT NOT NULL UNIQUE,       -- Base product_id (satu group per product_id)
    name        TEXT NOT NULL,
    created_at  REAL NOT NULL
);
CREATE INDEX idx_zg_product_id ON zone_groups(product_id);
```

### Tabel `zone_assignments`

```sql
CREATE TABLE zone_assignments (
    id                TEXT PRIMARY KEY,     -- UUID
    group_id          TEXT NOT NULL REFERENCES zone_groups(id) ON DELETE CASCADE,
    zone_rule_id      TEXT NOT NULL REFERENCES zone_rules(id) ON DELETE CASCADE,
    buyer_product_id  TEXT NOT NULL UNIQUE, -- Satu product hanya bisa satu assignment
    assigned_at       REAL NOT NULL
);
CREATE INDEX idx_za_group   ON zone_assignments(group_id);
CREATE INDEX idx_za_rule    ON zone_assignments(zone_rule_id);
CREATE INDEX idx_za_product ON zone_assignments(buyer_product_id);
```

### Cascade Deletes

- Hapus **zone rule** → semua assignments yang menggunakan rule tersebut otomatis terhapus
- Hapus **zone group** → semua assignments dalam group tersebut otomatis terhapus

### Migrasi

Sistem otomatis mendeteksi dan migrasi dari schema lama (`zone_definitions` tabel tunggal) ke schema v2 (3 tabel terpisah) saat `open()` dipanggil.

---

## 4. Zone Rules

### CRUD Operations

| Operasi | Method | Deskripsi |
|---------|--------|-----------|
| Create | `create_rule(name, match_patterns)` | Buat rule baru. Patterns otomatis di-lowercase dan di-strip |
| Read All | `get_rules()` | Semua rules, sorted by name, dengan `usage_count` |
| Read One | `get_rule(rule_id)` | Satu rule by ID |
| Update | `update_rule(rule_id, name, match_patterns)` | Update nama dan patterns |
| Delete | `delete_rule(rule_id)` | Hapus rule + cascade ke assignments |

### Pattern Matching Function

```python
def seller_matches_zone(deskripsi: str | None, match_patterns: list[str]) -> bool
```

Mengembalikan `True` jika **semua** patterns ada di `deskripsi` (case-insensitive substring matching).

```python
# Contoh
seller_matches_zone("All Region kecuali MY,SG", ["all region", "kecuali my"])  # True
seller_matches_zone("All Region kecuali MY,SG", ["sumatra"])                    # False
seller_matches_zone("Zona Sumatra Utara", ["sumatra"])                          # True
seller_matches_zone(None, ["sumatra"])                                          # False
seller_matches_zone("", [])                                                     # True (empty patterns = match all)
```

### Tips Membuat Rule

1. **Gunakan pattern spesifik** — `["sumatra"]` lebih baik dari `["sum"]` (menghindari false positive)
2. **Gunakan multiple patterns untuk presisi** — `["all region", "kecuali my"]` lebih spesifik dari `["all region"]`
3. **Test dengan Preview** — gunakan fitur Preview di dashboard untuk melihat seller mana yang cocok sebelum assign

---

## 5. Zone Groups

### CRUD Operations

| Operasi | Method | Deskripsi |
|---------|--------|-----------|
| Create | `create_group(product_id, name)` | Buat group. product_id harus unik (1 group per product_id) |
| Read All | `get_groups()` | Semua groups dengan `assignment_count` |
| Read Detail | `get_group(group_id)` | Detail group + nested `assignments` array |
| Update | `update_group(group_id, name)` | Rename group |
| Delete | `delete_group(group_id)` | Hapus group + cascade ke assignments |
| By Product ID | `get_group_by_product_id(product_id)` | Cari group berdasarkan base product_id |

### Constraint

- **Satu group per product_id** — tidak bisa membuat dua group untuk product_id yang sama (`UNIQUE` constraint)
- product_id yang dimaksud adalah **base product_id** dari Digiflazz, bukan buyer product ID

---

## 6. Zone Assignments

### Operations

| Operasi | Method | Deskripsi |
|---------|--------|-----------|
| Assign | `assign_product(group_id, zone_rule_id, buyer_product_id)` | Assign product ke group + rule. Upsert: jika product sudah di-assign, assignment lama di-replace |
| Unassign | `unassign_product(buyer_product_id)` | Hapus assignment |

### Query Methods

| Method | Return | Deskripsi |
|--------|--------|-----------|
| `get_zone_for_product(buyer_product_id)` | `dict \| None` | Zone info untuk produk: zone_rule_id, zone_name, match_patterns, group_id, group_product_id |
| `get_sibling_assignments(group_product_id)` | `list[dict]` | Semua buyer products + zone rule info untuk satu base product_id |
| `get_all_zone_product_ids()` | `set[str]` | Set semua buyer_product_ids yang punya zone assignment |

---

## 7. Zone-Aware Seller Selection

### Alur di Monitor Scan (`product_monitor.py`)

```
scan_category()
    │
    ├── 1. Get all zone-managed product IDs
    │   └── zone_store.get_all_zone_product_ids()
    │
    ├── 2. Separate unhealthy products: zone vs non-zone
    │   ├── zone_unhealthy → group by product_id
    │   └── non_zone_unhealthy → standard _resolve_unhealthy_product()
    │
    ├── 3. For each sibling group:
    │   └── _resolve_zone_group(siblings, assignments, result)
    │       │
    │       ├── a. Fetch seller list ONCE (shared product_id)
    │       │
    │       ├── b. Build used_seller_ids (sellers already in use by healthy siblings)
    │       │
    │       └── c. For each unhealthy sibling:
    │           ├── Get match_patterns from assignment
    │           ├── find_best_seller_for_zone(product,
    │           │     match_patterns, excluded_seller_ids, seller_list)
    │           ├── Add chosen seller to used_seller_ids
    │           └── Add to batch update buffer
    │
    └── 4. Flush batch update to API
```

### `find_best_seller_for_zone()` di `seller_optimizer.py`

```python
async def find_best_seller_for_zone(
    self,
    product: Product,
    *,
    match_patterns: list[str],           # Pattern zona
    excluded_seller_ids: set[str],       # Seller sibling yang sudah dipakai
    seller_list: list[dict] | None,      # Pre-fetched (hemat API call)
    allow_same_seller: bool = False,
    ignore_price_ceiling: bool = False,
) -> ScoredSeller | None:
```

Pipeline:
1. Filter standar (aktif, tidak di-block, price ceiling)
2. **Zone filter** — `seller_matches_zone(deskripsi, match_patterns)`
3. **Sibling exclusion** — remove seller yang ID-nya di `excluded_seller_ids`
4. Score & rank dengan formula standar (harga 40%, koneksi 30%, SLA 20%, stok 10%, bonus)
5. Return seller terbaik atau `None`

### Zone-Aware Seller Modal (`routes.py`)

Endpoint `GET /api/products/{product_id}/sellers` juga zone-aware:

```python
# 1. Resolve base product_id dari product list
# 2. Fetch seller list dengan product_id (bukan buyer ID)
# 3. Build excluded_ids dari sibling products (product_id sama, seller_sku_id berbeda)
# 4. Jika produk punya zone assignment:
#    - Filter seller by match_patterns
#    - Exclude sibling sellers
# 5. Jika tidak ada zone tapi ada siblings:
#    - Hanya exclude sibling sellers
```

---

## 8. API Endpoints

Base path: `/api/zones`

### Zone Rules

#### `GET /api/zones/rules`

List semua zone rules.

**Response:**
```json
{
  "rules": [
    {
      "id": "uuid-1",
      "name": "Zona Sumatra",
      "match_patterns": ["sumatra"],
      "created_at": 1712345678.0,
      "usage_count": 3
    }
  ]
}
```

#### `POST /api/zones/rules`

Buat zone rule baru.

**Request Body:**
```json
{
  "name": "Zona Jawa",
  "match_patterns": ["jawa", "java"]
}
```

**Response:**
```json
{
  "ok": true,
  "rule": {
    "id": "uuid-2",
    "name": "Zona Jawa",
    "match_patterns": ["jawa", "java"],
    "created_at": 1712345700.0
  }
}
```

#### `PUT /api/zones/rules/{rule_id}`

Update zone rule.

**Request Body:**
```json
{
  "name": "Zona Jawa Updated",
  "match_patterns": ["jawa", "java", "sunda"]
}
```

#### `DELETE /api/zones/rules/{rule_id}`

Hapus zone rule. Cascade: semua assignments yang menggunakan rule ini otomatis terhapus.

---

### Zone Groups

#### `GET /api/zones/groups`

List semua zone groups.

**Response:**
```json
{
  "groups": [
    {
      "id": "uuid-g1",
      "product_id": "gx8QBg",
      "name": "ML Weekly Pass Zones",
      "created_at": 1712345678.0,
      "assignment_count": 3
    }
  ]
}
```

#### `GET /api/zones/groups/{group_id}`

Detail group dengan assignments.

**Response:**
```json
{
  "group": {
    "id": "uuid-g1",
    "product_id": "gx8QBg",
    "name": "ML Weekly Pass Zones",
    "created_at": 1712345678.0,
    "assignments": [
      {
        "id": "uuid-a1",
        "buyer_product_id": "MpJOx1",
        "assigned_at": 1712345700.0,
        "rule_id": "uuid-1",
        "rule_name": "Zona Sumatra",
        "match_patterns": ["sumatra"]
      }
    ]
  }
}
```

#### `POST /api/zones/groups`

Buat zone group baru.

**Request Body:**
```json
{
  "product_id": "gx8QBg",
  "name": "ML Weekly Pass Zones"
}
```

#### `PUT /api/zones/groups/{group_id}`

Rename zone group.

**Request Body:**
```json
{
  "name": "New Group Name"
}
```

#### `DELETE /api/zones/groups/{group_id}`

Hapus zone group. Cascade: semua assignments dalam group ini otomatis terhapus.

---

### Zone Assignments

#### `POST /api/zones/assignments`

Assign buyer product ke group + rule.

**Request Body:**
```json
{
  "group_id": "uuid-g1",
  "zone_rule_id": "uuid-1",
  "buyer_product_id": "MpJOx1"
}
```

**Behavior:** Jika buyer_product_id sudah punya assignment, assignment lama di-replace (upsert).

#### `DELETE /api/zones/assignments/{buyer_product_id}`

Remove assignment untuk buyer product.

---

### Zone Info & Preview

#### `GET /api/zones/product/{buyer_product_id}`

Zone assignment info untuk satu buyer product + semua groups/rules yang tersedia.

**Response:**
```json
{
  "current": {
    "id": "uuid-a1",
    "group_id": "uuid-g1",
    "zone_rule_id": "uuid-1",
    "buyer_product_id": "MpJOx1",
    "assigned_at": 1712345700.0,
    "rule_name": "Zona Sumatra",
    "match_patterns": ["sumatra"],
    "group_name": "ML Weekly Pass Zones"
  },
  "groups": [...],
  "rules": [...]
}
```

`current` = `null` jika produk belum di-assign ke zona.

#### `GET /api/zones/groups/{group_id}/preview`

Preview: seller mana yang cocok untuk setiap rule di group. **Melakukan live API call** ke Digiflazz untuk fetch seller list.

**Response:**
```json
{
  "group": {...},
  "preview": [
    {
      "rule_id": "uuid-1",
      "rule_name": "Zona Sumatra",
      "match_patterns": ["sumatra"],
      "products": ["MpJOx1"],
      "matching_sellers": [
        {
          "id": "seller-1",
          "seller": "PT Digital Sumatra",
          "deskripsi": "Layanan zona Sumatra dan sekitarnya",
          "price": 48000,
          "connection_type": "IP",
          "status_sellerSku": 1
        }
      ],
      "match_count": 5
    }
  ]
}
```

---

## 9. Dashboard UI

### Tab Zones

Sidebar navigation: klik **Zones** untuk membuka.

#### Sub-tab Rules

- **Daftar rules** — card per rule menampilkan nama, patterns, usage count
- **Create Rule** — modal: input nama + patterns (satu per baris di textarea)
- **Edit Rule** — modal pre-filled dengan data rule saat ini
- **Delete Rule** — konfirmasi sebelum hapus (cascade warning)

#### Sub-tab Product Groups

- **Daftar groups** — card per group menampilkan nama, product_id, jumlah assignments
- **Create Group** — modal: input nama + base product_id
- **Delete Group** — konfirmasi sebelum hapus (cascade warning)
- **Click group** → buka Group Detail

#### Group Detail

- **Back button** — kembali ke list groups
- **Assignments table** — buyer_product_id, rule name, patterns, actions
- **Assign Product** — modal: pilih buyer_product_id + zone rule dari dropdown
- **Remove assignment** — hapus assignment per produk
- **Preview Zones** — buka modal preview (live seller matching per rule)

### Per-Product Zone Assignment

Di tab **Products**, setiap baris produk memiliki tombol **Zone** yang membuka modal:
- Menampilkan assignment saat ini (jika ada)
- Dropdown untuk pilih group dan rule
- Tombol Assign / Remove
- Tidak perlu navigasi ke tab Zones

### Seller Modal (Zone-Aware)

Saat membuka Seller Modal untuk produk yang ter-assign ke zona:
- Hanya menampilkan seller yang cocok dengan zone patterns
- Seller yang sudah dipakai sibling otomatis disembunyikan
- Seller description bisa di-expand (klik baris seller)

---

## 10. Contoh Penggunaan

### Skenario: Game Voucher dengan Zona Regional

**Langkah 1: Buat Zone Rules**

```
Rule 1: "Zona Sumatra"     → patterns: ["sumatra"]
Rule 2: "Zona Jawa"        → patterns: ["jawa"]
Rule 3: "All Region"       → patterns: ["all region"]
```

**Langkah 2: Buat Zone Group**

```
Group: "Game Voucher XYZ Zones"
Product ID: "gx8QBg"
```

**Langkah 3: Assign Products**

```
Buyer Product "MpJOx1" → Group "Game Voucher XYZ" + Rule "Zona Sumatra"
Buyer Product "pre30788793" → Group "Game Voucher XYZ" + Rule "Zona Jawa"
Buyer Product "KpL2m9" → Group "Game Voucher XYZ" + Rule "All Region"
```

**Langkah 4: Otomatis Berjalan**

Saat monitor scan mendeteksi `MpJOx1` bermasalah:

1. Sistem mendeteksi `MpJOx1` ada di zone group
2. Fetch seller list untuk `gx8QBg` (1 API call)
3. Filter seller yang deskripsinya mengandung "sumatra"
4. Exclude seller yang sudah dipakai `pre30788793` dan `KpL2m9`
5. Score & rank seller yang tersisa
6. Switch ke seller terbaik

Jika `pre30788793` juga bermasalah di cycle yang sama:
- Seller yang sudah dipilih untuk `MpJOx1` otomatis di-exclude
- Jadi tidak akan ada dua sibling yang menggunakan seller yang sama

### Preview di Dashboard

Sebelum melakukan assignment, gunakan **Preview Zones** untuk melihat:
- Berapa seller yang cocok per rule
- Seller mana saja yang cocok
- Apakah ada rule yang tidak ada seller yang cocok (pattern terlalu ketat)

---

## 11. Referensi Kode Sumber

| Komponen | File | Deskripsi |
|----------|------|-----------|
| `ZoneStore` class | `src/zone_store.py` | SQLite CRUD + queries |
| `seller_matches_zone()` | `src/zone_store.py:41` | Pattern matching function |
| `_migrate_if_needed()` | `src/zone_store.py` | Schema v1 → v2 migration |
| `_resolve_zone_group()` | `src/product_monitor.py` | Zone-aware scan resolution |
| `find_best_seller_for_zone()` | `src/seller_optimizer.py` | Zone-aware scoring |
| Zone API routes | `src/web/routes.py` | `/api/zones/*` endpoints |
| Zone-aware seller endpoint | `src/web/routes.py` | `GET /api/products/{id}/sellers` |
| Zone UI (JS) | `src/web/static/app.js` | `initZones()`, `loadZoneRules()`, `renderZoneRules()`, `loadZoneGroups()`, `renderZoneGroups()`, `openGroupDetail()`, `showZoneModal()` |
| Zone HTML | `src/web/templates/index.html` | `#sectionZones`, zone modals |
