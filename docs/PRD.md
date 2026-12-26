# Pancer — Product Requirements Document
Versi 1.0 | 26 Desember 2026 | Baseline perencanaan (persetujuan implementasi belum diberikan)

## 1. Tujuan dan scope
Menggantikan pencatatan manual latihan, kehadiran dan pembinaan menjadi sistem yang ringkas dan akurat; santri juga dapat memantau informasi pribadi. Satu PWA responsif, 1 ranting awal, 36 akun (1 admin, 4 pelatih, 31 santri). Empat tingkat sabuk dapat dikonfigurasi. Perluasan ranting diantisipasi pada schema namun konsolidasi lintas cabang dan self-service onboarding cabang ditunda.
Prioritas P0: Auth, anggota, kartu QR, jadwal, absensi offline, sinkronisasi, materi, keamanan, backup dasar. P1 (tetap target V1 setelah P0 stabil): penilaian, iuran, pengumuman dan laporan. P2 pasca V1: multi-ranting operasional penuh, notifikasi push, inventaris, prestasi, AI pose estimation, pembayaran digital, media offline berat. Tidak ada APK/Play Store, chat atau biometrik pada V1.

## 2. Aktor dan hak akses
A=admin, P=pelatih, S=santri. Semua akses dibatasi ranting kecuali fungsi operator proyek terpercaya. Hak terlarang secara default; hak finance tambahan eksplisit hanya untuk pelatih yang ditunjuk.
| Aksi | A | P | S |
|---|---|---|---|
| Lihat/edit profil sendiri (field terbatas) | R/W | R/W | R/W |
| Daftar anggota dan perubahan data inti | R/W | R/W | sendiri R |
| Role, status akun, level master, ranting | R/W online | R | informasi relevan R |
| Jadwal/sesi/pencatatan absensi | R/W | R/W | jadwal dan absensi sendiri R |
| Kartu QR | semua terkait R | semua terkait R | sendiri R |
| Materi sesuai tingkat, publikasi | R/W | R/W | R sesuai level |
| Penilaian dan riwayat kenaikan | R/W | R/W | sendiri R |
| Iuran/tagihan/ledger | R/W | hanya izin finance | sendiri R |
| Pengumuman | R/W | R/W | R |
| Laporan | semua rumpun | latihan saja (finance jika izin) | pribadi |
| Backup/restore, otorisasi akun | A/operator | — | — |
Catatan: pembuatan akun Auth/reset administrasi via operator terpercaya Firebase pada V1; UI admin mengelola profil aplikasi dan status yang sudah diprovisi, bukan membuat kredensial secara langsung.

## 3. Kebutuhan fungsional dan acceptance criteria
| ID | Modul | Kebutuhan | Acceptance criteria |
|---|---|---|---|
| FR01 | Auth | Email/password online, sesi tersimpan pada perangkat tepercaya, PIN lokal opsional; logout dan reset password | Login pertama online; buka ulang offline jika cache siap; logout menunggu/tangani pending; akun nonaktif ditolak server; tidak menyimpan password |
| FR02 | Dashboard | Ringkasan sesuai role, jadwal terdekat, status sinkronisasi | Statistik akurat dari data berhak akses; data lokal diberi tanda; santri tidak melihat metrik pribadi orang lain |
| FR03 | Anggota | Tambah, cari/filter, edit, arsip, tingkat, status; profil ID unik | ID tetap meski nama berubah; anggota arsip tetap punya riwayat; edit master online dan konflik tidak menimpa diam-diam |
| FR04 | QR | QR identitas opaque, kartu digital/cetak, input manual alternatif | Kamera dengan izin; QR bisa ditampilkan offline; QR asing/nonaktif ditolak sesuai cache; pelatih verifikasi nama; tidak ada PII di QR |
| FR05 | Jadwal | Jadwal dan sesi latihan; daftar peserta target; sesi open/closed/cancelled | Sesi memiliki ID tetap; terjadwal dan dapat disiapkan sebelum latihan; sesi batal dikeluarkan dari rekap |
| FR06 | Absensi | Scan/manual, hadir/izin/sakit/alfa; koreksi dengan alasan; offline | Satu record per sesi+anggota; percobaan duplikat tidak menambah hitungan; pending bertahan reload dan dikonfirmasi saat online; koreksi online tercatat; alfa final dibuat setelah penutupan |
| FR07 | Materi | Judul, kategori, level, deskripsi, urutan, YouTube embed, status publikasi | Hanya materi publikasi dan level berhak; teks yang disiapkan tersedia offline; video membutuhkan koneksi dan menampilkan fallback |
| FR08 | Penilaian | Checklist kompetensi/rubrik manual, catatan pelatih, kenaikan tingkat historis | Santri hanya melihat miliknya; riwayat tidak hilang; penilaian bukan otomatis dari AI; perubahan tingkat online |
| FR09 | Iuran | Siklus bulanan, nominal per periode, tagihan dan ledger, pembayaran tunai/transfer dicatat manual, koreksi/reversal | Nominal integer rupiah; tidak ada gateway; transaksi hanya final online; draft lokal bukan lunas; subtotal dan status benar; student read-own |
| FR10 | Pengumuman | Publikasi ke ranting; daftar terbaru | Hanya penerima berhak membaca; offline menampilkan salinan terakhir; tidak perlu push pada V1 |
| FR11 | Laporan | Filter periode/level, rekap kehadiran dan iuran, ekspor CSV, PDF melalui print, XLSX bila dibutuhkan | Scope akses dipertahankan pada export; periode benar; data belum sync ditandai; laporan resmi dari server |
| FR12 | Pengaturan | Pengelolaan level, role/status, opsi perangkat dan preferensi | Nama/urutan empat tingkat tidak di-hardcode; perubahan sensitif online; tidak dapat menaikkan role sendiri |
| FR13 | Sync | Cache awal, pending/confirmed/rejected, retry, konflik, update PWA | Tidak ada sukses palsu; retry idempotent; penolakan ditampilkan; reload tidak menghapus pending; update aman |
| FR14 | Backup | Ekspor terstruktur terproteksi, prosedur restore terkendali | Admin/operator menghasilkan backup; format dan versi tercatat; restore dry-run ke emulator dan rekonsiliasi; tidak mengunggah backup ke publik |

## 4. Alur inti
- Onboarding: operator membuat akun Auth → profil aplikasi terkait UID dan ranting → pengguna login → konfirmasi perangkat pribadi → cache awal → status siap offline. Akun tanpa profil aktif tidak dapat data.
- Latihan: pelatih siapkan sesi saat online dan cache daftar anggota → buka sesi tersedia → scan kartu → nama/status muncul → catat hadir lokal → pelatih lihat daftar dan koreksi online jika perlu → setelah semua petugas sinkron, tutup sesi dan finalisasi alfa → santri melihat rekap pribadi. Mode pesawat sebelum persiapan sesi harus memberi pesan, bukan menciptakan sesi liar.
- Materi: pelatih unggah video milik perguruan secara eksternal (YouTube bila diizinkan), tempel ID/link, pilih tingkat, tulis ringkasan, publikasikan. Santri membuka materi sesuai level; offline teks saja.
- Iuran: admin membuat periode/tagihan untuk anggota aktif → petugas berizin mencatat pembayaran online (draft offline opsional) → receipt dan saldo → jika salah, reversal terotorisasi, bukan hapus ledger. Santri melihat tagihan pribadi.

## 5. Aturan bisnis
- BR01 ID anggota immutable; arsip alih-alih hapus. Pisahkan akun pengguna dari anggota (admin/pelatih tidak harus menjadi santri).
- BR02 1 catatan absensi per sessionId+memberId; status hadir/izin/sakit/alfa; jam scan perangkat bukan bukti jam server. Sesi ditutup online setelah sinkron; penulisan terlambat ditinjau, tidak hilang diam-diam.
- BR03 Denominator persentase kehadiran = sesi selesai yang anggota terdaftar saat sesi dibuka; hadir dibagi denominator, batal dikecualikan, data belum final diberi label, nol sesi = —. Kebijakan izin/sakit pada persentase dikonfirmasi PO.
- BR04 Level empat slot konfigurasi (Level 1–4 label sementara), ID dan urutan stabil, tidak ada asumsi warna sabuk. Materi boleh multi-level melalui publikasi per level yang aman; level baru tidak otomatis membuka semua konten.
- BR05 Iuran: 1 tagihan per anggota+periode; nominal snapshot; rekening eksternal tidak disimpan, ledger immutable, transaksi idempotent; koreksi dengan reversal terkait. Untuk V1 tidak ada kelebihan bayar, konfirmasi tidak melebihi saldo; cicilan diperbolehkan sebagai usulan.
- BR06 Santri hanya data pribadi dan konten sesuai ACL. Tidak ada leaderboard nilai/keuangan publik. Ambil data minimum; komunikasi wali jika relevan ditunda sampai izin/aturan jelas.
- BR07 Sesi login offline hanya sesi yang sudah pernah terverifikasi; pencabutan akun tidak langsung terlihat offline, server memeriksa ulang setiap write.
- BR08 YouTube unlisted bukan privat. Konten rahasia jangan menggunakan link unlisted; jangan mengunduh/cache konten YouTube melalui API. Backup sumber video tetap milik perguruan.

## 6. Matriks offline
| Fitur | Offline setelah persiapan | Online |
|---|---|---|
| Login pertama/aktivasi/perubahan role | Tidak | Ya |
| Buka sesi login tersimpan, kartu pribadi | Ya | Ya |
| Daftar anggota & jadwal cache | Baca | Baca/tulis |
| Scan absensi pada sesi siap | Tulis lokal pending | Ya |
| Buat/ubah sesi dan koreksi absensi/finalisasi | Tidak | Ya |
| Materi/pengumuman/penilaian terakhir | Baca cache | Ya |
| Input penilaian | Draft lokal (opsional P1) | Konfirmasi |
| Iuran | Baca cache, draft belum final | Konfirmasi ledger |
| Backup/restore dan laporan resmi | Tidak | Ya |
| Video | Tidak | Ya |
Cache dapat hilang karena penghapusan data browser; tidak menjanjikan semua data tersedia offline.

## 7. Nonfungsional
NFR01 Target biaya Rp0, Spark tanpa billing; monitor kuota, jangan mengaktifkan Blaze.
NFR02 Uji HP RAM 2–3 GB bila tersedia; target total transfer boot pertama ≤2 MB terkompresi (tanpa video; catat aktual), cached launch ≤2 detik median pada perangkat uji; QR respons setelah terbaca ≤1 detik target.
NFR03 Offline setelah persiapan, pengiriman otomatis saat aplikasi aktif dan server dapat dijangkau; proteksi perubahan lokal, retry, status jelas.
NFR04 Bahasa Indonesia, responsif 360 px ke atas, aksesibilitas WCAG AA sebagai target, target sentuh ≥44 px, input sederhana, fallback manual kamera.
NFR05 Deny by default, lintas akun/ranting ditolak, PII minimal, tidak simpan secret di source, tidak gunakan fixture nyata. Uji rule positif/negatif.
NFR06 Pemeliharaan modular, dokumentasi dan pengujian terulang, repo dimiliki PO, deployment dapat dipulihkan. Tidak ada Critical/High terbuka saat rilis.
NFR07 Uji lintas 36 akun sintetis, beberapa client paralel dan dua HP fisik minimal; sahkan performa dengan observasi.
NFR08 Backup berkala manual terproteksi (usulan mingguan dan sebelum rilis), uji pemulihan.

## 8. Keputusan PO yang masih terbuka (tidak menghalangi UI prototipe)
- Nama/urutan tingkat dan aturan perpindahan; logo resmi sudah disediakan, izin penggunaan produksi dikonfirmasi.
- Nama ranting/lokasi/jadwal, identitas yang wajib dicatat, daftar 36 akun (tanpa membagikan password di chat), perangkat/OS/browser minimum aktual.
- Aturan absensi izin/sakit, batas koreksi, petugas finalisasi; target peserta termasuk pelatih atau santri saja (baseline santri).
- Nominal, jatuh tempo, cicilan, dispensasi, petugas finance, rekening tidak dibutuhkan di V1; jangan membuat tagihan riil sebelum dikonfirmasi.
- Rubrik penilaian, materi yang boleh direkam/dibagikan, prosedur privasi dan retensi termasuk jika santri di bawah umur.
- Pemilik project Firebase, akun Git, akses dan jadwal UAT. Semua default sementara dicatat sebagai usulan, bukan fakta resmi.
