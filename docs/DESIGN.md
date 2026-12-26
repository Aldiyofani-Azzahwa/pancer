# Pancer — Identitas dan desain UI/UX
Versi 1.0 | 26 Desember 2026 | Palet menunggu pilihan Product Owner

## 1. Identitas
Nama: Pancer. Tagline: Selaras dalam setiap langkah. Filosofi usulan: pusat, poros, keseimbangan, persatuan serta keteguhan; menjembatani tradisi dan teknologi. Perguruan pertama Pencak Khas.
Referensi visual: logo emas asli pada gambar "WhatsApp Image 2026-12-26 at 09.59.59.webp", bentuk poros vertikal, lengkungan dan geometris tengah. Filosofi bentuk ini interpretasi desain Pancer, bukan makna resmi lambang perguruan. Emas adalah unsur merek; latar hitam dari gambar bukan kewajiban tema aplikasi.
Gunakan logo asli secara proporsional, jangan mengubah bentuk, merekayasa simbol baru, meregangkan, atau menimpakan teks. Untuk logo emas pada tema terang gunakan versi transparan/resmi bila tersedia, atau jadikan logo pada tile kecil gelap yang kontras. File gambar tidak dimodifikasi pada tahap dokumen. Persetujuan brand/asset dan derivasi ikon PWA sebelum implementasi.

## 2. Opsi palet (light-first)
Semua palet memakai aksen emas #C99A3B dan varian dark gold untuk kontras. Gold terang untuk ornament, tidak sebagai tulisan kecil pada putih. Warna status tetap semantik.
| Token | A: Ivory & Sage (rekomendasi) | B: Ivory & Navy | C: Sand & Terracotta | D: Pearl & Charcoal |
|---|---|---|---|---|
| Background | #F8F7F2 | #F5F7FA | #FAF5EC | #F7F7F5 |
| Surface | #FFFFFF | #FFFFFF | #FFFFFF | #FFFFFF |
| Primary/action | #315D4B | #203A5A | #8B4939 | #343434 |
| On primary | #FFFFFF | #FFFFFF | #FFFFFF | #FFFFFF |
| Gold brand | #C99A3B | #C99A3B | #C99A3B | #C99A3B |
| Gold text | #79571B | #79571B | #79571B | #79571B |
| Main text | #20342D | #1C2939 | #3A2A22 | #292929 |
| Muted text | #53635B | #526070 | #6C5B53 | #5B5B5B |
| Border | #DADFD6 | #DCE2E9 | #E6D9CA | #DDDDD9 |
| Feel | Alami dan tenang | Modern profesional | Hangat tradisional | Monokrom elegan |
A direkomendasikan desain awal karena emas dan sage gelap selaras, background ivory terang; B bila ingin nuansa produk digital institusional; C bila ingin kehangatan budaya Jawa; D bila ingin tetap dekat dengan hitam-emas tanpa seluruh aplikasi gelap. Tidak ada palet disahkan sampai PO memilih. Verifikasi kontras WCAG AA dan state focus/hover pada implementasi; jangan gunakan swatch sebagai satu-satunya penanda status.
Status independen: success #206A46, warning #825900, error #AB293B, info #245A89; pasangan teks/background diuji. Dark mode bukan prioritas V1.

## 3. Prinsip dan sistem komponen
Mobile-first 360px (320px graceful), layout nyaman pada desktop; navigasi bawah maksimal 5 item, sidebar desktop. Background terang, surface putih, border tipis, radius 12–14 px, bayangan minimal. Spacing 4/8/12/16/24/32; margin mobile 16. Font system-ui untuk ukuran ringan; body 16, label 14, headline 24–28; hindari font dekoratif berat. Icon outline konsisten; target sentuh 44px min. Focus ring jelas, keyboard, label form eksplisit, reduced-motion, jangan paksa horizontal scroll (tabel boleh scroll dengan konteks).
Komponen: AppShell, TopBar, BottomNav, StatusBanner, SyncIndicator, StatCard, ListRow, SearchFilter, EmptyState, ErrorState, Skeleton, ConfirmDialog, FormField, Badge, QRCard, ScannerFrame, Receipt, Toast. Tidak hanya warna: icon + teks status. Empty state fokus aksi. Confirm untuk operasi berisiko; undo jika aman. Skeleton ringan, animasi minimal.
UI Bahasa Indonesia; gunakan format tanggal dd MMM yyyy, jam WIB, rupiah lokal. Feedback scan bunyi/vibrasi opsional dan visual; sediakan manual input. Jangan autoplay YouTube.

## 4. Struktur navigasi
| Admin | Pelatih | Santri |
|---|---|---|
| Beranda | Beranda | Beranda |
| Anggota | Anggota | Kartu |
| Absensi | Absensi (tombol inti) | Materi |
| Iuran | Materi | Jadwal |
| Lainnya | Lainnya | Akun |
Lainnya admin: jadwal, materi, penilaian, pengumuman, laporan, akun pengguna, tingkat, backup, pengaturan. Lainnya pelatih: jadwal, penilaian, rekap, pengumuman, izin finance jika diberikan, setting. Akun santri: profil, riwayat absensi, perkembangan, iuran, sinkronisasi. Semua route dibatasi backend, bukan sekadar menu.
Desktop: sidebar kiri, header area, konten lebar max 1200; mobile bottom navigation, formulir layar penuh/sheet bila cocok.

## 5. Spesifikasi halaman
| Halaman/role | Komponen dan tindakan | State khusus |
|---|---|---|
| Login / semua | logo tile, email/password, lihat password, login, lupa password; perangkat tepercaya | belum online, invalid, pending; tidak menanyakan password offline |
| Dashboard / A,P | ringkasan anggota/hadir, sesi terdekat, mulai scan, data lokal | belum ada sesi, belum sync, cached timestamp |
| Beranda / S | salam, kartu cepat, jadwal, perkembangan, iuran pribadi | akun belum linked, offline |
| Anggota / A,P | search, filter level/status, daftar, tambah/detail/edit/arsip | data kosong, archived, edit perlu online |
| Kartu / semua terkait | QR ukuran cukup, nama/ID/level, tampilan layar/cetak | offline cache siap/tidak, nonaktif |
| Jadwal / semua | daftar mingguan, detail sesi, staff CRUD/open | batal/closed, read-only offline |
| Scan / A,P | kamera belakang, pilih sesi open siap, area scan, hasil nama/status, tombol manual | izin kamera, duplicate, invalid, pending, error, flash jika support |
| Rekap absensi / A,P | filter sesi, status, pencarian, finalisasi, koreksi alasan | konflik, roster, pending, closed; finalisasi online |
| Riwayat absensi / S | kalender/daftar dan persen periode | cached, sesi belum final |
| Materi / semua | filter tingkat/kategori, daftar, detail teks + video on-demand | video online only, draft staff, ACL |
| Editor materi / A,P | judul, ringkasan, kategori, level, validasi ID YouTube, publish | permission/error, online |
| Penilaian / A,P,S | checklist/rubrik, catatan, riwayat tingkat; S read-own | belum dinilai, draft, final online |
| Iuran / A,finance,S | periode, tagihan, saldo, receipt; petugas input/reversal; S own read | pending draft, lunas, belum lunas, konflik; tanpa payment gateway |
| Pengumuman / semua | timeline, detail; staff editor | published/draft, offline read |
| Laporan / A,P | filter, tabel/summary, CSV/print; finance scoped | report lokal diberi label, resmi online |
| Akun/tingkat / A | status, role, level CRUD terbatas; info provisioning | no self escalation, online |
| Profil/settings / semua | profil minimum, trusted device, status sync, update, keluar | pending logout, cache health |
| Backup / A | prosedur ekspor operator, status/riwayat dan panduan pemulihan | konfirmasi, online, no secrets |

## 6. Wireframe tekstual prioritas
Dashboard pelatih:
[Logo Pancer | Pelatih | Status sync]
[Latihan berikutnya: tanggal, jam, lokasi]
[Hadir] [Anggota aktif]
[Mulai absensi — tombol utama]
[Daftar kegiatan / pengumuman]
[Beranda | Anggota | Absensi | Materi | Lainnya]
Dashboard santri:
[Logo | Nama | Status]
[Kartu anggota • Tampilkan QR]
[Jadwal berikutnya] [Status iuran]
[Lanjut materi] [Ringkasan perkembangan]
[Beranda | Kartu | Materi | Jadwal | Akun]
Scan:
[Kembali | Sesi | Offline/Pending]
[Viewport kamera dengan frame QR]
[Result: nama dan status + pesan]
[Input manual] [Lihat daftar]
[Hadir 12/31 • 3 belum sync]
Status offline wajib selalu mudah ditemukan: "Offline — 3 absensi menunggu sinkronisasi", "Tersinkronisasi" hanya setelah ack, "2 data perlu ditinjau" untuk konflik. Update: "Pembaruan tersedia — Simpan dan muat ulang" dengan opsi nanti. Jangan paksa reload saat scan/operasi pending.

## 7. Gate desain
PO memilih opsi A/B/C/D; cek logo transparan dan izin; mockup tiga dashboard + scanner + kartu; review di 360px, tablet, desktop; cek dark text contrast, touch target, pembaca layar dan alur offline. Jangan coding sebelum persetujuan tahap. Palet dapat diubah lewat design token, bukan hardcode tiap komponen.
