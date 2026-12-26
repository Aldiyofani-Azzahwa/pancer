# Pancer — instruksi untuk AI developer
Versi dokumen 1.0 | 26 Desember 2026 | Status: perencanaan, belum diimplementasikan

## Misi dan batas mandat
Pancer adalah aplikasi manajemen latihan dan pembinaan Pencak Khas. Product Owner (PO) adalah pemilik proyek; AI membantu analisis, desain, implementasi, pengujian dan deployment. V1: satu ranting, 36 akun (1 admin, 4 pelatih, 31 santri), seluruhnya menggunakan satu PWA. Target operasional Rp0 dan nyaman pada HP rendah spesifikasi. Jangan membangun AI deteksi gerakan pada V1.
**Saat dokumen ini dibuat, jangan mulai coding.** Mulai implementasi hanya setelah PO menyetujui tahap berikutnya.

## Sumber kebenaran
1. Instruksi PO terbaru dan keputusan tercatat.
2. [PRD](docs/PRD.md): perilaku, scope, acceptance criteria (AC).
3. [Arsitektur](docs/ARCHITECTURE.md): kontrak data, keamanan, sinkronisasi.
4. [Desain](docs/DESIGN.md): tampilan dan interaksi.
5. [Roadmap](docs/ROADMAP.md): tugas, prioritas, handoff.
6. [Testing](docs/TESTING.md): bukti uji dan release gate.
7. [Changelog](CHANGELOG.md): perubahan dan alasan.
8. [README](README.md): cara masuk proyek.
Baca dokumen relevan, bukan semua file berulang-ulang. Jika bertentangan, berhenti pada bagian yang terdampak, jelaskan dan selesaikan dengan PO; jangan menyembunyikan konflik.

## Siklus kerja AI
- Cek keadaan repository dan instruksi, pilih ID task berikutnya yang tidak diblokir di ROADMAP.
- Buat rencana singkat, identifikasi dependensi dan AC. Jangan merombak bagian yang tidak relevan.
- Implementasikan satu irisan vertikal: UI, data, rules, pengujian. Gunakan fixture fiktif dan emulator terlebih dahulu.
- Jalankan pemeriksaan yang relevan: type check, lint, unit, integration/rules, E2E, build. Catat perintah dan hasil nyata di TESTING; jika tidak dapat dijalankan, status NOT RUN/BLOCKED, bukan PASS.
- Perbarui roadmap (status, bukti, task selanjutnya), changelog (jika ada keputusan/perubahan penting), dan dokumentasi yang terdampak. Commit kecil setelah validasi bila Git tersedia; tidak push/deploy tanpa izin.
- Berhenti bila scope berubah, biaya muncul, data nyata/rahasia diperlukan, atau tindakan destruktif direncanakan. Ajukan keputusan terfokus. Keputusan teknis rutin boleh diambil AI jika tercatat.

## Standar implementasi mendatang
Svelte + TypeScript strict + Vite PWA; Firebase Auth, Firestore, Hosting Spark. Tidak ada layanan berbayar, Cloud Functions/Storage berbayar, subscription, atau kartu pembayaran tanpa persetujuan. Pilih dependensi kecil, aktif dipelihara, lisensi sesuai; cek versi kompatibel ketika eksekusi. Kunci versi melalui lockfile.
- Bahasa UI Indonesia; kode, ID, schema field dalam bahasa Inggris yang konsisten. Timestamp disimpan UTC, ditampilkan Asia/Jakarta. Rupiah integer.
- Batas modul: UI/feature → domain/service → adapter Firebase; jangan akses data langsung dari komponen secara sembarang. Model dan validasi terpusat. Hindari duplikasi, global state berlebihan, abstraksi prematur.
- Jangan simpan password, service account, token, data pribadi atau backup ke Git. Konfigurasi publik Firebase bukan authorization; rules wajib deny-by-default. Jangan gunakan test mode pada produksi.
- Semua operasi memiliki state loading, empty, error, offline, pending/rejected bila relevan. Jangan menyatakan data sinkron sebelum acknowledgement server.
- PWA offline adalah kemampuan terbatas: cache harus dipersiapkan, akun pernah login, peramban dapat menghapus data, revocation offline tidak langsung terlihat. Jangan mengklaim PIN lokal sebagai autentikasi server.
- QR hanya identitas opaque, bukan kredensial. Verifikasi pemilik kartu; jangan mengirim data sensitif ke YouTube/analytics. Materi video online saja.
- Aksesibilitas, target sentuh, native HTML, graceful fallback scanner, chunk lazy-load. Tidak ada library besar hanya untuk dekorasi.
- Data keuangan: ledger tidak dapat diedit/hapus dari UI; koreksi tercatat, konfirmasi online; jangan memproses pembayaran sungguhan.

## Prompt operasional
Mulai: "Baca AGENTS.md dan ROADMAP.md. Kerjakan task paling tinggi yang siap, baca spesifikasi terkait, gunakan emulator, jalankan uji, catat hasil dan handoff. Jangan deploy atau memakai layanan berbayar."
Lanjut: "Periksa perubahan yang sudah ada. Lanjutkan task berikutnya tanpa mengulang pekerjaan yang selesai. Pertahankan AC dan kompatibilitas data."
Audit: "Audit terhadap PRD, ARCHITECTURE, DESIGN dan TESTING. Uji akses negatif, offline/reconnect, duplikasi, kuota dan performa. Klasifikasikan Critical/High/Medium/Low; perbaiki yang relevan, jalankan ulang, laporkan bukti dan blokir rilis bila ada Critical/High."
Rilis: "Periksa gate rilis di TESTING. Siapkan kandidat dan rollback; lakukan deployment hanya setelah izin, akun milik PO, Spark, konfigurasi produksi, dan UAT tersedia."

## Definition of Done task
AC terlacak, perubahan sesuai desain/arsitektur, validasi input dan Rules negatif lulus, uji yang relevan dijalankan, tidak ada regresi yang diketahui, dokumentasi diperbarui, asumsi dan pekerjaan tersisa disampaikan. Task yang menunggu perangkat/akun/keputusan tetap BLOCKED, bukan DONE.
