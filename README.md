# TERAS — Tertib Registrasi Administrasi Surat

> *"Administrasi Tertib, Pelayanan Terpercaya."*

![Status](https://img.shields.io/badge/Status-Aktif%20Produksi-0D9488?style=flat-square)
![Platform](https://img.shields.io/badge/Hosting-Cloudflare%20Pages-F38020?style=flat-square)
![Backend](https://img.shields.io/badge/Backend-Google%20Apps%20Script-1E3A5F?style=flat-square)
![Instansi](https://img.shields.io/badge/Instansi-UPTD%20Puskesmas%20Tersono-2563EB?style=flat-square)

Repositori ini adalah **antarmuka gerbang publik (*full-screen web wrapper*)** berbasis **Cloudflare Pages** untuk aplikasi **TERAS (Tertib Registrasi Administrasi Surat)** milik **UPTD Puskesmas Tersono, Dinas Kesehatan Kabupaten Batang**, yang dapat diakses di **[teras.editama.loc.cc](https://teras.editama.loc.cc)**.

---

## 🎯 Fungsi Repositori

1. **Tautan Akses Ringkas & Profesional:** Menyediakan alamat domain yang bersih dan mudah diingat bagi petugas loket maupun masyarakat dibandingkan URL mentah Google Apps Script.
2. **Route Halaman Awal:** Alamat seperti `/input` dan `/monitoring` langsung membuka halaman yang dimaksud (lihat tabel route di bawah), cocok dijadikan *bookmark* petugas.
3. **Penerusan Parameter Verifikasi QR Code:** Meneruskan parameter kueri URL secara otomatis (seperti `?page=verify&id=TOKEN`) ke layanan backend sehingga pemindaian QR Code pada surat fisik langsung membuka halaman validasi keaslian surat.
4. **Tampilan Layar Penuh (*Responsive Viewport*):** Membungkus aplikasi web dalam *viewport* layar penuh tanpa *scrollbar* ganda di perangkat desktop maupun seluler, termasuk izin kamera untuk scan QR dan clipboard untuk tempel token verifikasi.
5. **SEO Dasar:** Meta description, Open Graph, data terstruktur Schema.org, `robots.txt`, dan `sitemap.xml` agar TERAS mudah ditemukan lewat mesin pencari.

---

## 🔗 Route Halaman

| Alamat | Halaman awal |
|---|---|
| `/` atau `/beranda` | Dashboard publik (statistik agregat) |
| `/input` | Input Surat |
| `/monitoring` atau `/surat` | Monitoring / Riwayat Surat |
| `/laporan` | Laporan |
| `/verifikasi` | Verifikasi Nomor Surat |
| `/login` | Halaman login |
| `/dashboard` | Dashboard petugas/admin |
| `/panduan` | Panduan penggunaan |
| `/profil` | Profil & password |

Route menentukan **halaman awal** saat alamat dibuka. Halaman yang membutuhkan login akan diarahkan ke login terlebih dahulu, lalu setelah berhasil masuk pengguna dilanjutkan ke halaman tujuan. Alamat browser ikut berubah saat berpindah menu di dalam aplikasi (mis. klik Input Surat menjadi `/input`, klik Login menjadi `/login`).

---

## ⚙️ Arsitektur & Alur Kerja

```text
[ Pengguna / Pemindai QR ]
          │
          ▼
[ Cloudflare Pages (index.html) ] ──► Menerjemahkan route (/input, /monitoring, ...)
          │                            menjadi parameter ?page=... dan meneruskan
          │                            parameter lain (?page=verify&id=...)
          ▼
[ Google Apps Script Web App ] ──► Validasi Sesi, RBAC, Penomoran Otomatis & Verifikasi
          │
          ▼
[ Google Spreadsheet Database ] ──► Pencatatan Register Bulanan & Immutable Audit Log
```

Alamat `teras-tersono.pages.dev` dan domain apex `editama.loc.cc` diarahkan (redirect 301) ke alamat resmi `teras.editama.loc.cc`.

---

## ✨ Fitur Utama Sistem TERAS

* **Penomoran Surat Otomatis Lintas Kategori:** Menghasilkan format nomor baku `KODE/NNN/BULAN_ROMAWI/TAHUN` (contoh: `SKS/001/XII/2026`) secara atomik dengan penguncian transaksi (*concurrency lock*) agar bebas nomor ganda.
* **Verifikasi Keaslian Surat via QR Code:** Memungkinkan instansi penerima atau masyarakat memeriksa keabsahan nomor surat secara *real-time* dengan prinsip minimisasi data (penyamaran identitas pemohon), lewat tempel token maupun scan QR kamera.
* **Statistik Agregat Publik:** Menampilkan grafik dan ringkasan jumlah penerbitan surat keluar tanpa mengekspos informasi medis maupun data pribadi pasien.
* **Portal Petugas & Administrator:** Dilengkapi pembagian hak akses berbasis peran (*Role-Based Access Control*), mode tampilan terang/gelap (*Light/Dark Mode*), huruf besar, pencarian & filter monitoring instan, autocomplete nama penerima, peringatan surat dobel, rekap laporan harian/bulanan/tahunan (CSV dan cetak/PDF), serta pencatatan riwayat aktivitas (*Audit Log*).
* **Ramah Seluler:** Navigasi bawah dan tombol terbit tetap (*sticky*) di layar HP.

---

## 📁 Struktur Repositori

```text
.
├── index.html      # Halaman wrapper layar penuh, penerjemah route & penerus parameter URL
├── _redirects      # Aturan Cloudflare Pages: route halaman menyajikan index.html
├── robots.txt      # Arahan crawler mesin pencari
├── sitemap.xml     # Peta situs untuk mesin pencari
└── README.md       # Dokumentasi repositori portal TERAS
```

---

## 🔒 Keamanan & Privasi Data

* Repositori ini **tidak menyimpan** kredensial, *Spreadsheet ID*, token sesi, maupun data administrasi pasien.
* Seluruh proses autentikasi, hashing kata sandi, otorisasi peran, dan penyimpanan basis data diproses sepenuhnya di sisi server **Google Apps Script** dengan akses berkas *Spreadsheet* yang dibatasi (*Restricted*).

---

**UPTD Puskesmas Tersono**  
Dinas Kesehatan Kabupaten Batang, Provinsi Jawa Tengah
