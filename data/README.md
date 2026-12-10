# Data — snapshot statis growth ekosistem HAX + skema penilaian

Salinan dari `haxtheweb/praw` → `ecosystem/build/data/growth/` (Apache-2.0):
series.json, payload.json, elements.json, themes.json, repos.json, contributors.json.
Asal-usul: dibuat upstream 2026-11-30 (`meta.generated`), commit sumber `da2f21ea`.

Ditambah `penilaian/` — skema `penilaian-siswa/v1` + contoh payload guru,
selaras dengan jurnal penilaian per siswa (nis, nama, tugas, tanggal, level
mahir|cukup|perlu-bimbingan, skor 0-100, catatan, bukti, remidi). Satu file
agregat per kelas/tugas; bisa digenerate dari jurnal-jurnal per siswa.

Sengaja **statis** agar penilaian stabil; snapshot per tanggal di atas.
