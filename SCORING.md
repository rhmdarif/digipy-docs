# Deployment Guide — Digiflazz Product Manager v2.3.0

Panduan teknis untuk deploy aplikasi di server (VPS/cloud).

---

## Daftar Isi

- [Requirements](#requirements)
- [Opsi Deploy](#opsi-deploy)
- [Deploy dengan Docker (Recommended)](#deploy-dengan-docker-recommended)
- [Deploy Bare Metal (tanpa Docker)](#deploy-bare-metal-tanpa-docker)
- [Reverse Proxy (Nginx)](#reverse-proxy-nginx)
- [SSL/HTTPS](#sslhttps)
- [Autentikasi (Login Digiflazz)](#autentikasi-login-digiflazz)
- [Monitoring & Maintenance](#monitoring--maintenance)
- [Keamanan](#keamanan)
- [Troubleshooting](#troubleshooting)

---

## Requirements

### Server

| Komponen | Minimum | Recommended |
|----------|---------|-------------|
| OS | Ubuntu 20.04+ / Debian 11+ | Ubuntu 22.04 LTS |
| CPU | 1 vCPU | 2 vCPU |
| RAM | 512 MB | 1 GB |
| Disk | 1 GB | 5 GB |
| Network | Public IP / domain | Public IP + domain + SSL |

### Software

| Software | Versi | Catatan |
|----------|-------|---------|
| Docker + Docker Compose | 24+ | Untuk deploy Docker |
| Python | 3.10+ | Untuk deploy bare metal |
| Node.js | 18+ | Untuk Playwright browser binaries (bare metal) |
| Nginx | 1.18+ | Optional, reverse proxy |
| Certbot | Latest | Optional, SSL certificate |

---

## Opsi Deploy

| Metode | Kelebihan | Kekurangan |
|--------|-----------|------------|
| **Docker** (recommended) | Setup cepat, isolated, mudah update | Butuh Docker installed |
| **Bare Metal** | Full control, tanpa overhead Docker | Setup manual, manage dependencies sendiri |

---

## Deploy dengan Docker (Recommended)

### 1. Persiapan Server

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Docker (jika belum)
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER

# Logout dan login kembali agar group docker aktif
exit
# ... login ulang ...

# Verifikasi
docker --version
docker compose version
```

### 2. Upload Project

```bash
# Dari local machine, upload ke server
scp -r ./digiflazz user@server:/opt/digiflazz

# Atau clone dari git
cd /opt
git clone <repo-url> digiflazz
```

### 3. Konfigurasi

```bash
cd /opt/digiflazz

# Copy template config
cp config.example.json config.json

# Edit config
nano config.json
```

**Config penting untuk production:**

```json
{
  "behavior": {
    "dryRun": false,
    "autoSwitch": true,
    "preserveMaxPrice": true
  },
  "dashboard": {
    "port": 3000,
    "username": "admin",
    "password": "GANTI_PASSWORD_KUAT",
    "sessionSecret": ""
  },
  "api": {
    "rateLimitPerMinute": 100,
    "requestTimeoutMs": 30000
  }
}
```

> **Penting:** Ganti `dashboard.password` dari default `changeme`. `sessionSecret` akan auto-generated saat pertama kali start.

### 4. Build & Start

```bash
cd /opt/digiflazz

# Build dan jalankan di background
docker compose up -d --build

# Cek status
docker compose ps

# Cek log
docker compose logs -f
```

Dashboard tersedia di `http://server-ip:3001`.

### 5. Login Digiflazz

Karena server tidak punya GUI browser, gunakan salah satu metode di bagian [Autentikasi](#autentikasi-login-digiflazz).

### 6. Update

```bash
cd /opt/digiflazz

# Pull perubahan
git pull

# Rebuild dan restart
docker compose up -d --build

# Cek log
docker compose logs -f --tail=50
```

### 7. Stop / Restart

```bash
# Stop
docker compose down

# Restart
docker compose restart

# Lihat log
docker compose logs -f --tail=100
```

---

## Deploy Bare Metal (tanpa Docker)

### 1. Install Dependencies

```bash
# Python 3.10+
sudo apt update
sudo apt install -y python3.10 python3.10-venv python3-pip

# Node.js (untuk Playwright browser binaries)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# System libraries untuk browser (headless Camoufox)
sudo apt install -y \
  libglib2.0-0 libnss3 libnspr4 libdbus-1-3 \
  libatk1.0-0 libatk-bridge2.0-0 libcups2 libdrm2 \
  libxkbcommon0 libxcomposite1 libxdamage1 libxfixes3 \
  libxrandr2 libgbm1 libpango-1.0-0 libcairo2 \
  libasound2 libatspi2.0-0 libxshmfence1 fonts-noto-cjk
```

### 2. Setup Aplikasi

```bash
# Clone / upload project
cd /opt
git clone <repo-url> digiflazz
cd digiflazz

# Virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -e .

# Install browser binaries
NODE_OPTIONS="--no-deprecation" scrapling install

# Copy dan edit config
cp config.example.json config.json
nano config.json

# Buat direktori
mkdir -p data logs
```

### 3. Test Manual

```bash
cd /opt/digiflazz
source .venv/bin/activate

# Test dashboard
python -m src.main dashboard
# Ctrl+C untuk stop
```

### 4. Systemd Service

Buat service file agar otomatis start saat boot:

```bash
sudo nano /etc/systemd/system/digiflazz.service
```

Isi:

```ini
[Unit]
Description=Digiflazz Product Manager Dashboard
After=network.target

[Service]
Type=simple
User=www-data
Group=www-data
WorkingDirectory=/opt/digiflazz
Environment=PATH=/opt/digiflazz/.venv/bin:/usr/bin
Environment=NODE_OPTIONS=--no-deprecation
ExecStart=/opt/digiflazz/.venv/bin/python -m src.main dashboard
Restart=always
RestartSec=10

# Logging
StandardOutput=journal
StandardError=journal

# Security hardening
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/opt/digiflazz/data /opt/digiflazz/logs /opt/digiflazz/config.json
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

```bash
# Set ownership
sudo chown -R www-data:www-data /opt/digiflazz

# Enable dan start
sudo systemctl daemon-reload
sudo systemctl enable digiflazz
sudo systemctl start digiflazz

# Cek status
sudo systemctl status digiflazz

# Lihat log
sudo journalctl -u digiflazz -f
```

### 5. Management Commands

```bash
# Stop
sudo systemctl stop digiflazz

# Restart
sudo systemctl restart digiflazz

# Log 
sudo journalctl -u digiflazz --since "1 hour ago"

# One-off command (scan, balance, dll)
cd /opt/digiflazz
sudo -u www-data .venv/bin/python -m src.main balance
sudo -u www-data .venv/bin/python -m src.main list-sellers
```

---

## Reverse Proxy (Nginx)

### Kenapa Pakai Nginx?

- Expose di port 80/443 (bukan 3001)
- SSL termination
- Rate limiting tambahan
- Custom domain

### Install & Konfigurasi

```bash
sudo apt install -y nginx
sudo nano /etc/nginx/sites-available/digiflazz
```

```nginx
server {
    listen 80;
    server_name digiflazz.yourdomain.com;

    # Redirect HTTP ke HTTPS (uncomment setelah setup SSL)
    # return 301 https://$host$request_uri;

    location / {
        proxy_pass http://127.0.0.1:3001;  # Docker port
        # proxy_pass http://127.0.0.1:3000;  # Bare metal port

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # SSE support (log streaming)
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 86400s;
        proxy_send_timeout 86400s;
    }

    # Deny access ke sensitive paths
    location ~ /\. {
        deny all;
    }
}
```

```bash
# Enable site
sudo ln -s /etc/nginx/sites-available/digiflazz /etc/nginx/sites-enabled/

# Test config
sudo nginx -t

# Reload
sudo systemctl reload nginx
```

> **Penting:** `proxy_buffering off` dan timeout tinggi diperlukan untuk SSE (Server-Sent Events) log streaming agar tidak terputus.

---

## SSL/HTTPS

### Dengan Certbot (Let's Encrypt)

```bash
# Install certbot
sudo apt install -y certbot python3-certbot-nginx

# Generate certificate
sudo certbot --nginx -d digiflazz.yourdomain.com

# Auto-renew sudah dikonfigurasi otomatis oleh certbot
# Test renewal
sudo certbot renew --dry-run
```

Setelah SSL aktif, update `config.json` jika perlu:

```json
{
  "dashboard": {
    "allowedOrigins": ["https://digiflazz.yourdomain.com"]
  }
}
```

---

## Autentikasi (Login Digiflazz)

Server headless tidak punya GUI browser. Ada 4 cara untuk setup cookies:

### Opsi 1: VNC Login via Dashboard (Recommended)

Cara termudah — login langsung dari dashboard menggunakan browser virtual (VNC).

**Prasyarat Docker:** Pastikan port VNC di-expose di `docker-compose.yml`:
```yaml
ports:
  - "3001:3000"       # Dashboard
  - "6080:6080"       # VNC login (noVNC)
```

**Langkah:**
1. Buka dashboard di browser: `http://server-ip:3001`
2. Login dengan credentials dashboard
3. Klik **Login Digiflazz** di tab Overview
4. Sistem otomatis start VNC server (Xvfb + x11vnc + noVNC)
5. Tab baru terbuka ke `http://server-ip:6080/vnc.html`
6. Login di browser virtual seperti biasa (termasuk 2FA)
7. Setelah berhasil login (masuk ke `/buyer-area`), cookies otomatis tersimpan
8. VNC server otomatis ditutup

**Environment Variables (opsional):**
| Variable | Default | Deskripsi |
|----------|---------|-----------|
| `DIGIFLAZZ_VNC_PORT` | `6080` | Port untuk noVNC websockify |
| `DIGIFLAZZ_VNC_DISPLAY` | `:99` | Xvfb virtual display identifier |

> **Catatan:** VNC membutuhkan package `xvfb`, `x11vnc`, dan `novnc` di container. Dockerfile sudah menyertakan dependency ini.

### Opsi 2: Sync Session dari Local

Login di komputer lokal (yang punya browser), lalu copy session ke server.

**Di komputer lokal:**
```bash
cd digiflazz
python -m src.main validate
# Browser terbuka, login manual (termasuk 2FA)
# Session tersimpan di ~/.digiflazz/session.enc
```

**Copy ke server (Docker):**
```bash
# Upload session file ke server
scp ~/.digiflazz/session.enc user@server:/tmp/session.enc

# Di server, copy ke container
docker cp /tmp/session.enc digiflazz-products:/data/session.enc

# Restart container
docker compose restart

# Hapus temp file
rm /tmp/session.enc
```

**Copy ke server (Bare Metal):**
```bash
# Upload langsung ke session dir di server
scp ~/.digiflazz/session.enc user@server:/opt/digiflazz/data/session.enc

# Atau jika pakai home dir
scp ~/.digiflazz/session.enc user@server:~/.digiflazz/session.enc

# Restart service
sudo systemctl restart digiflazz
```

### Opsi 3: Via Dashboard Web UI

1. Buka dashboard di browser: `http://server-ip:3001`
2. Login dengan credentials dashboard (admin/password)
3. Klik **Settings** > section **Auth Cookies**
4. Isi `x-csrf-token`, `x-xsrf-token`, dan `Cookie` string
5. Copy nilai-nilai ini dari browser DevTools saat login di Digiflazz:
   - Buka `https://member.digiflazz.com` di browser lokal
   - Login
   - DevTools (F12) > Network > klik request apapun ke digiflazz API
   - Copy header `x-csrf-token`, `x-xsrf-token`, dan `Cookie`

### Opsi 4: Isi di config.json

```json
{
  "auth": {
    "csrfToken": "paste-csrf-token-disini",
    "xsrfToken": "paste-xsrf-token-disini",
    "cookies": "paste-full-cookie-string-disini"
  }
}
```

Lalu restart service/container.

> **Catatan:** Session Digiflazz bisa expired. Saat expired, dashboard akan menampilkan error AUTH EXPIRED. Ulangi proses login dengan salah satu opsi di atas.

---

## Monitoring & Maintenance

### Health Check

```bash
# Docker
docker compose ps
docker compose logs --tail=20

# Bare metal
sudo systemctl status digiflazz
sudo journalctl -u digiflazz --since "10 min ago"

# Cek dashboard accessible
curl -s -o /dev/null -w "%{http_code}" http://localhost:3001/api/status
# Expected: 401 (not authenticated) atau 200
```

### Log Files

| Lokasi | Isi |
|--------|-----|
| `logs/digiflazz.log` | Application log (semua operasi) |
| Docker: `docker compose logs` | Container stdout/stderr |
| Bare metal: `journalctl -u digiflazz` | Systemd journal |

### Persistent Data

| File | Lokasi | Deskripsi |
|------|--------|-----------|
| `data/changes.db` | SQLite | Change detection history |
| `data/zones.db` | SQLite | Zone management (rules, groups, assignments) |
| `data/products.json` | JSON | Product cache (auto-expire 10 menit) |
| `data/sellers.json` | JSON | Seller list cache (auto-expire 30 menit) |
| `session.enc` | Docker: `/data/`, Host: `~/.digiflazz/` | Encrypted session cookies |

### Backup

```bash
# Backup config dan data
tar czf digiflazz-backup-$(date +%Y%m%d).tar.gz \
  config.json \
  data/ \
  logs/

# Docker: backup volume juga
docker run --rm \
  -v digiflazz_digiflazz-data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/session-backup.tar.gz -C /data .
```

### Disk Cleanup

Change detection database otomatis prune data lama (default: 7 hari). Untuk manual:

```bash
# Cek ukuran data
du -sh data/

# Log rotate (jika log file besar)
> logs/digiflazz.log
```

### Auto-start Monitoring

Untuk menjalankan monitor otomatis saat container start:

**Docker** — edit `docker-compose.yml` command:

```yaml
services:
  digiflazz:
    # ... config lain ...
    command: ["python", "-m", "src.main", "dashboard"]
    # Monitor bisa di-start via dashboard UI setelah login
```

Atau jalankan monitor via dashboard: **Tab Overview > Monitor > Start**.

---

## Keamanan

### Checklist

- [ ] **Ganti dashboard password** dari default `changeme`
- [ ] **Gunakan HTTPS** di production (Nginx + Certbot)
- [ ] **Jangan expose port 3001 langsung** ke internet — gunakan Nginx reverse proxy
- [ ] **Firewall** — hanya buka port 80, 443, dan SSH

```bash
# UFW firewall
sudo ufw allow ssh
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable

# Jangan allow port 3001 dari luar jika pakai nginx
# Hanya localhost yang bisa akses
```

- [ ] **config.json** berisi cookies/secrets — jangan commit ke git
- [ ] **session.enc** berisi encrypted session — jangan share
- [ ] **Batasi akses SSH** — gunakan key-based auth, disable password login

### Docker Security

```yaml
# docker-compose.yml — config.json read-only
volumes:
  - ./config.json:/app/config.json:ro
```

### Nginx Rate Limiting (Optional)

```nginx
# Di bagian http {} di /etc/nginx/nginx.conf
limit_req_zone $binary_remote_addr zone=digiflazz:10m rate=10r/s;

# Di server block
location / {
    limit_req zone=digiflazz burst=20 nodelay;
    proxy_pass http://127.0.0.1:3001;
    # ... proxy headers ...
}
```

---

## Troubleshooting

### Container tidak start

```bash
# Cek log
docker compose logs --tail=50

# Common issue: config.json tidak ada
# Fix: cp config.example.json config.json
```

### Dashboard tidak accessible

```bash
# Cek port binding
docker compose ps
# Pastikan port 3001 ter-binding

# Cek firewall
sudo ufw status

# Test dari server sendiri
curl http://localhost:3001/login.html
```

### AUTH EXPIRED

Session Digiflazz expired. Solusi:
1. Sync session ulang dari komputer lokal (Opsi 1)
2. Update cookies via dashboard Settings (Opsi 2)
3. Update di config.json (Opsi 3)

### SSE log streaming tidak jalan (via Nginx)

Pastikan Nginx config punya:
```nginx
proxy_buffering off;
proxy_cache off;
proxy_read_timeout 86400s;
```

### Memory tinggi

Camoufox browser binaries cukup besar. Pada server dengan RAM terbatas:
- Browser hanya dijalankan saat login (bukan selalu running)
- Setelah login, browser ditutup dan hanya httpx client yang jalan
- Jika tidak butuh auto-login di server, cukup sync session

### Permission denied pada data/

```bash
# Docker
docker compose exec digiflazz ls -la /app/data/

# Bare metal
sudo chown -R www-data:www-data /opt/digiflazz/data
sudo chown -R www-data:www-data /opt/digiflazz/logs
```

### Upgrade dari v2.1.0 ke v2.2.0

```bash
# Fitur baru v2.2.0 yang perlu config update:
# 1. sellerCache (optional, ada default)
# 2. scoring.reviewBonusEnabled (optional, default true)
# 3. scoring.reviewBonusMax (optional, default 15)

# Tidak ada breaking change — config lama tetap kompatibel.
# Field baru otomatis pakai default value jika tidak ada di config.json.

# Docker
git pull
docker compose up -d --build

# Bare metal
git pull
source .venv/bin/activate
pip install -e .
sudo systemctl restart digiflazz
```

### Upgrade dari v2.2.0 ke v2.3.0

```bash
# Fitur baru v2.3.0:
# 1. Zone Management (data/zones.db otomatis dibuat)
# 2. VNC Login (headless environments)
# 3. Switch Account (CLI + dashboard)
# 4. Zone-aware seller selection
# 5. Expandable seller description di modal

# Tidak ada breaking change — config lama tetap kompatibel.
# Zone database (data/zones.db) otomatis dibuat saat pertama kali diakses.
# Jika sebelumnya menggunakan schema zone lama, migrasi otomatis berjalan.

# Docker — tambahkan port VNC di docker-compose.yml:
#   ports:
#     - "6080:6080"       # VNC login
git pull
docker compose up -d --build

# Bare metal
git pull
source .venv/bin/activate
pip install -e .
sudo systemctl restart digiflazz
```
