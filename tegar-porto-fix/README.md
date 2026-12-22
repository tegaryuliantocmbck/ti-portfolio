# Portofolio Tegar Yulianto

Website portofolio pribadi Tegar Yulianto dengan tampilan dark modern, gradient accent, animasi CSS, dan layout responsif. Halaman ini memperkenalkan profil, keahlian, karya, galeri, serta informasi kontak.

## Fitur

- Navigasi satu halaman dengan anchor link
- Hero section dengan call-to-action
- Profil singkat dan informasi pendidikan
- Daftar keahlian frontend, backend, tools, dan soft skills
- Enam kartu proyek dengan tautan demo atau dokumentasi
- Galeri foto dengan tampilan marquee
- Bagian kontak dengan email, nomor telepon, lokasi, GitHub, dan Instagram
- Formulir kontak siap dihubungkan ke layanan backend atau form handler
- Layout responsif untuk desktop dan perangkat mobile

## Teknologi

- HTML5
- CSS3
- SVG inline untuk ikon
- Google Fonts melalui `Space Grotesk` dan `Inter`

Proyek ini merupakan website statis dan tidak menggunakan framework atau package manager.

## Struktur proyek

```text
tegar-porto/
├── index.html
├── README.md
└── assets/
    ├── css/
    │   └── style.css
    └── images/
        ├── profile.png
        ├── aqidatuna-cover.jpeg
        ├── aqidatuna-gallery.jpeg
        ├── belajar-it.jpeg
        ├── engg-lis-vlog.jpg
        ├── gallery-portrait-01.jpg
        ├── gallery-portrait-02.jpeg
        ├── gallery-portrait-03.jpeg
        ├── gallery-portrait-04.jpeg
        ├── gallery-portrait-05.jpeg
        ├── it-project.jpg
        ├── karya-tulis-cover.png
        ├── karya-tulis.jpeg
        ├── tahfidz-al-quran-thumbnail.jpg
        ├── tahfidz-thumbnail.jpg
        └── tahfidz.jpeg
```

## Menjalankan secara lokal

Tidak ada proses instalasi dependency. Jalankan server HTTP dari root proyek agar semua asset relatif dapat dimuat dengan benar.

```bash
python3 -m http.server 4173
```

Buka `http://localhost:4173` di browser.

Alternatif menggunakan PHP:

```bash
php -S localhost:4173
```

## Menyesuaikan konten

- Edit teks, tautan proyek, dan informasi kontak di `index.html`.
- Ganti gambar di `assets/images/` dan pertahankan path yang digunakan di `index.html`.
- Sesuaikan warna, spacing, breakpoint, dan komponen visual di `assets/css/style.css`.
- Ganti `action="#"` pada formulir kontak dengan endpoint layanan form atau backend sebelum digunakan untuk menerima pesan.

## Tautan profil

- GitHub: [tegaryuliantocmbck](https://github.com/tegaryuliantocmbck)
- Instagram: [@Garryyll__](https://instagram.com/Garryyll__)
- Email: `tegaryuliantoinfinix@gmail.com`

## Lisensi

Belum ada lisensi open source yang ditentukan. Minta izin sebelum menggunakan ulang konten, foto, atau identitas pribadi yang ada di dalam portofolio.
