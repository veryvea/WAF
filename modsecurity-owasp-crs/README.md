# 🛡️ ModSecurity + OWASP CRS — Instalasi & Konfigurasi WAF di Apache

> **Seri Lab:** Blue Team SOC Lab  
> **YouTube:** [▶️ Tonton Tutorial di YouTube](https://youtu.be/PAtmTpXpv-E?si=htXzLzbegiFELrni)  
> **Kategori:** `WAF Configuration, Web Server Security`

---

## 📋 Deskripsi

Lab ini menginstall dan mengkonfigurasi **ModSecurity** sebagai WAF (Web Application Firewall) pada Apache, lalu mengintegrasikannya dengan **OWASP Core Rule Set (CRS)** — koleksi rules terbesar dan paling banyak digunakan untuk mendeteksi serangan web seperti SQLi, XSS, RCE, dan banyak lagi.

---

## 🎬 Video Tutorial

[![ModSecurity + OWASP CRS - WAF di Apache](https://img.youtube.com/vi/PAtmTpXpv-E/maxresdefault.jpg)](https://youtu.be/PAtmTpXpv-E?si=htXzLzbegiFELrni)

> 📺 **[Tonton di YouTube → ModSecurity + OWASP CRS: Instalasi & Konfigurasi WAF di Apache](https://youtu.be/PAtmTpXpv-E?si=htXzLzbegiFELrni)**

---

## 🏗️ Arsitektur yang Dibangun

```
[ Internet / User ]
        │
        │  HTTP/HTTPS Request
        ▼
┌───────────────────────────────┐
│      Apache Web Server        │
│                               │
│  ┌─────────────────────────┐  │
│  │      ModSecurity        │  │ ← WAF Engine
│  │   (libapache2-mod-sec2) │  │
│  └────────────┬────────────┘  │
│               │               │
│  ┌────────────▼────────────┐  │
│  │    OWASP CRS Rules      │  │ ← 50.000+ Detection Rules
│  │  (modsecurity-crs)      │  │
│  └─────────────────────────┘  │
└───────────────────────────────┘
        │
        │  Request aman → diteruskan ke aplikasi
        │  Request berbahaya → 403 Forbidden
        ▼
[ Web Application ]
```

---

## 📦 Komponen yang Diinstall

| Komponen | Paket | Fungsi |
|----------|-------|--------|
| **ModSecurity** | `libapache2-mod-security2` | WAF engine yang terintegrasi dengan Apache |
| **OWASP CRS** | `modsecurity-crs` | Koleksi rules deteksi serangan (SQLi, XSS, RCE, dll) |

---

## ⚙️ Langkah-Langkah Instalasi & Konfigurasi

### Langkah 1 — Update Package List

```bash
sudo apt update
```

> 💡 Memperbarui daftar paket yang tersedia di repository Ubuntu — memastikan kita menginstall versi terbaru dari setiap paket.

---

### Langkah 2 — Install ModSecurity

```bash
sudo apt install libapache2-mod-security2 -y
```

> 💡 Menginstall modul ModSecurity yang terintegrasi langsung dengan Apache. Flag `-y` menjawab "yes" otomatis tanpa konfirmasi manual.

---

### Langkah 3 — Aktifkan Modul ModSecurity di Apache

```bash
sudo a2enmod security2
```

> 💡 `a2enmod` adalah perintah khusus Apache di Ubuntu untuk mengaktifkan modul. Tanpa langkah ini, ModSecurity sudah terinstall tapi **belum berjalan**.

---

### Langkah 4 — Restart Apache

```bash
sudo systemctl restart apache2
```

> 💡 Merestart Apache agar modul yang baru diaktifkan diterapkan.

---

### Langkah 5 — Salin File Konfigurasi Default

ModSecurity menyediakan file konfigurasi contoh yang tidak boleh langsung diedit. Salin menjadi file aktif:

```bash
sudo cp /etc/modsecurity/modsecurity.conf-recommended /etc/modsecurity/modsecurity.conf
```

> 💡 **Kenapa disalin, bukan diedit langsung?** Ini adalah best practice agar file original tetap tersimpan sebagai referensi dan memudahkan rollback jika terjadi masalah.

---

### Langkah 6 — Aktifkan Mode Blocking

Buka file konfigurasi:

```bash
sudo nano /etc/modsecurity/modsecurity.conf
```

Cari baris berikut dan ubah nilainya:

```diff
- SecRuleEngine DetectionOnly
+ SecRuleEngine On
```

**Penjelasan mode `SecRuleEngine`:**

| Nilai | Mode | Perilaku |
|-------|------|----------|
| `DetectionOnly` | Pasif | Hanya mencatat (log) — tidak memblokir request apapun |
| `On` | Aktif | Memblokir request berbahaya — mode produksi yang sesungguhnya |
| `Off` | Nonaktif | ModSecurity dimatikan sepenuhnya |

> ⚠️ **Best Practice:** Gunakan `DetectionOnly` terlebih dahulu selama 1–2 minggu, pelajari log, lakukan tuning rules, baru switch ke `On`.

Simpan file:

```
Ctrl + O   → Simpan
Enter      → Konfirmasi
Ctrl + X   → Keluar
```

---

### Langkah 7 — Install OWASP Core Rule Set (CRS)

```bash
sudo apt install modsecurity-crs -y
```

> 💡 **CRS (Core Rule Set)** adalah koleksi rules dari OWASP yang berisi ribuan aturan deteksi serangan. Tanpa CRS, ModSecurity aktif tapi tidak tahu pola serangan apa yang harus diblokir — seperti satpam tanpa daftar orang yang dilarang masuk.

Verifikasi instalasi CRS:

```bash
ls /usr/share/modsecurity-crs/
```

**Output yang diharapkan:**

```
crs-setup.conf.example   rules/   util/   owasp-crs.load
```

| Direktori/File | Keterangan |
|----------------|------------|
| `rules/` | Seluruh file rules deteksi serangan |
| `util/` | Tools utilitas untuk manajemen CRS |
| `owasp-crs.load` | File loader yang mengaktifkan semua rules |
| `crs-setup.conf.example` | Template konfigurasi CRS |

---

## ✅ Verifikasi & Testing

### Cek Syntax Konfigurasi Apache

Selalu validasi konfigurasi sebelum restart, terutama di server produksi:

```bash
sudo apache2ctl configtest
```

**Output yang diharapkan:**

```
Syntax OK
```

> ⚠️ Jika ada error, perbaiki terlebih dahulu sebelum melanjutkan restart.

---

### Restart Apache — Terapkan Semua Perubahan

```bash
sudo systemctl restart apache2
```

---

### Cek ModSecurity Aktif di Apache

```bash
sudo apachectl -M | grep security
```

**Output yang diharapkan:**

```
security2_module (shared)
```

> ✅ Jika baris ini muncul, ModSecurity berjalan dengan benar.

---

### Monitor Log Apache Secara Real-time

```bash
sudo tail -f /var/log/apache2/error.log
```

Setelah restart, akan muncul konfirmasi bahwa ModSecurity berhasil dikonfigurasi beserta versinya:

```
[notice] ModSecurity for Apache/2.9.x (http://www.modsecurity.org/) configured.
[notice] ModSecurity: APR compiled version="..."; loaded version="..."
```

---

### Test WAF dengan Simulasi Serangan XSS

Kirim request yang mengandung pola XSS ke server:

```bash
curl -I "https://domainkamu.com/?q=<script>alert(1)</script>"
```

**Output yang diharapkan jika WAF aktif:**

```
HTTP/2 403
```

> ✅ **HTTP 403 Forbidden** adalah konfirmasi bahwa WAF berhasil mendeteksi dan memblokir serangan XSS.

---

### Pantau Log Audit WAF Secara Real-time

```bash
sudo tail -f /var/log/apache2/modsec_audit.log
```

Log audit mencatat detail setiap request mencurigakan:

```
--a1b2c3d4-A--
[14/Jun/2026:10:23:45 +0700] ...
--a1b2c3d4-B--
GET /?q=<script>alert(1)</script> HTTP/2
Host: domainkamu.com

--a1b2c3d4-F--
HTTP/2 403

--a1b2c3d4-H--
Message: Warning. Pattern match "..." at ARGS:q.
[file "/usr/share/modsecurity-crs/rules/REQUEST-941-APPLICATION-ATTACK-XSS.conf"]
[id "941100"] [rev ""] [msg "XSS Attack Detected via libinjection"]
[severity "CRITICAL"]
```

**Field penting di log audit:**

| Field | Keterangan |
|-------|------------|
| `GET /?q=...` | Request yang mencurigakan |
| `HTTP/2 403` | Respons yang diberikan WAF |
| `Pattern match` | Rule yang triggered |
| `[file "..."]` | File CRS yang mendeteksi serangan |
| `[id "941100"]` | ID rule yang triggered |
| `[severity "CRITICAL"]` | Tingkat keparahan |

---

## 📋 Lokasi File Penting

| File / Direktori | Keterangan |
|------------------|------------|
| `/etc/modsecurity/modsecurity.conf` | Konfigurasi utama ModSecurity |
| `/usr/share/modsecurity-crs/rules/` | Semua file rules OWASP CRS |
| `/var/log/apache2/error.log` | Log error Apache + konfirmasi ModSecurity aktif |
| `/var/log/apache2/modsec_audit.log` | Log audit detail setiap request mencurigakan |

---

## 🛠️ Troubleshooting

| Masalah | Penyebab | Solusi |
|---------|----------|--------|
| `security2_module` tidak muncul | Modul belum diaktifkan | Jalankan `sudo a2enmod security2` |
| `Syntax error` saat configtest | Error di file konfigurasi | Baca pesan error, perbaiki baris yang bermasalah |
| WAF tidak memblokir XSS | `SecRuleEngine` masih `DetectionOnly` | Ubah ke `SecRuleEngine On` |
| CRS rules tidak aktif | Paket belum terinstall | Jalankan `sudo apt install modsecurity-crs -y` |
| Apache gagal restart | Konfigurasi error | Jalankan `apache2ctl configtest` untuk diagnosa |

---

## 📌 Kesimpulan

Setelah mengikuti lab ini, kamu telah berhasil:

- ✅ Menginstall ModSecurity sebagai WAF engine di Apache
- ✅ Mengkonfigurasi `SecRuleEngine On` untuk mode blocking aktif
- ✅ Menginstall OWASP CRS sebagai database rules deteksi serangan
- ✅ Memverifikasi ModSecurity aktif dan berjalan
- ✅ Menguji WAF dengan simulasi serangan XSS
- ✅ Memantau log audit untuk investigasi request mencurigakan

---

## 📚 Referensi

- [ModSecurity Official Documentation](https://www.modsecurity.org/)
- [OWASP Core Rule Set (CRS)](https://coreruleset.org/)
- [OWASP ModSecurity Core Rule Set GitHub](https://github.com/coreruleset/coreruleset)
- [Apache mod_security2 Documentation](https://httpd.apache.org/docs/current/mod/mod_security2.html)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---

*📺 Ikuti tutorialnya di [YouTube](https://youtu.be/PAtmTpXpv-E?si=htXzLzbegiFELrni) | ⭐ Star repo ini jika membantu!*
