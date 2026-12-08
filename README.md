# TERAS — Tertib Registrasi Administrasi Surat

> *"Administrasi Tertib, Pelayanan Terpercaya."*

![Status](https://img.shields.io/badge/Status-Aktif%20Produksi-0D9488?style=flat-square)
![Platform](https://img.shields.io/badge/Hosting-GitHub%20Pages-0F2942?style=flat-square)
![Backend](https://img.shields.io/badge/Backend-Google%20Apps%20Script-1E3A5F?style=flat-square)
![Instansi](https://img.shields.io/badge/Instansi-UPTD%20Puskesmas%20Tersono-2563EB?style=flat-square)

Repositori ini berfungsi sebagai **antarmuka gerbang publik (*full-screen web wrapper*)** berbasis **GitHub Pages** untuk aplikasi **TERAS (Tertib Registrasi Administrasi Surat)** milik **UPTD Puskesmas Tersono, Dinas Kesehatan Kabupaten Batang**.

---

## 🎯 Fungsi Repositori

1. **Tautan Akses Ringkas & Profesional:** Menyediakan alamat domain yang bersih dan mudah diingat bagi petugas loket maupun masyarakat dibandingkan URL mentah Google Apps Script.
2. **Penerusan Parameter Verifikasi QR Code:** Meneruskan parameter kueri URL secara otomatis (seperti `?page=verify&id=TOKEN`) ke layanan backend sehingga pemindaian QR Code pada surat fisik langsung membuka halaman validasi keaslian surat.
3. **Tampilan Layar Penuh (*Responsive Viewport*):** Membungkus aplikasi web dalam *viewport* layar penuh tanpa *scrollbar* ganda di perangkat desktop maupun seluler.

---

## ⚙️ Arsitektur & Alur Kerja

```text
[ Pengguna / Pemindai QR ]
          │
          ▼
[ GitHub Pages (index.html) ]  ──► Meneruskan query parameter (?page=verify&id=...)
          │
          ▼
[ Google Apps Script Web App ] ──► Validasi Sesi, RBAC, Penomoran Otomatis & Verifikasi
          │
          ▼
[ Google Spreadsheet Database ] ──► Pencatatan Register Bulanan & Immutable Audit Log
```

---

## ✨ Fitur Utama Sistem TERAS

* **Penomoran Surat Otomatis Lintas Kategori:** Menghasilkan format nomor baku `KODE/NNN/BULAN_ROMAWI/TAHUN` (contoh: `SKS/001/XII/2026`) secara atomik dengan penguncian transaksi (*concurrency lock*) agar bebas nomor ganda.
* **Verifikasi Keaslian Surat via QR Code:** Memungkinkan instansi penerima atau masyarakat memeriksa keabsahan nomor surat secara *real-time* dengan prinsip minimisasi data (penyamaran identitas pemohon).
* **Statistik Agregat Publik:** Menampilkan grafik dan ringkasan jumlah penerbitan surat keluar tanpa mengekspos informasi medis maupun data pribadi pasien.
* **Portal Petugas & Administrator:** Dilengkapi pembagian hak akses berbasis peran (*Role-Based Access Control*), mode tampilan terang/gelap (*Light/Dark Mode*), rekap laporan harian/bulanan/tahunan, serta pencatatan riwayat aktivitas (*Audit Log*).

---

## 📁 Struktur Repositori

```text
.
├── index.html      # Halaman wrapper layar penuh & penerus parameter URL ke Apps Script
└── README.md       # Dokumentasi repositori portal TERAS
```

---

## 🔒 Keamanan & Privasi Data

* Repositori ini **tidak menyimpan** kredensial, *Spreadsheet ID*, token sesi, maupun data administrasi pasien.
* Seluruh proses autentikasi, hashing kata sandi, otorisasi peran, dan penyimpanan basis data diproses sepenuhnya di sisi server **Google Apps Script** dengan akses berkas *Spreadsheet* yang dibatasi (*Restricted*).

---

**UPTD Puskesmas Tersono**  
Dinas Kesehatan Kabupaten Batang, Provinsi Jawa Tengah
