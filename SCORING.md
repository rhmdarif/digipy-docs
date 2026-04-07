# Dokumentasi Sistem Scoring Seller — Digiflazz Product Manager

## Daftar Isi

1. [Pendahuluan](#1-pendahuluan)
2. [Arsitektur & Alur Proses](#2-arsitektur--alur-proses)
3. [Tahap 1: Filtering (Pra-Scoring)](#3-tahap-1-filtering-pra-scoring)
4. [Tahap 2: Scoring (Penilaian)](#4-tahap-2-scoring-penilaian)
5. [Tahap 3: Ranking & Seleksi](#5-tahap-3-ranking--seleksi)
6. [Konfigurasi Lengkap](#6-konfigurasi-lengkap)
7. [Contoh Kalkulasi](#7-contoh-kalkulasi)
8. [Dasar Penentuan Bobot](#8-dasar-penentuan-bobot)
9. [Referensi Kode Sumber](#9-referensi-kode-sumber)

---

## 1. Pendahuluan

### Tujuan

Sistem scoring bertujuan untuk memilih **seller terbaik** secara otomatis dari daftar seller yang tersedia di marketplace Digiflazz. Pemilihan dilakukan berdasarkan kombinasi faktor: harga, tipe koneksi, SLA (kecepatan proses), dan ketersediaan stok.

### Konteks Penggunaan

Scoring digunakan dalam dua skenario utama:

| Skenario | Trigger | Deskripsi |
|----------|---------|-----------|
| **Auto-switch produk gangguan** | Seller saat ini nonaktif/bermasalah | Sistem otomatis mencari seller pengganti terbaik |
| **Optimasi seller** | Pengguna meminta pencarian seller lebih baik | Membandingkan semua seller dan meranking berdasarkan skor |

### File Terkait

| File | Peran |
|------|-------|
| `src/seller_optimizer.py` | Implementasi filtering, scoring, dan ranking |
| `src/config.py` | Model data (ScoringConfig, ScoringWeights, ScoredSeller, dll.) |
| `src/product_monitor.py` | Konsumer scoring — memanggil `find_best_seller()` saat scan |
| `src/product_updater.py` | Eksekusi hasil scoring — mengirim payload update ke API |
| `config.json` | Konfigurasi semua parameter scoring |

---

## 2. Arsitektur & Alur Proses

### Diagram Alur Lengkap

```
                        +------------------+
                        |  Trigger:        |
                        |  - Monitor scan  |
                        |  - Manual search |
                        +--------+---------+
                                 |
                                 v
                    +---------------------------+
                    |  Fetch seller options      |
                    |  GET /seller/{productId}   |
                    +------------+--------------+
                                 |
                                 v
                    +---------------------------+
                    |  TAHAP 1: FILTERING        |
                    |  Eliminasi seller yang     |
                    |  tidak memenuhi syarat     |
                    +------------+--------------+
                                 |
                    Seller tidak lolos? --> Dibuang
                                 |
                                 v
                    +---------------------------+
                    |  TAHAP 2: SCORING          |
                    |  Hitung skor 4 faktor      |
                    |  + preferred bonus          |
                    +------------+--------------+
                                 |
                                 v
                    +---------------------------+
                    |  TAHAP 3: RANKING          |
                    |  Sort descending by score  |
                    |  Ambil rank #1             |
                    +------------+--------------+
                                 |
                                 v
                    +---------------------------+
                    |  Validasi: seller terbaik  |
                    |  != seller saat ini?        |
                    +------------+--------------+
                        |                |
                     Ya |                | Tidak
                        v                v
                  Return seller    Return None
                  terbaik          (skip)
```

### Alur di Kode

```python
# Entry point utama (seller_optimizer.py:26-59)
async def find_best_seller(product, allow_same_seller, ignore_price_ceiling):
    raw = await client.get_seller_options(product.id)     # 1. Fetch dari API
    filtered = _filter_sellers(raw, product)               # 2. Filter
    ranked = _score_and_rank(filtered, product)            # 3. Score & Rank
    return ranked[0] if ranked else None                   # 4. Return terbaik
```

---

## 3. Tahap 1: Filtering (Pra-Scoring)

Sebelum scoring dimulai, seller yang jelas tidak memenuhi syarat dieliminasi. Ada **dua mode** filtering:

### 3.1 Filter Normal (`_filter_sellers`)

Digunakan untuk optimasi seller biasa. Tiga kriteria **wajib** dipenuhi:

#### Kriteria 1: Status Aktif

```python
if s.get("status_sellerSku") != 1:
    continue  # ELIMINASI: seller tidak aktif
```

- **Field:** `status_sellerSku`
- **Syarat:** Harus bernilai `1` (aktif)
- **Alasan:** Seller dengan status selain 1 sedang gangguan/maintenance, tidak bisa menerima transaksi

#### Kriteria 2: Bukan Seller yang Di-block

```python
name = (s.get("seller") or "").lower()
code = (s.get("seller_sku_code") or "").lower()
if any(b.lower() in name or b.lower() in code for b in blocked):
    continue  # ELIMINASI: seller di-block
```

- **Field:** `seller` (nama) dan `seller_sku_code` (kode SKU)
- **Metode:** Substring matching, case-insensitive
- **Konfigurasi:** `scoring.blockedSellers` di `config.json`
- **Alasan:** Memungkinkan pengguna mem-blacklist seller tertentu yang memiliki track record buruk

#### Kriteria 3: Price Ceiling (Batas Harga Maksimum)

```python
max_allowed = current_price * (1 + max_increase / 100)
if current_price > 0 and s.get("price", 0) > max_allowed:
    continue  # ELIMINASI: harga terlalu mahal
```

- **Formula:** `Harga_Maks = Harga_Saat_Ini x (1 + maxPriceIncreasePercent / 100)`
- **Default:** Maksimum 10% kenaikan harga
- **Contoh:** Harga saat ini Rp100.000 → batas maksimum Rp110.000
- **Alasan:** Mencegah switch ke seller yang harganya jauh lebih mahal dari seller saat ini

### 3.2 Filter Basic (`_filter_sellers_basic`)

Digunakan saat **resolve produk gangguan** (`ignore_price_ceiling=True`). Hanya menerapkan:

- Kriteria 1: Status aktif
- Kriteria 2: Bukan seller di-block

**Price ceiling diabaikan** karena produk yang gangguan lebih prioritas untuk segera diperbaiki — mendapatkan seller aktif lebih penting daripada mempertahankan harga.

### 3.3 Tabel Ringkasan Filter

| Kriteria | Filter Normal | Filter Basic (Gangguan) |
|----------|:------------:|:----------------------:|
| Status aktif (`status_sellerSku == 1`) | Ya | Ya |
| Bukan seller di-block | Ya | Ya |
| Price ceiling (maks +10%) | Ya | **Tidak** |

---

## 4. Tahap 2: Scoring (Penilaian)

### 4.1 Formula Utama

Setiap seller yang lolos filter dinilai menggunakan **Weighted Additive Scoring Model**:

```
Total = (Score_Price  x W_Price)
      + (Score_Conn   x W_Connection)
      + (Score_SLA    x W_SLA)
      + (Score_Stock  x W_Stock)
      + Bonus_Preferred
```

Dengan bobot default:

| Faktor | Simbol | Bobot Default | Rentang Skor | Kontribusi Maks |
|--------|--------|:------------:|:------------:|:--------------:|
| Price | W_Price | **0.4** (40%) | 0 — 100 | 40.0 poin |
| Connection Type | W_Connection | **0.3** (30%) | 0 — 100 | 30.0 poin |
| SLA | W_SLA | **0.2** (20%) | 0 — 100 | 20.0 poin |
| Stock | W_Stock | **0.1** (10%) | 0 — 100 | 10.0 poin |
| **Preferred Bonus** | — | +20 flat | 0 atau 20 | 20.0 poin |

**Skor Maksimum Teoritis:** 100.0 (tanpa bonus) atau **120.0** (dengan preferred bonus)

### 4.2 Faktor 1: Price Score (Harga)

**Bobot: 40%** — Faktor dengan pengaruh terbesar.

```python
def _score_price(self, price, min_price):
    if not price or price <= 0 or not min_price or min_price <= 0:
        return 0                              # Harga tidak valid
    if price == min_price:
        return 100                            # Harga termurah = skor sempurna
    diff = ((price - min_price) / min_price) * 100
    return max(0, round(100 - diff))          # Skor turun seiring selisih %
```

#### Formula

```
Price_Score = 100 - ((Harga_Seller - Harga_Minimum) / Harga_Minimum x 100)
```

Dimana `Harga_Minimum` = harga termurah di antara **semua** seller yang lolos filter.

#### Karakteristik

| Kondisi | Skor |
|---------|:----:|
| Harga = termurah | **100** |
| Harga 5% di atas minimum | **95** |
| Harga 10% di atas minimum | **90** |
| Harga 50% di atas minimum | **50** |
| Harga 100%+ di atas minimum | **0** |
| Harga tidak valid / null | **0** |

#### Mengapa Relatif terhadap Minimum?

Scoring harga menggunakan perbandingan **relatif** terhadap harga termurah, bukan harga absolut. Ini karena:
- Rentang harga berbeda-beda per kategori produk (pulsa Rp5.000 vs token listrik Rp1.000.000)
- Yang penting adalah **seberapa kompetitif** harga seller dibanding kompetitor, bukan angka absolutnya

### 4.3 Faktor 2: Connection Type Score (Tipe Koneksi)

**Bobot: 30%** — Faktor kedua terbesar.

```python
def _score_connection_type(self, conn_type):
    scores = self.scoring.connection_type_scores
    return scores.get(conn_type or "", scores.get("", 0))
```

#### Nilai Default

| Tipe Koneksi | Skor | Deskripsi |
|:------------:|:----:|-----------|
| **IP** | **100** | Koneksi langsung via Internet Protocol — latensi rendah, proses cepat |
| **H2H** | **70** | Hub-to-Hub — melalui perantara/aggregator, latensi lebih tinggi |
| *(lainnya)* | **0** | Tipe tidak dikenal |

#### Mengapa IP > H2H?

- **IP (Internet Protocol):** Koneksi langsung antara buyer dan seller. Transaksi diproses real-time tanpa perantara. Kecepatan dan reliabilitas lebih tinggi.
- **H2H (Hub-to-Hub):** Melalui perantara/hub. Ada overhead tambahan untuk routing, potensi delay, dan titik kegagalan tambahan.

Gap skor 30 poin (100 vs 70) mencerminkan bahwa H2H masih layak digunakan, tetapi IP jelas lebih disukai.

### 4.4 Faktor 3: SLA Score (Service Level Agreement)

**Bobot: 20%**

```python
def _score_sla(self, sla_string):
    if not sla_string:
        return 0
    match = re.search(r"H\+(\d+)", sla_string, re.IGNORECASE)
    if not match:
        return 0
    key = f"H+{match.group(1)}"
    return self.scoring.sla_scores.get(key, 0)
```

#### Parsing SLA

SLA diekstrak dari field `seller_details.sla` menggunakan regex `H\+(\d+)`. Contoh:
- `"H+0"` → match, key = `"H+0"`
- `"Proses H+1 jam"` → match, key = `"H+1"`
- `""` atau `null` → tidak match, skor = 0

#### Nilai Default

| SLA | Skor | Arti |
|:---:|:----:|------|
| **H+0** | **100** | Proses langsung / instan — transaksi selesai dalam hitungan detik-menit |
| **H+1** | **60** | Proses dalam 1 jam — ada delay tapi masih acceptable |
| **H+2** | **30** | Proses dalam 2 jam — delay cukup signifikan |
| *(lainnya)* | **0** | SLA tidak diketahui atau > H+2 |

#### Mengapa Skor Turun Curam?

Penurunan dari H+0 (100) ke H+1 (60) sangat signifikan (-40 poin) karena:
- Untuk produk digital (pulsa, token, voucher), kecepatan proses adalah faktor kritis
- Pelanggan mengharapkan pengiriman instan
- Delay bisa menyebabkan komplain dan refund

### 4.5 Faktor 4: Stock Score (Ketersediaan Stok)

**Bobot: 10%** — Faktor dengan pengaruh terkecil.

```python
def _score_stock(self, seller):
    if seller.get("unlimited_stock"):
        return 100    # Stok unlimited
    if (seller.get("stock") or 0) > 0:
        return 100    # Ada stok
    return 0          # Stok habis
```

#### Nilai

| Kondisi | Skor |
|---------|:----:|
| `unlimited_stock == true` | **100** |
| `stock > 0` | **100** |
| `stock == 0` atau `null` | **0** |

#### Mengapa Biner (0 atau 100)?

Scoring stok bersifat **biner** karena:
- Yang penting adalah **ada atau tidak** stok, bukan jumlah persisnya
- Seller dengan stok 10 vs stok 10.000 sama-sama bisa melayani transaksi
- Stok 0 berarti seller tidak bisa melayani sama sekali

#### Mengapa Bobot Rendah (10%)?

- Sebagian besar seller aktif memiliki stok (sehingga faktor ini jarang menjadi pembeda)
- Seller tanpa stok seharusnya sudah ditandai nonaktif (`status_sellerSku != 1`) dan tereliminiasi di tahap filtering
- Bobot 10% berfungsi sebagai **safety net** untuk kasus edge dimana seller aktif tapi kehabisan stok

### 4.6 Bonus: Preferred Sellers

```python
if self.scoring.preferred_sellers:
    seller_name = (s.get("seller") or "").lower()
    if any(p.lower() in seller_name for p in self.scoring.preferred_sellers):
        total += 20
```

#### Mekanisme

- **Nilai:** +20 poin flat (di luar skala 0-100 per faktor)
- **Matching:** Substring, case-insensitive
- **Konfigurasi:** `scoring.preferredSellers` di `config.json`

#### Dampak +20 Bonus

Bonus 20 poin cukup signifikan untuk menggeser ranking:
- Setara dengan selisih harga ~50% (50 poin price x 0.4 = 20)
- Setara dengan upgrade dari H2H ke IP (30 poin x 0.3 = 9) + upgrade SLA (40 poin x 0.2 = 8) + stok (100 poin x 0.1 = 10) 
- Cukup untuk mendorong seller preferred naik 1-2 peringkat, tetapi **tidak cukup** untuk mengalahkan seller yang jauh lebih unggul di semua faktor

---

## 5. Tahap 3: Ranking & Seleksi

### 5.1 Sorting

```python
scored.sort(key=lambda x: x.score, reverse=True)
```

Semua seller yang sudah di-score diurutkan **descending** (skor tertinggi = rank 1).

### 5.2 Pembulatan Skor

```python
score = round(total * 10) / 10  # Pembulatan ke 1 desimal
```

Skor dibulatkan ke **1 angka desimal** untuk menghindari floating-point noise. Contoh: `82.00000000001` → `82.0`

### 5.3 Validasi Seller Terbaik

Setelah ranking, dilakukan pengecekan apakah seller terbaik **sama** dengan seller saat ini:

```python
if not allow_same_seller:
    best = ranked[0].seller
    if (
        best.id == product.seller_sku_id                              # ID sama
        or best.seller_sku_code == product.seller_sku_code            # SKU code sama
        or (best.seller == product.seller and best.seller != "-")     # Nama sama (bukan kosong)
    ):
        return None  # Skip — tidak perlu switch
```

**Alasan:** Jika seller terbaik ternyata sama dengan yang sudah terpasang, tidak ada alasan untuk melakukan switch. Return `None` berarti produk sudah optimal.

### 5.4 Output: ScoredSeller

Objek yang dikembalikan berisi:

```python
class ScoredSeller(BaseModel):
    seller: Seller                          # Data lengkap seller
    score: float                            # Skor final (1 desimal)
    breakdown: dict[str, float]             # Skor per faktor:
                                            #   - "price": 0-100
                                            #   - "connection": 0-100
                                            #   - "sla": 0-100
                                            #   - "stock": 0-100
    price_change: dict[str, Any] | None     # Perubahan harga:
                                            #   - "amount": selisih dalam Rupiah
                                            #   - "percent": selisih dalam %
```

---

## 6. Konfigurasi Lengkap

### 6.1 Blok Scoring di `config.json`

```json
{
  "scoring": {
    "weights": {
      "price": 0.4,
      "connectionType": 0.3,
      "sla": 0.2,
      "stock": 0.1
    },
    "connectionTypeScores": {
      "IP": 100,
      "H2H": 70
    },
    "slaScores": {
      "H+0": 100,
      "H+1": 60,
      "H+2": 30
    },
    "maxPriceIncreasePercent": 10,
    "preferredSellers": [],
    "blockedSellers": []
  }
}
```

### 6.2 Referensi Parameter

| Parameter | Tipe | Default | Deskripsi |
|-----------|------|---------|-----------|
| `weights.price` | float | 0.4 | Bobot faktor harga (0.0 — 1.0) |
| `weights.connectionType` | float | 0.3 | Bobot faktor tipe koneksi |
| `weights.sla` | float | 0.2 | Bobot faktor SLA |
| `weights.stock` | float | 0.1 | Bobot faktor stok |
| `connectionTypeScores` | object | `{"IP": 100, "H2H": 70}` | Mapping tipe koneksi ke skor |
| `slaScores` | object | `{"H+0": 100, ...}` | Mapping SLA ke skor |
| `maxPriceIncreasePercent` | int | 10 | Batas maks kenaikan harga (%) untuk filtering |
| `preferredSellers` | string[] | `[]` | Daftar nama seller yang diberi bonus +20 |
| `blockedSellers` | string[] | `[]` | Daftar nama seller yang dieliminasi |

### 6.3 Catatan Penting

- **Jumlah bobot tidak harus = 1.0**, tapi disarankan agar skor total mudah diinterpretasi (maks 100)
- **`connectionTypeScores` dan `slaScores` bisa ditambah** untuk tipe baru tanpa ubah kode
- **`preferredSellers` dan `blockedSellers`** menggunakan substring matching — `"tokopedia"` akan cocok dengan `"PT Tokopedia Digital"` dan `"tokopedia-h2h"`

---

## 7. Contoh Kalkulasi

### Skenario

Produk "TELKOMSEL 50K" saat ini menggunakan Seller X dengan harga Rp49.500. Seller X mengalami gangguan. Sistem mencari pengganti.

### Seller Tersedia (Setelah Filter)

| # | Seller | Harga | Koneksi | SLA | Stok | Preferred? |
|:-:|--------|------:|:-------:|:---:|:----:|:----------:|
| A | Indosat Digital | Rp48.000 | IP | H+0 | Unlimited | Tidak |
| B | Telkom Wholesale | Rp48.000 | H2H | H+0 | 500 | Tidak |
| C | Mitra Perkasa | Rp50.000 | IP | H+1 | Unlimited | Tidak |
| D | Jaya Cellular | Rp52.000 | IP | H+0 | 200 | Ya |

**Harga minimum** = Rp48.000 (Seller A dan B)

### Kalkulasi Detail

#### Seller A — Indosat Digital

| Faktor | Raw Score | Bobot | Weighted |
|--------|:---------:|:-----:|:--------:|
| Price: 48.000 = min → 100 | 100 | x 0.4 | **40.0** |
| Connection: IP → 100 | 100 | x 0.3 | **30.0** |
| SLA: H+0 → 100 | 100 | x 0.2 | **20.0** |
| Stock: unlimited → 100 | 100 | x 0.1 | **10.0** |
| Preferred: tidak | — | — | **0.0** |
| | | **TOTAL** | **100.0** |

#### Seller B — Telkom Wholesale

| Faktor | Raw Score | Bobot | Weighted |
|--------|:---------:|:-----:|:--------:|
| Price: 48.000 = min → 100 | 100 | x 0.4 | **40.0** |
| Connection: H2H → 70 | 70 | x 0.3 | **21.0** |
| SLA: H+0 → 100 | 100 | x 0.2 | **20.0** |
| Stock: 500 > 0 → 100 | 100 | x 0.1 | **10.0** |
| Preferred: tidak | — | — | **0.0** |
| | | **TOTAL** | **91.0** |

#### Seller C — Mitra Perkasa

| Faktor | Raw Score | Bobot | Weighted |
|--------|:---------:|:-----:|:--------:|
| Price: (50.000-48.000)/48.000 = 4.17% → 96 | 96 | x 0.4 | **38.4** |
| Connection: IP → 100 | 100 | x 0.3 | **30.0** |
| SLA: H+1 → 60 | 60 | x 0.2 | **12.0** |
| Stock: unlimited → 100 | 100 | x 0.1 | **10.0** |
| Preferred: tidak | — | — | **0.0** |
| | | **TOTAL** | **90.4** |

#### Seller D — Jaya Cellular

| Faktor | Raw Score | Bobot | Weighted |
|--------|:---------:|:-----:|:--------:|
| Price: (52.000-48.000)/48.000 = 8.33% → 92 | 92 | x 0.4 | **36.8** |
| Connection: IP → 100 | 100 | x 0.3 | **30.0** |
| SLA: H+0 → 100 | 100 | x 0.2 | **20.0** |
| Stock: 200 > 0 → 100 | 100 | x 0.1 | **10.0** |
| Preferred: ya → +20 | — | — | **+20.0** |
| | | **TOTAL** | **116.8** |

### Hasil Ranking

| Rank | Seller | Skor | Selisih Harga |
|:----:|--------|:----:|:-------------:|
| **1** | **Jaya Cellular** | **116.8** | +Rp2.500 (+5.1%) |
| 2 | Indosat Digital | 100.0 | -Rp1.500 (-3.0%) |
| 3 | Telkom Wholesale | 91.0 | -Rp1.500 (-3.0%) |
| 4 | Mitra Perkasa | 90.4 | +Rp500 (+1.0%) |

**Catatan:** Seller D (Jaya Cellular) memenangkan rank #1 meskipun **bukan termurah** berkat bonus preferred (+20). Tanpa bonus, skor D = 96.8 dan rank-nya turun ke #2.

---

## 8. Dasar Penentuan Bobot

### 8.1 Mengapa Price Mendapat Bobot Tertinggi (40%)?

Pada bisnis reselling produk digital, **margin keuntungan sangat tipis** (seringkali < 5% dari harga jual). Selisih harga beli Rp500-1.000 per transaksi bisa berdampak signifikan pada profitabilitas total. Oleh karena itu:

- Harga menjadi pertimbangan nomor satu
- Tapi tidak mendominasi (bukan 70-80%) karena harga murah tidak berguna jika transaksi gagal atau lambat

### 8.2 Mengapa Connection Type di Posisi Kedua (30%)?

Tipe koneksi menentukan **reliabilitas dan kecepatan fundamental** dari jalur transaksi:

- Koneksi IP yang direct memiliki failure rate lebih rendah
- Overhead routing di H2H menambah latensi dan titik kegagalan
- Untuk produk real-time (pulsa, token), koneksi yang stabil lebih berharga daripada penghematan kecil

### 8.3 Mengapa SLA Mendapat 20%?

SLA mengukur **komitmen waktu proses** dari seller:

- H+0 (instan) sangat berbeda pengalaman pelanggannya dibanding H+1 (1 jam)
- Namun SLA adalah **janji**, bukan jaminan — reliabilitas aktual juga bergantung pada koneksi
- Bobot 20% memberi penghargaan pada seller dengan SLA cepat tanpa mengalahkan faktor harga dan koneksi

### 8.4 Mengapa Stock Hanya 10%?

Stok adalah **prerequisite** bukan differentiator:

- Seller tanpa stok seharusnya sudah terfilter di tahap filtering (nonaktif)
- Di antara seller yang aktif, hampir semua memiliki stok
- 10% berfungsi sebagai tiebreaker dan safety net

### 8.5 Ringkasan Filosofi Bobot

```
Profitabilitas (Price 40%) > Reliabilitas (Connection 30%) > Kecepatan (SLA 20%) > Ketersediaan (Stock 10%)
```

Urutan ini mencerminkan bahwa dalam bisnis reselling digital:
1. Harus **menguntungkan** (price)
2. Harus **berhasil terkirim** (connection)
3. Harus **cepat sampai** (SLA)
4. Harus **tersedia** (stock) — biasanya sudah terjamin oleh filter status aktif

---

## 9. Referensi Kode Sumber

| Komponen | File | Baris |
|----------|------|:-----:|
| Class `SellerOptimizer` | `src/seller_optimizer.py` | 20-181 |
| `find_best_seller()` — entry point | `src/seller_optimizer.py` | 26-59 |
| `_filter_sellers()` — filter normal | `src/seller_optimizer.py` | 86-104 |
| `_filter_sellers_basic()` — filter gangguan | `src/seller_optimizer.py` | 61-74 |
| `_score_and_rank()` — scoring + ranking | `src/seller_optimizer.py` | 106-152 |
| `_score_price()` — skor harga | `src/seller_optimizer.py` | 154-160 |
| `_score_connection_type()` — skor koneksi | `src/seller_optimizer.py` | 162-164 |
| `_score_sla()` — skor SLA | `src/seller_optimizer.py` | 166-173 |
| `_score_stock()` — skor stok | `src/seller_optimizer.py` | 175-179 |
| Model `ScoringConfig` | `src/config.py` | 51-65 |
| Model `ScoringWeights` | `src/config.py` | 42-48 |
| Model `ScoredSeller` | `src/config.py` | 188-192 |
| `diagnose_product()` — diagnosis gangguan | `src/product_monitor.py` | 320-333 |
| `_resolve_unhealthy_product()` — penggunaan scoring | `src/product_monitor.py` | 203-226 |
