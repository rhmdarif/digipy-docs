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

## 4. Zone Rules

### Pattern Matching Function

Mengembalikan `True` jika **semua** patterns ada di `deskripsi` (case-insensitive substring matching).

### Tips Membuat Rule

1. **Gunakan pattern spesifik** — `["sumatra"]` lebih baik dari `["sum"]` (menghindari false positive)
2. **Gunakan multiple patterns untuk presisi** — `["all region", "kecuali my"]` lebih spesifik dari `["all region"]`
3. **Test dengan Preview** — gunakan fitur Preview di dashboard untuk melihat seller mana yang cocok sebelum assign

---

## 5. Zone Groups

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

Pipeline:
1. Filter standar (aktif, tidak di-block, price ceiling)
2. **Zone filter** — `seller_matches_zone(deskripsi, match_patterns)`
3. **Sibling exclusion** — remove seller yang ID-nya di `excluded_seller_ids`
4. Score & rank dengan formula standar (harga 40%, koneksi 30%, SLA 20%, stok 10%, bonus)
5. Return seller terbaik atau `None`

### Zone-Aware Seller Modal (`routes.py`)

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

## 8. Dashboard UI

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
