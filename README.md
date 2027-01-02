# FitPDF

**Foto jadi PDF, pas di bawah batas.**

FitPDF adalah alat konversi JPG/PNG ke PDF yang berjalan **100% di browser**. Tidak ada server, tidak ada unggahan, dan tidak ada dependensi eksternal — cukup satu berkas `index.html` yang bisa dibuka secara offline.

[![Lisensi](https://img.shields.io/badge/100%25-offline-2a49f1?style=flat-square)](#privasi)
[![Berkas](https://img.shields.io/badge/satu-berkas%20HTML-181711?style=flat-square)](#cara-pakai)
[![Lebar minimum](https://img.shields.io/badge/lebar%20minimum-1.200%20px-d8f25a?style=flat-square)](#aturan-kompresi)

## Tangkapan layar

### Desktop — PDF siap diunduh

Tiga scan dokumen (2,38 MB) berhasil dimampatkan menjadi PDF 494 KB, lengkap dengan pratinjau halaman pertama dan rincian kualitas.

![Tampilan desktop FitPDF setelah PDF selesai dibuat](docs/screenshots/desktop-siap.png)

### Saat target tidak tercapai

Jika batas terlalu kecil, FitPDF tidak memaksa di bawah lebar minimum. Aplikasi menampilkan status **Belum muat**, ukuran terkecil yang bisa dicapai, PDF terbaik yang tetap bisa diunduh, dan tombol untuk menaikkan batas.

| Desktop | Mobile |
| --- | --- |
| <img src="docs/screenshots/desktop-belum-muat.png" alt="Status Belum muat di desktop dengan peringatan dan tombol naikkan batas" width="540"> | <img src="docs/screenshots/mobile-hasil.png" alt="Kartu hasil FitPDF di layar ponsel" width="250"> |

## Fitur

- **Banyak halaman sekaligus** — tambahkan beberapa foto atau scan JPG/PNG dalam satu batch.
- **Target ukuran bebas** — default 500 KB, bisa diubah atau dipilih dari preset 250 KB, 500 KB, 1 MB, dan 2 MB.
- **Kompresi bertahap** — kualitas JPEG dan resolusi diturunkan perlahan sampai PDF muat, dengan lebar gambar tidak pernah turun di bawah **1.200 px**.
- **Angka sebelum → sesudah** — perbandingan ukuran ditampilkan besar dan jelas, beserta persentase penghematan.
- **Pratinjau halaman pertama** — lihat hasil sebelum mengunduh.
- **Atur halaman** — urutkan A–Z, geser halaman, hapus satu halaman, atau hapus semua.
- **Format halaman** — A4 otomatis, Letter otomatis, atau mengikuti rasio gambar.
- **Tempel & tarik-lepas** — tempel gambar dari papan klip atau tarik berkas ke area unggah.
- **Menghormati EXIF** — orientasi foto dari kamera/ponsel diterapkan dengan benar; latar transparan PNG diubah menjadi putih.
- **Privasi penuh** — seluruh proses dekode, kompresi, dan pembuatan PDF terjadi di perangkat Anda.

## Cara pakai

1. Unduh atau clone repositori ini.
2. Buka `index.html` di browser modern (Chrome, Edge, Firefox, atau Safari). Tidak perlu koneksi internet.
3. Tarik foto/scan JPG atau PNG ke area unggah, atau klik **Pilih gambar**.
4. Atur batas ukuran PDF dan format halaman bila perlu.
5. Setelah status **Sesuai target**, klik **Unduh PDF**.

```bash
git clone https://github.com/sanryuu03/fitpdf.git
cd fitpdf
open index.html   # macOS
```

## Aturan kompresi

- **1 KB = 1.000 byte.** Target 500 KB berarti PDF maksimal 500.000 byte.
- Pencarian dimulai dari kualitas JPEG 92%. Jika belum muat, aplikasi mencoba kualitas 55%, lalu mencari titik tengah di antara keduanya.
- Jika kualitas 55% masih belum muat, resolusi diturunkan bertahap (sekitar 85% per langkah) hingga tepat **1.200 px**.
- Pada lebar 1.200 px, kualitas JPEG boleh turun hingga **20%**.
- Gambar yang lebih sempit dari 1.200 px akan diperbesar agar memenuhi batas lebar minimum.
- Jika PDF terkecil masih melebihi target, status berubah menjadi **Belum muat**. PDF tetap dapat diunduh, dan FitPDF menyarankan batas ukuran baru yang realistis.

## Teknis

- Satu berkas `index.html` berisi HTML, CSS, dan JavaScript tanpa library eksternal, CDN, atau permintaan jaringan.
- PDF dibuat langsung di browser dengan penulis PDF 1.4 minimal; gambar disematkan sebagai JPEG (`/DCTDecode`) di dalam XObject.
- Pratinjau halaman, thumbnail, dan objek URL dibersihkan otomatis saat halaman dihapus atau proses dibatalkan.
- Antarmuka berbahasa Indonesia, responsif dari lebar 320 px hingga desktop, serta mendukung `prefers-reduced-motion` dan navigasi papan ketik.

## Referensi desain

Palet warna, tipografi, komponen, dan aturan gaya FitPDF didokumentasikan di [docs/design-system.md](docs/design-system.md).

## Deploy

Situs ini dapat dipublikasikan sebagai aset statis Cloudflare Workers tanpa build step. Penjelasan lengkap kenapa deploy `npx wrangler deploy` berhasil ada di [docs/deploy-cloudflare.md](docs/deploy-cloudflare.md).

## Pengujian

Skenario yang sudah diverifikasi secara otomatis di Chrome:

- Tiga scan 300 dpi @ 500 KB → PDF 494 KB, 3 halaman A4, lebar gambar 1.295 px.
- Foto berwarna 4000×3000, PNG transparan 800×1050, foto berorientasi EXIF, dan panorama 5000×1000.
- Format A4, Letter, dan rasio gambar; batas 250 KB, 500 KB, 1 MB, 2 MB, hingga 50 MB.
- Target mustahil (3 halaman @ 60 KB dan 12 halaman @ 500 KB) menampilkan status **Belum muat** beserta saran batas baru.
- Urutan halaman, hapus halaman, hapus semua, tempel dari papan klip, berkas rusak/tidak didukung, dan pembatalan saat proses berjalan.
- Validasi PDF dengan `pypdf` dan PyMuPDF: jumlah halaman, geometri, JPEG tertanam, dan lebar gambar selalu ≥ 1.200 px.
- Audit aksesibilitas axe: 0 pelanggaran; tidak ada overflow horizontal pada lebar 320–1440 px.
