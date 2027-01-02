# FitPDF — Referensi Desain

Dokumen referensi untuk **gaya visual, palet warna, tipografi, dan komponen** FitPDF. Seluruh nilai diambil langsung dari `index.html` (satu berkas, tanpa dependensi, tanpa font eksternal).

## 1. Arah Gaya (Style)

**Editorial print / neo-brutalism ringan.** Kesan utama yang ingin dibangun:

- **Kertas fisik**: latar krem hangat (`--paper`) dengan pola titik halus, garis atas tebal berwarna tinta.
- **Tinta & garis tegas**: hampir semua komponen memakai border tinta (`#181711`) 1,2–1,6 px, bukan bayangan lembut.
- **Hard shadow**: bayangan offset solid tanpa blur (`5px 5px 0 var(--ink)`) sebagai ciri utama, terutama pada kartu hasil dan tombol utama.
- **Aksen energik secukupnya**: biru elektrik (`--blue`) sebagai warna aksi/fokus, oranye (`--orange`) dan lime (`--lime`) sebagai penanda status/highlight.
- **Detail analog**: rotasi kecil (–3°, –2°), sudut membulat 10–20 px, chip/pill, badge mono kecil, dan garis putus-putus sebagai pemisah.
- **Satu bahasa visual**: tidak ada gradient dekoratif berat selain pola titik/grid dan highlight stabilo pada judul.

Kata kunci untuk dipakai ulang: *warm paper, ink outline, hard offset shadow, electric blue accent, lime success, orange warning, mono microcopy*.

## 2. Palet Warna

### Token inti (`:root`)

| Token | Hex | Peran |
| --- | --- | --- |
| `--paper` | `#F3EFE4` | Latar halaman krem |
| `--paper-deep` | `#E8E2D3` | Latar progres, tombol disabled |
| `--surface` | `#FFFDF8` | Permukaan kartu, chip, kertas |
| `--ink` | `#181711` | Teks utama, border, latar gelap |
| `--ink-soft` | `#2E2C24` | Teks sekunder |
| `--muted` | `#655F54` | Teks bantuan/keterangan |
| `--line` | `#D6CFC0` | Garis pemisah halus |
| `--blue` | `#2A49F1` | Aksi utama, fokus, tautan, aksen |
| `--blue-dark` | `#1E3AD8` | Hover tombol biru |
| `--blue-soft` | `#E8ECFF` | Latar info/status proses |
| `--orange` | `#FF6B3A` | Highlight judul, peringatan, status di atas batas |
| `--lime` | `#D9F36B` | Sukses/target tercapai, seleksi teks |
| `--green` | `#0B7650` | Teks/ikon sukses |
| `--danger` | `#B6371B` | Error dan aksi hapus |
| `--danger-soft` | `#FCE9E2` | Latar error |

### Warna turunan / literal yang dipakai di komponen

| Hex | Pemakaian |
| --- | --- |
| `#FFFFFF` | Latar input, kertas preview, teks di atas gelap |
| `#10A063` | Titik status "offline" di header (dengan animasi pulse) |
| `#6B82FF` | Ujung terang gradien progress bar |
| `#FF5823` | Hover tombol oranye saat status di atas batas |
| `#FBF8F1` → `#F5F0E4` | Gradien latar dropzone |
| `#968F80` | Border putus-putus dropzone |
| `#A49D90` | Placeholder input |
| `#FFF3E2` / `#EFC38F` / `#73440D` | Kotak notice (latar / border / teks) |
| `#FFF0E7` / `#F1BD9E` / `#763315` | Alert peringatan |
| `#EDBEB1` / `#752311` | Alert error (border / teks) |
| `#C6D0FF` | Border kotak aturan (biru lembut) |
| `#1C2B72` / `#131F59` | Teks kotak aturan (biasa / tebal) |
| `#E9E4D8` | Latar panggung preview |
| `#EBE6DA` | Latar thumbnail halaman |
| `#D8D1C2`, `#DFD9CC`, `#C7BFAE` | Placeholder skeleton/empty sheet |
| `#B9B1A2` / `#8C8578` | Border & teks tombol disabled |
| `#FF6B3A`, `#D9F36B`, `#2A49F1` | Highlight, badge, dan aksen dekoratif |

### Aturan pemakaian warna

- **Tinta dulu, warna belakangan**: border dan teks utama selalu `--ink`; warna cerah hanya untuk aksen, status, atau satu elemen fokus per area.
- **Biru = aksi/interaktif**, **lime = berhasil**, **oranye = perhatian/batas tercapai**, **merah = kesalahan**.
- Latar kartu selalu `--surface` di atas `--paper`; kartu gelap (`.metrics`) memakai `--ink` dengan teks `#FFFDF8`.
- Kontras teks sekunder minimal memakai `--muted` di atas permukaan terang.

### Highlight & latar dekoratif

- **Latar halaman**: `radial-gradient(rgba(24,23,17,.11) .8px, transparent .9px)` dengan `background-size: 20px 20px`.
- **Highlight judul**: garis stabilo oranye via `linear-gradient(transparent 66%, var(--orange) 66%, var(--orange) 93%, transparent 93%)`.
- **Panggung preview**: grid kotak 16 px dari garis `rgba(24,23,17,.055)` di atas `#E9E4D8`.
- **Thumbnail halaman**: pola titik 12 px di atas `#EBE6DA`.
- **Aksen dekoratif**: lingkaran cincin tipis `rgba(255,255,255,.05)` di sudut kartu metrik gelap.

## 3. Tipografi

Tidak ada font eksternal/CDN. Semua memakai font sistem.

```css
--font-sans: "Avenir Next", "Segoe UI", system-ui, -apple-system, "Helvetica Neue", Arial, sans-serif;
--font-mono: ui-monospace, "SFMono-Regular", "Cascadia Mono", "Roboto Mono", Menlo, Consolas, monospace;
```

- **Sans** untuk judul, isi, label, dan tombol. Bobot 600–800, sering memakai `letter-spacing` negatif agar rapat dan padat.
- **Mono** untuk microcopy teknis: eyebrow, kicker, angka metrik, unit, badge, metadata, kbd, dan nomor langkah. Bobot 500–700, sering `uppercase` dengan `letter-spacing` positif.

### Skala tipe utama

| Elemen | Ukuran | Bobot | Properti khas |
| --- | --- | --- | --- |
| `body` | default 1rem | 400 | `line-height: 1.5` |
| `h1` | `clamp(2.45rem, 5.15vw, 4.8rem)` | 800 | `line-height: .97`, `letter-spacing: -.062em` |
| `h1` mobile (`≤620px`) | `clamp(2.3rem, 10.8vw, 3.6rem)` | 800 | `letter-spacing: -.058em` |
| `.brand` | 1.32rem (1.2rem mobile) | 800 | `letter-spacing: -.045em` |
| `.hero-lede` | 1.02rem (0.94rem mobile) | 400 | `line-height: 1.6`, `max-width: 38ch` |
| `.card-title` | 1.18rem (1.08rem mobile) | 800 | `letter-spacing: -.03em` |
| `.result-head .card-title` | 1.3rem (1.16rem mobile) | 800 | — |
| `.eyebrow` | .71rem (mono, uppercase) | 700 | `letter-spacing: .11em` |
| `.section-kicker` | .67rem (mono, uppercase) | 700 | `letter-spacing: .12em`, warna `--blue` |
| `.mini-note` | .66rem (mono) | 600 | `color: --muted` |
| `.metric-label` | .64rem (mono, uppercase) | 600 | `letter-spacing: .14em` |
| `.metric-value` | `clamp(2.05rem, 3.6vw, 2.95rem)` (mono) | 700 | `letter-spacing: -.075em`, `tabular-nums` |
| `.metric-unit` | .9rem (sans) | 700 | — |
| `.metric-sub` | .71rem | 400 | warna `rgba(255,253,248,.6)` |
| `.pill` | .68rem | 800 | `letter-spacing: .02em` |
| `.saving-chip` | .71rem | 800 | — |
| label field | .73rem | 700 | `color: --muted` |
| input angka | 1.32rem (mono) | 600 | `letter-spacing: -.035em` |
| `.help` / `.preview-meta` / `.result-note` | .73–.75rem | 400 | `color: --muted` |
| `.btn-primary` | .95rem (0.89rem mobile) | 800 | — |
| `.btn-text` | .73rem | 700 | — |
| `.page-name` | .77rem | 700 | ellipsis 1 baris |
| `.page-meta` | .65rem (mono) | 500 | `letter-spacing: -.02em` |
| footer | .73rem (0.69rem mobile) | 400 | — |

### Prinsip tipografi

- Judul besar dan rapat (`letter-spacing` negatif) untuk kontras dengan microcopy mono yang renggang dan huruf kapital.
- Angka penting selalu mono + `font-variant-numeric: tabular-nums` agar tidak bergeser saat berubah.
- Panjang baris dibatasi (hero `38ch`, empty state `28ch`) agar nyaman dibaca.
- `text-wrap` tidak dipakai; pemotongan memakai `overflow: hidden; text-overflow: ellipsis; white-space: nowrap`.

## 4. Bentuk, Border, dan Bayangan

| Token / nilai | Penggunaan |
| --- | --- |
| `--radius: 20px` | Kartu utama, section halaman |
| 17px | Kartu di mobile (`≤620px`) |
| 12–14px | Dropzone, input, tombol, kotak info |
| 10–11px | Tombol kecil, brand mark, link skip |
| 8px | Chip tag, tombol saran, satuan input |
| 999px | Pill, badge hitungan, progress track |
| 6px | Badge preview, tombol geser halaman |
| 2px | Kertas preview |
| Border komponen | `1.2px–1.6px solid var(--ink)` |
| Border tipis | `1px solid var(--line)` atau `1.5px dashed var(--ink)` (dropzone) |
| `--shadow-hard` | `5px 5px 0 var(--ink)` (kartu hasil) |
| Hard shadow kecil | `2px 2px 0 var(--ink)` (chip, tombol ikon), `3px 3px 0 var(--ink)` (tombol utama/brand mark), `4px 4px 0 var(--ink)` (hover tombol utama) |
| Shadow lembut | `0 14px 30px -24px rgba(24,23,17,.55)` (kartu upload/settings) |
| Shadow kertas | `0 2px 2px rgba(24,23,17,.16), 0 20px 30px -15px rgba(24,23,17,.55)` |
| Garis dekoratif | `border-top: 5px solid var(--ink)` pada body (4px mobile); `border-top: 1px dashed var(--line)` pemisah |

## 5. Layout & Spacing

- **Container**: `.page-wrap` `max-width: 1260px`, padding `0 30px 34px` (22px ≤820px, 15px ≤620px).
- **Header**: flex space-between, padding `22px 0 10px`.
- **Hero**: grid `minmax(0, 1.6fr) minmax(270px, .72fr)`, gap 44px, padding 40px 0; turun jadi 1 kolom ≤1000px.
- **Workbench**: grid `1.04fr / .96fr`, gap 24px; di ≤1000px jadi 1 kolom, lalu upload-card full width dan settings/result bersebelahan, kembali 1 kolom ≤820px.
- **Form grid**: `1.1fr / .9fr`, gap 12px; ≤620px dua kolom sama lebar, ≤370px 1 kolom.
- **Grid halaman**: `repeat(auto-fill, minmax(156px, 1fr))`, gap 13px; ≤620px minmax 138px; ≤370px 2 kolom.
- **Ritme spasi umum**: 6, 8, 9, 10, 11, 12, 13, 15, 16, 18, 20, 22, 24 px. Jarak antar kartu 20px, padding kartu 17–22px.
- **Header brand**: mark 38×38 px radius 11px, `rotate(-3deg)` (berputar ke `3deg` saat hover).
- **Target sentuh**: tombol utama min-height 52px (50px mobile), tombol teks 36px, tombol geser halaman 28px.

## 6. Komponen Utama

### Tombol

- **Primer** (`.btn-primary`): biru, teks putih, border tinta 1,5px, radius 13px, hard shadow 3px. Hover: `--blue-dark`, terangkat `translate(-1px,-1px)` dengan shadow 4px. Active: turun `translate(2px,2px)` shadow 1px. Disabled: latar `--paper-deep`, teks `#8C8578`, tanpa shadow. Saat status di atas batas, latar berubah oranye dengan teks tinta.
- **Sekunder ikon** (`.btn-icon`): permukaan terang, border tinta, 52×52 px; hover lime dan terangkat.
- **Chip/tombol saran** (`.btn-suggest`): tinta, teks putih, radius 8px; hover biru.
- **Tombol teks** (`.btn-text`): permukaan dengan border `--line`; hover border tinta; varian `.danger` hover merah lembut.
- **Preset pill** (`.preset`): pill transparan; aktif = latar tinta, teks permukaan.
- **KBD**: mono .65rem, border `--line` dengan bawah 2px, radius 5px, latar `--paper`.
- **Semua tombol**: `font: inherit`, transisi 0.15s ease, `cursor: pointer`, tanpa highlight tap.

### Kartu & Status

- Kartu dasar: `--surface`, border tinta 1,5px, radius 20px.
- **Pill status**: radius penuh, border tinta 1,2px, titik 6px `currentColor` di depan.
  - idle: latar `--paper`, teks `--ink-soft`
  - processing: latar `--blue-soft`, border & teks biru, titik berdenyut
  - ready: latar lime, teks tinta
  - warning: latar oranye, teks tinta
  - error: latar `--danger-soft`, border & teks merah
- **Kartu metrik gelap**: latar tinta, radius 16px, nilai sebelum putih, nilai sesudah lime (oranye bila melebihi batas, redup bila kosong), panah dalam lingkaran oranye 36px.
- **Saving chip**: lime dengan border tinta; netral memakai `--paper` dan `--muted`.

### Form & Dropzone

- **Input**: tinggi 50px, radius 12px, border tinta 1,5px, latar putih; fokus menampilkan border biru + ring `0 0 0 3px rgba(42,73,241,.22)`. Invalid: border `--danger` dan latar `--danger-soft`. Satuan (`.input-unit`) berupa chip tinta di kanan dalam.
- **Select**: tinggi 50px, radius 12px, border tinta, panah SVG absolut di kanan, fokus sama seperti input.
- **Dropzone**: border putus-putus `#968F80` 1,6px, radius 14px, gradien krem, hover/dragover berubah ke biru lembut dengan border solid biru. Ikon 52px miring `-2deg` dengan hard shadow oranye 3px; hover berubah biru dan tegak.
- **Kotak info** (`.rule-box`): biru lembut, border `#C6D0FF`, ikon biru, radius 12px.
- **Notice / alert**: sudut membulat 10–12px dengan border dan latar bernuansa oranye/merah sesuai tingkat keparahan.

### Preview & Progres

- **Panggung preview**: latar grid, border tinta 1,5px, radius 15px, min-height 354px (290px mobile), kertas putih dengan rasio A4/Letter/gambar dan shadow lembut.
- **Badge panggung**: mono .62rem, latar tinta, pojok kiri atas; badge bawah memakai lime.
- **Skeleton**: kertas dengan batang placeholder `#DFD9CC` dan judul `#C7BFAE`, ditimpa garis scan biru (`2.1s` linear infinite).
- **Progress bar**: track 10px radius penuh, border tinta, latar `--paper-deep`; isi gradien biru → `#6B82FF`, lebar beranimasi 0.22s ease.
- **Kartu halaman**: border tinta 1,5px, radius 13px, thumbnail persegi dengan latar titik, nomor halaman badge mono, tombol hapus bulat yang berputar `6deg` dan berubah oranye saat hover, tombol geser atas/bawah bergaris putus-putus.

## 7. Gerak (Motion)

| Elemen | Animasi |
| --- | --- |
| Transisi umum | 0.15s ease (hover/fokus) |
| Transform tombol/dropzone | 0.18–0.2s ease |
| Progress bar | width 0.22s ease |
| Kertas masuk | `paper-in` 0.38s `cubic-bezier(.2,.8,.2,1)` (fade + naik 8px + scale .975 + rotate -.6deg) |
| Garis scan | `scan` 2.1s `cubic-bezier(.45,0,.55,1)` infinite |
| Pulse status | 2.6s infinite (dot offline), 1.2s (pill processing) |
| Reduced motion | Semua animasi/transisi dipangkas ke 0.001ms, `scroll-behavior: auto`, garis scan disembunyikan |

Prinsip: animasi hanya untuk umpan balik interaksi dan status proses, durasi pendek, tanpa easing berlebihan.

## 8. Aksesibilitas

- Fokus keyboard: `outline: 3px solid var(--blue); outline-offset: 3px` via `:focus-visible`.
- Skip link tersembunyi di atas layar, muncul saat fokus.
- `::selection` memakai lime dengan teks tinta.
- Kelas `.sr-only` tersedia untuk teks khusus pembaca layar.
- Ikon dekoratif `aria-hidden`, tombol ikon memiliki `aria-label` deskriptif.
- Mendukung `prefers-reduced-motion`.
- Ukuran teks kecil (0.62–0.77rem) dipakai untuk metadata, bukan isi utama; isi utama ≥0.81rem.
- Status tidak hanya bergantung pada warna: selalu ada teks status ("Sesuai target", "Belum muat", dsb.) dan ikon.

## 9. Breakpoint Responsif

| Breakpoint | Perubahan utama |
| --- | --- |
| `≤1000px` | Hero & workbench jadi 1 kolom; upload full width, settings + result bersebelahan; shadow kartu hasil 4px |
| `≤820px` | Semua kartu workbench 1 kolom; padding container 22px |
| `≤620px` | Border atas body 4px; padding 15px; h1 pakai skala vw; kartu radius 17px; form 2 kolom; tombol full-width di dropzone; ukuran preview & metrik mengecil; grid halaman 138px |
| `≤370px` | Form 1 kolom; grid halaman 2 kolom; metrik & tombol lebih kecil; label brand disembunyikan |

Lebar minimum yang didukung: **320px**; lebar konten maksimum **1260px**.

## 10. Cuplikan Token Siap Pakai

```css
:root{
  /* Warna */
  --paper:#F3EFE4;
  --paper-deep:#E8E2D3;
  --surface:#FFFDF8;
  --ink:#181711;
  --ink-soft:#2E2C24;
  --muted:#655F54;
  --line:#D6CFC0;
  --blue:#2A49F1;
  --blue-dark:#1E3AD8;
  --blue-soft:#E8ECFF;
  --orange:#FF6B3A;
  --lime:#D9F36B;
  --green:#0B7650;
  --danger:#B6371B;
  --danger-soft:#FCE9E2;

  /* Bentuk */
  --radius:20px;
  --shadow-hard:5px 5px 0 var(--ink);

  /* Tipografi */
  --font-sans:"Avenir Next","Segoe UI",system-ui,-apple-system,"Helvetica Neue",Arial,sans-serif;
  --font-mono:ui-monospace,"SFMono-Regular","Cascadia Mono","Roboto Mono",Menlo,Consolas,monospace;
}
```

## 11. Panduan Cepat Saat Membuat Halaman Baru

1. Mulai dari latar `--paper` berpola titik dan garis atas tinta 5px.
2. Bungkus konten dengan lebar maksimum 1260px dan padding 30px.
3. Gunakan kartu `--surface` dengan border tinta 1,5px dan radius 20px; tambahkan hard shadow hanya pada elemen yang perlu menonjol.
4. Judul: sans 800 dengan tracking negatif. Metadata/angka: mono, uppercase bila label, tabular untuk angka.
5. Satu aksi utama biru per layar; status sukses lime, perhatian oranye, error merah.
6. Jaga target sentuh ≥ 44px untuk aksi utama, sediakan fokus biru 3px, dan hormati `prefers-reduced-motion`.
7. Uji pada lebar 320, 370, 620, 820, 1000, dan 1440 px.
