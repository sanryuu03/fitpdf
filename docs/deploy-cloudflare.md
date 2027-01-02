# Kenapa Deploy FitPDF ke Cloudflare Berhasil

Dokumen ini menjelaskan alasan teknis deployment FitPDF ke Cloudflare (Workers Static Assets) pada 2 Januari 2027 berhasil, meskipun repositori tidak memiliki konfigurasi Cloudflare apa pun.

## Ringkasan

Deploy berhasil karena **Wrangler berjalan dalam mode non-interaktif dan mengisi semua pertanyaan setup dengan nilai fallback otomatis**. Wrangler mendeteksi proyek sebagai situs statis, membuat `wrangler.jsonc` sendiri di direktori build, lalu mengunggah seluruh isi repositori sebagai aset statis.

Tidak ada build step, tidak ada dependensi, dan tidak ada framework yang perlu dikonfigurasi. FitPDF hanya butuh `index.html` yang disajikan apa adanya.

## Urutan Kejadian

1. **Clone repositori**
   Build environment melakukan clone repositori ke `/opt/buildhome/repo`.
   Tidak ada output build atau dependensi yang terdeteksi, jadi langkah cache dilewati.

2. **Menjalankan perintah deploy**
   Perintah dari dashboard Cloudflare dijalankan:
   ```bash
   npx wrangler deploy
   ```
   Karena `wrangler` tidak ada di repositori, `npx` mengunduh `wrangler@4.177.0` saat itu juga. Ini berhasil karena build environment punya akses internet dan Node.js.

3. **Deteksi pengaturan proyek**
   Wrangler mendeteksi:
   - Worker Name: `fitpdf`
   - Framework: `Static`
   - Output Directory: `.`

   Karena tidak ada `wrangler.jsonc` di repositori dan konteksnya non-interaktif, Wrangler memakai fallback:
   - "Do you want to modify these settings?" → `no`
   - "Proceed with setup?" → `yes`

4. **Pembuatan `wrangler.jsonc` otomatis**
   Wrangler membuat konfigurasi berikut di dalam build environment (bukan di repo lokal):
   ```jsonc
   {
     "$schema": "node_modules/wrangler/config-schema.json",
     "name": "fitpdf",
     "compatibility_date": "2026-12-17",
     "observability": { "enabled": true },
     "assets": { "directory": "." }
   }
   ```
   Kunci utamanya adalah `assets.directory: "."`. Artinya seluruh direktori root repositori dianggap sebagai aset statis, dan `index.html` otomatis menjadi halaman utama.

5. **Membuat `.gitignore` dan `.assetsignore`**
   Wrangler menambahkan berkas-berkas internalnya ke `.gitignore`, serta membuat `.assetsignore` supaya berkas yang tidak perlu (misalnya `node_modules`, `.git`) tidak ikut terunggah. Keduanya dibuat di build environment.

6. **Membangun daftar aset**
   Wrangler membaca 78 berkas dari direktori aset. Hanya **7 berkas baru/berubah** yang perlu diunggah:
   - `/index.html`
   - `/README.md`
   - `/wrangler.jsonc`
   - `/.gitignore`
   - `/docs/screenshots/desktop-belum-muat.png`
   - `/docs/screenshots/desktop-siap.png`
   - `/docs/screenshots/mobile-hasil.png`

   Total unggahan hanya 0,33 KiB (terkompresi 0,24 KiB), karena sebagian besar isi `index.html` sangat efisien dan gambar sudah ada di cache aset sebelumnya.

7. **Publikasi**
   Worker `fitpdf` diunggah dan trigger-nya diterbitkan di:
   ```
   https://fitpdf.apasajah3h3h3.workers.dev
   ```
   Karena `workers_dev` dan `preview_urls` tidak diset, Cloudflare mengaktifkan keduanya secara default (muncul sebagai peringatan, bukan error).

8. **Selesai**
   `Success: Deploy command completed` dan `Success! Build completed.`

## Alasan Inti Keberhasilan

| Faktor | Pengaruh |
| --- | --- |
| Aplikasi berupa satu berkas `index.html` statis | Tidak perlu build step, bundler, atau framework adapter |
| `npx wrangler deploy` tersedia di build environment | Wrangler bisa diunduh otomatis lewat npm |
| Mode non-interaktif memakai fallback `yes` | Setup berjalan tanpa perlu input manual |
| Deteksi framework `Static` dengan output `.` | `index.html` di root langsung tersaji sebagai situs |
| `assets.directory: "."` | Seluruh berkas di root ikut terunggah dan bisa diakses |
| Tidak ada `_redirects`/SPA routing yang rumit | Aplikasi satu halaman tanpa rute khusus |
| `workers_dev` aktif secara default | Situs langsung mendapat URL publik tanpa domain kustom |

## Catatan dan Saran

- **Konfigurasi tidak tersimpan di repo.** `wrangler.jsonc` yang dipakai dibuat di build environment, jadi setiap deploy mengandalkan deteksi otomatis. Untuk hasil yang deterministik, disarankan menambahkan `wrangler.jsonc` ke repositori:
  ```jsonc
  {
    "$schema": "node_modules/wrangler/config-schema.json",
    "name": "fitpdf",
    "compatibility_date": "2026-12-17",
    "observability": { "enabled": true },
    "assets": { "directory": "." }
  }
  ```
- **Berkas non-aplikasi ikut terunggah.** `README.md`, `.gitignore`, dan `docs/screenshots/*` ikut menjadi aset publik. Jika tidak diinginkan, tambahkan pola ke `.assetsignore` atau pindahkan konfigurasi aset ke folder khusus.
- **Peringatan `workers_dev` dan `preview_urls` bukan error.** Keduanya hanya memberi tahu bahwa fitur tersebut aktif secara default. Bisa dimatikan eksplisit di `wrangler.jsonc` jika perlu.
- **Tidak ada build.** Karena itu tidak ada cache build/dependensi; deployment berikutnya tetap cepat selama hanya aset yang berubah yang diunggah.
