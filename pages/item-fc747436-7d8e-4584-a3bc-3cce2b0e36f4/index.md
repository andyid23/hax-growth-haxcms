Panduan meniru visual hax.cloud
-------------------------------

Temuan riset yang jadi dasar panduan ini (halaman laporan lengkap ada di situs drupal-hax):

1.  **hax.cloud adalah situs HAXcms penuh** — halamannya memuat `haxcms-site-builder`, `HAXCMSLitElementTheme`, wc-autoload. Jadi yang ditiru adalah _theme_ HAXcms, bukan kode chart terpisah.
2.  Tidak ada implementasi chart di repo praw — `ecosystem/web/` hanya data JSON/MMD. Meniru visual = meniru **kesetiaan tampilan**: token warna DDD, tipografi, dark mode, dan tata halaman.
3.  `@haxtheweb/ddd` tidak tersedia di npm/CDN — token asli diekstraksi sendiri dari DevTools hax.cloud (Styles → cari `--ddd-`) dan dicatat sumbernya. Ini bagian tugas, bukan dibagikan jadi.

### Langkah meniru

1.  Buka hax.cloud → DevTools → Styles → kumpulkan token `--ddd-*` yang dipakai (warna, spasi, tipografi)
2.  Catat pasangan token: latar ↔ teks (di kedua mode, light & dark) — **hitung rasio kontrasnya**, jangan perkiraan (kasus jalur dasar: putih-di-atas-putih lolos perhatian hingga diaudit)
3.  Buat theme HAXcms di `custom/` memakai token itu; uji di semua halaman situs ini
4.  Perbandingan visual: screenshot hax.cloud vs situsmu, lampirkan di PR

### Batas meniru

*   Boleh: struktur outline (site.json hax.cloud dipakai sebagai referensi hierarki saja), skema visual, pola navigasi
*   Tidak boleh: menyalin konten teks/gambar hax.cloud (lisensi by-sa konten asal — tulis isi sendiri dari data growth)
*   Wajib: atribusi HAXTheWeb/praw di README dan NOTICE jalur dasar — repo ini mewarisinya