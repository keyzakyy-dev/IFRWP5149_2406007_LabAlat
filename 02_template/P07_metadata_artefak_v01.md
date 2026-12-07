# Metadata Artefak — P07

- **ID artefak:** 07
- **Judul:** Sequence diagram dan class diagram LAB dan SIA
- **Pertemuan:** 7
- **Sumber skenario:** Tabel skenario P05 (`LAB-UC03`, `UC05`, `UC06`, `UC11`, `UC12`; `SIA-UC08` Input Nilai Mata Kuliah dan `SIA-UC09` Lihat KHS) serta activity diagram P06 (termasuk halaman L4 SIA asli pada commit `886adb1`)
- **Jenis/status:** telah direview (sequence LAB & SIA selesai; class diagram LAB belum diisi)
- **Kakas:** draw.io
- **Pembuat:** 2406007 Sayyid Dzaky Farhan
- **Versi dan tanggal:** V02 02-12-2026
- **Asumsi/pertanyaan:** Pada SIA, `Admin Akademik` disertakan sebagai pengecualian resmi tugas P07 untuk alur pengesahan sebelum publikasi nilai; operasi baca dan pemeriksaan rentang dimodelkan sebagai query agar method domain tetap dua (`inputNilai()` dan `publikasikan()`); asumsi rentang nilai 0–100 mengikuti pertanyaan terbuka P04; `KHS` tidak digambar sebagai lifeline melainkan pesan hasil `KHS(...)`; mekanisme penjadwalan publikasi dan kanal pemberitahuan hasil studi (email/notifikasi aplikasi) belum ditetapkan jobsheet. Pada LAB, berkas `P07_2406007_LAB_class_v01.{drawio,png}` masih kosong.
- **Pemeriksaan:** LAB (`04_model_analisis/P07/LAB/`): 3 sequence diagram tersedia (`peminjaman`, `keputusan`, `pengembalian`, masing-masing `.drawio` + `.png` 3× / ~300 DPI); class diagram LAB (`P07_2406007_LAB_class_v01.{drawio,png}`) masih kosong. SIA (`04_model_analisis/P07/SIA/P07_2406007_SIA_sequence_v01.{drawio,png}`): 1 sequence diagram terpadu `SIA-UC08` → pengesahan → `publikasikan()` → pemberitahuan async → `SIA-UC09` dengan tepat 5 peserta (`Dosen`, `:Sistem Hasil Studi`, `:Nilai Mata Kuliah`, `Admin Akademik`, `Mahasiswa`), 2 fragmen `alt` di belakang garis pesan, 16 panggilan bernomor (15 sinkron + 1 asinkron), 17 pesan balasan garis putus-putus panah terbuka, format visual selaras dengan sequence pengembalian LAB, ekspor PNG 3× (~300 DPI), checklist SIA 20/20 terpenuhi. Review jobsheet P07 mencatat 6 temuan pada `06_laporan/P07_2406007_jobsheet_review_v01.md`.
- **Riwayat revisi:** v01 02-12-2026 draf awal sequence diagram LAB (peminjaman, keputusan, pengembalian) dan SIA (`SIA-UC08`–`UC09`) beserta ekspor PNG; v02 02-12-2026 perbaikan 9 pesan respons sistem ke aktor menjadi balasan garis putus-putus panah terbuka pada sequence SIA, penomoran ulang panggilan 1–16, eksplisitasi status `disahkan`/`terpublikasi`, fragmen `alt` send to back, dan ekspor ulang PNG; 07-12-2026 penambahan berkas metadata artefak P07.
