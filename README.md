# Pancer
**Selaras dalam setiap langkah.**

Pusat latihan, keanggotaan, dan pembinaan pencak silat. Pancer berarti poros/pusat; aplikasi menyatukan pengelolaan perguruan, kedisiplinan dan pembelajaran tanpa meninggalkan tradisi. Pengguna pertama: Pencak Khas. Identitas visual berbasis emas terinspirasi logo asli perguruan; tema terang diutamakan, palet final menunggu pilihan PO.

**Status:** dokumentasi awal disusun 26 Desember 2026. Belum ada source code, repository Git terinisialisasi, Firebase project, layanan live, atau hasil pengujian. Target rilis v1.0.0 sesudah seluruh gate terpenuhi.

| Skala awal | Jumlah |
|---|---:|
| Admin | 1 |
| Pelatih | 4 |
| Santri | 31 |
| Total akun | 36 |
| Ranting | 1 (desain siap diperluas) |
| Tingkatan | 4 (nama menyusul) |

## Produk
Satu PWA mobile-first untuk ketiga peran; QR kehadiran, anggota, jadwal, materi, penilaian, iuran, pengumuman, laporan. Pernah login dan menyiapkan cache sebelum offline; data yang didukung tersimpan lokal dan dikirim saat koneksi pulih. Video YouTube memerlukan internet. Tidak ada AI pose detection pada V1. Target biaya Rp0 selama kuota gratis mencukupi.

## Dokumentasi
| Acuan | Fungsi |
|---|---|
| [AGENTS](AGENTS.md) | Aturan AI dan prompt reusable |
| [PRD](docs/PRD.md) | Scope dan kebutuhan |
| [ARCHITECTURE](docs/ARCHITECTURE.md) | Data, keamanan, offline dan biaya |
| [DESIGN](docs/DESIGN.md) | Identitas, UI/UX |
| [ROADMAP](docs/ROADMAP.md) | Task, status, keputusan tertunda, handoff |
| [TESTING](docs/TESTING.md) | QA, acceptance, UAT dan rilis |
| [CHANGELOG](CHANGELOG.md) | Riwayat dan keputusan |
Dokumen ini merupakan file kedelapan.

## Struktur repository rencana
```
pancer/
  AGENTS.md
  README.md
  CHANGELOG.md
  docs/{PRD,ARCHITECTURE,DESIGN,ROADMAP,TESTING}.md
  src/        # rencana, belum dibuat
  public/     # logo dan ikon nanti
  tests/      # rencana
  firestore.rules
  firestore.indexes.json
  firebase.json
  package.json
  .env.example
```

## Menjalankan dan kontribusi (rencana, belum executable)
Buka root repository, baca AGENTS dan ROADMAP. Setelah foundation dibangun, prasyarat: Node LTS kompatibel, npm, Git, Firebase CLI dan Java yang sesuai untuk emulator. Perintah yang direncanakan: npm ci; npm run dev; npm run check; npm run lint; npm run test; npm run test:e2e; npm run build. Script belum tersedia dan akan diverifikasi pada task F01. Konfigurasi via .env.local dengan template .env.example; emulator sebagai default lokal. Jangan gunakan data nyata di lingkungan pengembangan.

## Distribusi dan pemeliharaan
Saat siap, PO membuat project Firebase Spark miliknya dan mengotorisasi developer. Gunakan domain HTTPS bawaan Firebase (contoh usulan pancer.web.app jika tersedia; belum terdaftar). Bagikan satu link ke grup WhatsApp. Pengguna buka Chrome kompatibel, pilih instal aplikasi/tambah layar utama, login online dan tunggu status siap offline. Pada browser yang tidak mendukung pemasangan, gunakan tab biasa sesuai dukungan fitur.
Pembaruan lewat Hosting; service worker menampilkan tawaran muat ulang setelah versi baru siap dan operasi pending aman. Tidak perlu APK. Rilis memakai tag Git dan aturan rollback dalam ARCHITECTURE.

## Aset
Referensi asli yang disediakan PO: WhatsApp Image 2026-12-26 at 09.59.59.webp. Logo resmi tetap utuh, tidak direka ulang; lihat DESIGN untuk perlakuan visual. File gambar asli terpisah dari paket delapan dokumen ini, akan diintegrasikan setelah izin implementasi. Jangan publikasikan tanpa persetujuan perguruan.
