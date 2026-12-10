Brief tugas — jalur lanjutan (situs HAXcms penuh)
-------------------------------------------------

Lanjutan dari jalur dasar [hax-growth-student-dashboard](https://github.com/andyid23/hax-growth-student-dashboard). Di jalur ini siswa tidak lagi menulis komponen terpisah, tetapi **membangun situs HAXcms ini sendiri**: meniru visual hax.cloud sebagai _theme_, mengisi halaman dari data growth, dan mengelola struktur situs.

### Pekerjaan wajib

1.  **Theme custom** — tiru visual hax.cloud (tipografi, token DDD, dark mode) sebagai theme HAXcms di `custom/`, terbaca di semua halaman. Acuan: skill `hax-theme-builder`.
2.  **4 halaman data** — dari `data/`: katalog elemen (elements.json), galeri tema (themes.json), peta repo (repos.json), dinding kontributor (contributors.json). Konten halaman memakai komponen HAX yang benar.
3.  **1 halaman analisis** — pilih satu dataset, tulis analisis tren (series.json) dengan minimal satu visual: bisa SVG statis, tabel `editable-table`, atau komponen sendiri.
4.  **Panel penilaian** — isi `data/penilaian/` mengikuti skema `penilaian-siswa/v1` (lihat data/README.md); rubrik memakai Bloom: Remember 5% … Create 20%.

### Kaidah yang diukur

*   Situs terbuka dari file portabel: `site.json` + `pages/` + `data/` — tidak boleh ada langkah build pribadi
*   Kontras minimal WCAG AA di light & dark mode (polanya diperbaiki di jalur dasar — lihat commit `f1dca24`)
*   Struktur heading benar, semua visual punya teks alternatif + tabel data tersembunyi
*   Struktur outline dibebaskan, tetapi **konten hax.cloud tidak boleh disalin** (lisensi by-sa situs asal — boleh ditiru struktur & tampilannya, tulis isi sendiri)

### Pengumpulan & penilaian

*   Branch `tugas/<nama>` → pull request; PR berisi situs hasil kerja + ringkasan analisis + kritik diri (Evaluate)
*   Audit otomatis: `hax-a11y-audit`, `hax-udl-audit`, `hax-multimedia-principles-audit`; umpan balik berjenjang via `hax-feedback-design`
*   Data penilaian guru masuk sebagai payload `penilaian-siswa/v1` — sama seperti jalur dasar