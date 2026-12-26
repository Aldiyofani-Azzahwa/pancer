# Pancer — Changelog dan keputusan proyek
Semua tanggal menggunakan Asia/Jakarta. Versi aplikasi menggunakan SemVer; dokumen initial baseline tidak berarti ada rilis aplikasi.

## [Unreleased] — 26 Desember 2026
### Ditambahkan
- Delapan dokumen inti lean untuk planning, requirements, arsitektur, design, roadmap, test dan aturan AI.
- Nama Pancer dan tagline usulan "Selaras dalam setiap langkah."
- Rancangan satu PWA untuk 1 admin, 4 pelatih, 31 santri; satu ranting, empat tingkat konfigurable.
- Svelte/TS/Vite + Firebase Spark, cache persisten, outbox absensi, rules dan strategi update.
- Empat opsi tema terang dengan aksen emas dari logo Pencak Khas; pilihan belum ditetapkan.
- Roadmap target tujuh hari intensif; quality gate dan 40 skenario pengujian rencana.

### Keputusan teknis/produk
| ID | Keputusan | Alasan/status |
|---|---|---|
| ADR01 | Nama aplikasi Pancer | Dipilih PO; secara filosofis poros/pusat |
| ADR02 | PWA bukan APK native pada V1 | Distribusi link, update terpusat, biaya dan fleksibilitas; verifikasi perangkat |
| ADR03 | Firebase Spark dan tanpa billing | Aplikasi sumbangan; free quota terbatas |
| ADR04 | Offline login via sesi sebelumnya; scan durable outbox | Hindari password lokal, ack server, idempotensi dan review konflik |
| ADR05 | Master edit dan finance final online | Cegah konflik data sensitif; draft offline bukan transaksi final |
| ADR06 | Video YouTube embed + ringkasan cache | Hindari blob video, unlisted bukan privasi; izin materi wajib |
| ADR07 | Lean documentation 8 file | Kurangi duplikasi, konteks AI dan maintenance |
| ADR08 | Tema terang, gold sebagai aksen merek | PO tidak ingin tema gelap suram; palet final pending |
| ADR09 | Prioritas P0 sebelum P1; AI pose di luar V1 | Rilis cepat namun tidak mengurangi kualitas |
| ADR10 | Akun diprovisi operator terpercaya, no public signup V1 | Tidak expose Admin SDK/secret, role terkontrol |
Keputusan yang belum disepakati: lihat ROADMAP DEC01–DEC08. Default teknis adalah usulan sampai review PO.

### Belum dikerjakan
Tidak ada source code, dependency terpasang, Git init, Firebase project, deployment, migrasi atau pengujian aplikasi. Tidak ada rilis v1.0.0. Lanjut F01 hanya setelah persetujuan eksplisit PO.
