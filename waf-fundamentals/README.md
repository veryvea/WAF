# 🛡️ WAF Fundamentals — Dasar-Dasar Web Application Firewall

> **Seri Lab:** Blue Team SOC Lab  
> **YouTube:** [▶️ Tonton Tutorial di YouTube](https://youtu.be/CZocmXw0ZLM?si=ydPqDF9UoRCTKnAE)  
> **Kategori:** `Web Security, Application Layer Defense`

---

## 📋 Deskripsi

Materi ini membahas **Web Application Firewall (WAF)** secara menyeluruh — mulai dari pengertian, cara kerja, jenis serangan yang diblokir, mode operasi, hingga perbandingannya dengan firewall konvensional. Pemahaman ini adalah fondasi sebelum mengkonfigurasi WAF di environment produksi.

---

## 🎬 Video Tutorial

[![WAF Fundamentals - Web Application Firewall](https://img.youtube.com/vi/CZocmXw0ZLM/maxresdefault.jpg)](https://youtu.be/CZocmXw0ZLM?si=ydPqDF9UoRCTKnAE)

> 📺 **[Tonton di YouTube → WAF Fundamentals: Dasar-Dasar Web Application Firewall](https://youtu.be/CZocmXw0ZLM?si=ydPqDF9UoRCTKnAE)**

---

## 🔐 Apa itu WAF?

**Web Application Firewall (WAF)** adalah sistem keamanan yang bertugas memfilter, memantau, dan memblokir traffic **HTTP/HTTPS berbahaya** sebelum request tersebut mencapai aplikasi web.

WAF bekerja di **Layer 7 (Application Layer)** pada model OSI — sehingga mampu membaca dan menganalisis **isi dari setiap request** secara mendalam, bukan sekadar memeriksa IP dan port seperti firewall konvensional.

### Posisi WAF dalam Arsitektur

```
[ Internet / User ]
        │
        │  HTTP/HTTPS Request
        ▼
┌───────────────────┐
│        WAF        │  ← "Penjaga pintu" — setiap request
│  (Layer 7 Check)  │    harus melewati sini dulu
└────────┬──────────┘
         │
         │  Request aman → diteruskan
         │  Request berbahaya → diblokir (403)
         ▼
┌───────────────────┐
│    Web Server     │
│   / Aplikasi Web  │
└───────────────────┘
```

---

## ⚙️ Cara Kerja WAF

### Alur Kerja

```
[1] User/internet mengirim HTTP request ke server
                │
                ▼
[2] Request masuk ke WAF terlebih dahulu
                │
                ▼
[3] WAF mencocokkan request dengan ruleset
    (kumpulan aturan deteksi serangan)
                │
        ┌───────┴───────┐
        ▼               ▼
   Request AMAN    Request BERBAHAYA
        │               │
        ▼               ▼
  Diteruskan ke    DIBLOKIR →
   Web Server      403 Forbidden
```

---

### Tiga Pendekatan Deteksi WAF

| Pendekatan | Cara Kerja | Contoh |
|------------|------------|--------|
| **Signature-based** | Mencocokkan pola serangan yang sudah dikenal | OWASP Core Rule Set (CRS) |
| **Anomaly-based** | Mendeteksi perilaku request yang menyimpang dari baseline normal | Request dengan payload yang tidak wajar |
| **Positive Security Model** | Hanya mengizinkan request yang sesuai whitelist — menolak semua yang lain | Hanya method GET/POST yang diizinkan |

---

## 🚨 Jenis Serangan yang Diblokir WAF

| Serangan | Penjelasan |
|----------|------------|
| **SQL Injection (SQLi)** | Manipulasi query database melalui input form |
| **Cross-Site Scripting (XSS)** | Inject script berbahaya ke halaman web |
| **Remote File Inclusion (RFI)** | Menyisipkan file eksternal untuk eksekusi kode |
| **Local File Inclusion (LFI)** | Mengakses file sistem server yang tidak seharusnya |
| **Remote Code Execution (RCE)** | Menjalankan perintah sistem dari jarak jauh |
| **CSRF** | Memaksa user melakukan aksi tanpa sepengetahuannya |
| **HTTP Flood (Layer 7 DDoS)** | Membanjiri endpoint tertentu dengan request masif |
| **Path Traversal** | Mengakses direktori di luar root aplikasi |

---

## 🔄 Mode Operasi WAF

### Mode 1 — Detection Only (Pasif)

```
Request masuk
      │
      ▼
WAF mendeteksi potensi serangan
      │
      ▼
   LOG saja ← traffic tetap diteruskan ke server
   (tidak diblokir)
```

**Kapan digunakan:**
- Saat pertama kali deploy WAF di environment baru
- Untuk menganalisis traffic dan mengidentifikasi false positive
- Sebelum mengaktifkan mode blocking penuh

---

### Mode 2 — Prevention / Blocking (Aktif)

```
Request masuk
      │
      ▼
WAF mendeteksi potensi serangan
      │
      ▼
   BLOKIR → Return HTTP 403 Forbidden
   (request tidak pernah sampai ke server)
```

**Kapan digunakan:**
- Mode produksi yang sebenarnya melindungi aplikasi
- Setelah tuning dan false positive sudah diminimalkan

---

### Best Practice Deployment WAF

```
Week 1-2      →  Detection Only
                 (pelajari traffic, identifikasi false positive)
                        │
                        ▼
Week 2-3      →  Tuning Rules
                 (sesuaikan rules berdasarkan hasil log)
                        │
                        ▼
Week 3+       →  Switch ke Prevention Mode
                 (WAF aktif memblokir serangan)
```

> ⚠️ **Jangan langsung aktifkan Prevention Mode** tanpa periode observasi. False positive yang tidak ditangani bisa memblokir traffic legitimate dan mengganggu operasional.

---

## ⚖️ WAF vs Firewall Konvensional

| Aspek | WAF | Firewall Biasa |
|-------|-----|----------------|
| **Layer OSI** | Layer 7 (Application) | Layer 3–4 (Network/Transport) |
| **Yang Diperiksa** | Isi konten HTTP (header, body, cookie, parameter) | IP address, port, protokol |
| **Ancaman yang Ditangani** | SQLi, XSS, RCE, CSRF, LFI, RFI, dll | Port scanning, koneksi tidak sah |
| **Kecerdasan Inspeksi** | Tinggi — decode & parse setiap request | Rendah — packet filtering sederhana |
| **Kecepatan Proses** | Lebih lambat (analisis mendalam) | Lebih cepat |

### Arsitektur Ideal — WAF + Firewall Bersama

```
[ Internet ]
      │
      ▼
┌─────────────────┐
│    Firewall     │ ← Layer 3-4: blokir port scan,
│  (Network Layer)│   koneksi tidak sah, IP blacklist
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│      WAF        │ ← Layer 7: blokir SQLi, XSS,
│ (App Layer)     │   RCE, CSRF, LFI, HTTP Flood
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Web Server    │
│  / Aplikasi     │
└─────────────────┘
```

> 💡 **Kesimpulan:** Firewall dan WAF saling melengkapi — bukan salah satu atau yang lain. Firewall melindungi di level jaringan, WAF melindungi di level aplikasi. Untuk keamanan yang solid, **keduanya harus digunakan bersamaan**.

---

## 📌 Ringkasan

| Konsep | Poin Penting |
|--------|-------------|
| **WAF** | Bekerja di Layer 7 — membaca dan menganalisis isi HTTP request |
| **Signature-based** | Akurat untuk serangan yang sudah dikenal, perlu update rutin |
| **Anomaly-based** | Bisa deteksi serangan baru, lebih banyak false positive |
| **Detection Only** | Mode aman untuk deployment awal — observasi dulu sebelum blocking |
| **Prevention Mode** | Mode produksi — aktif memblokir serangan secara real-time |
| **WAF + Firewall** | Kombinasi terbaik — proteksi berlapis di level network dan aplikasi |

---

## 📚 Referensi

- [OWASP Web Application Firewall](https://owasp.org/www-community/controls/Web_Application_Firewall)
- [OWASP Core Rule Set (CRS)](https://coreruleset.org/)
- [OWASP Top 10 Web Vulnerabilities](https://owasp.org/www-project-top-ten/)
- [MITRE ATT&CK — Web Application Exploitation (T1190)](https://attack.mitre.org/techniques/T1190/)

---

*📺 Ikuti tutorialnya di [YouTube](https://youtu.be/CZocmXw0ZLM?si=ydPqDF9UoRCTKnAE) | ⭐ Star repo ini jika membantu!*
