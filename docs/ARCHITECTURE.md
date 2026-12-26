# Pancer — Arsitektur teknis
Versi 1.0 | 26 Desember 2026 | Rancangan, belum diimplementasikan

## 1. Pilihan dan batasan
SPA PWA mobile-first: Svelte + TypeScript strict + Vite + CSS ringan; Firebase modular SDK (Auth, Firestore), Firebase Hosting Spark; service worker (Workbox/vite-plugin-pwa sebagai kandidat), IndexedDB. QR library kandidat ZXing browser atau alternatif ringan; qrcode generator, lazy-load scanner/ekspor; video YouTube IFrame. Vitest, Playwright, Firebase Emulator Suite. Versi dependensi dipilih sesudah cek kompatibilitas dan lisensi. Tidak menggunakan Cloud Functions, Cloud Storage atau backend berbayar. Jangan menambah SQLite dalam browser.
Trade-off: PWA distribusi lewat link dan update terpusat; cache browser dapat dieviksikan, kamera bergantung kompatibilitas, sinkronisasi background tidak dijamin. Flutter/Kotlin menjadi alternatif jika uji perangkat nyata gagal.
Alur: pengguna → UI Svelte → domain/validation → repository → Firebase SDK (cache persisten) ↔ Firestore; service worker → cache app shell; Auth → identitas; YouTube eksternal untuk video. Tidak ada data pribadi pada cache shell atau request video.

## 2. Struktur modul
- src/routes: route guards dan halaman; src/layouts; src/components: komponen reusable/token.
- src/features: auth, members, attendance, schedules, materials, assessments, payments, announcements, reports, settings; masing-masing views, service, model dan test.
- src/services: Firebase initialization, sync coordination, local queue, export, PWA update.
- src/types, utils: tipe, format tanggal, rupiah, ID/validator.
- public: logo asli yang disetujui, ikon PWA 192/512 dan maskable, aset statis. tests: unit, integration, rules, e2e.
- Environment lokal memakai demo project emulator. Produksi Spark terpisah; konfigurasi publik Firebase via environment. Tidak simpan credential admin atau data pribadi di repo.

## 3. Kontrak Firestore
Semua path di bawah branch kecuali users dan config global. ID branch awal ditentukan saat setup, bukan nama ranting yang di-hardcode. Field audit createdAt/updatedAt (server timestamp saat confirmed), createdBy/updatedBy (UID), version bila edit optimistic concurrency; createdLocalAt untuk event offline. Field yang tidak perlu tidak disimpan. Timestamp UTC, periode YYYY-MM berdasarkan Asia/Jakarta. ID berupa opaque UUID kecuali deterministic key yang dinyatakan. Tidak menyimpan foto/video biner.
| Path | Key/field utama | Akses dan integritas |
|---|---|---|
| users/{uid} | role, branchId, memberId?, active, financeAllowed, displayName | own read; admin same branch edit terbatas; role/branch tidak self-edit; operator provisioning |
| branches/{branchId} | name, active, timezone | same branch read, admin write terbatas |
| branches/{b}/levels/{levelId} | name, rank, active | 4 tingkat awal label sementara, admin write |
| branches/{b}/members/{memberId} | name, memberCode, qrToken, userUid?, levelId, active, joinedAt | staff appropriate, own read; QR opaque, tidak memuat PII |
| branches/{b}/sessions/{sessionId} | title, startsAt, endsAt, location, state, targetLevelIds, trainerUid | jadwal branch, staff edit online |
| branches/{b}/sessions/{s}/participants/{memberId} | memberId, userUid, levelSnapshot | roster snapshot immutable saat open; akses staff/own |
| branches/{b}/sessions/{s}/attendance/{memberId} | memberId, userUid, status, scannedBy, scannedAtLocal, receivedAt, version | ID deterministik, create only untuk scan; koreksi online terotorisasi |
| branches/{b}/attendanceCorrections/{correctionId} | sessionId, memberId, before, after, reason, actor, at | append-only, atomic dengan koreksi; akses staff/own terkait |
| branches/{b}/materials/{materialId} | title, category, summary, youtubeId?, status, order | staff read/write; jangan expose draft pada santri |
| branches/{b}/levels/{levelId}/publishedMaterials/{materialId} | title, summary, videoId, order, category | projection publikasi, santri hanya level sendiri; update batch |
| branches/{b}/assessments/{assessmentId} | memberId, userUid, trainerUid, competencyId/label, rubric, score/status, note, assessedAt | staff/own read; index memberId/date |
| branches/{b}/levelHistories/{id} | memberId, userUid, fromLevel, toLevel, reason, actor, at | append-only; perubahan level online atomic |
| branches/{b}/feePeriods/{period} | amountIdr, dueAt, state | admin/finance write, member read relevan |
| branches/{b}/invoices/{period_memberId} | memberId, userUid, period, amountIdr, paidIdr, status | admin/finance; own read; perubahan ledger atomic |
| branches/{b}/paymentEvents/{opId} | invoiceId, memberId, userUid, kind, amountIdr, originalEventId?, actor, at, method | create-only; receipt/reversal, rules integrity |
| branches/{b}/announcements/{id} | title, body, publishedAt, status | staff, read published only |
| branches/{b}/auditEvents/{id} | actorUid, action, entityType, entityId, changedFields, at | append-only untuk perubahan kritis; akses admin |
| config/app | schemaVersion, minSupportedVersion | non-sensitive config; read authenticated; operator update |

Relasi konseptual: branch 1:N users/levels/members/sessions; level 1:N members; session N:M member via participants dan attendance; member 1:N assessment/history/invoice; invoice 1:N paymentEvents. users.memberId dan members.userUid harus 1:1 untuk santri melalui provisioning terpercaya.
Index rencana: sessions state+startsAt; members active+levelId+name; assessment userUid+assessedAt; invoice userUid+period; paymentEvents invoiceId+at; announcement status+publishedAt; collection group attendance userUid dan range bila rule mendukung, atau query per sesi. Hanya aktifkan indeks yang dipakai (uji emulator dan staging; emulator tidak memvalidasi semua kebutuhan index produksi).

## 4. Auth dan security
Email/password di Firebase Auth; pertama online. Pada perangkat terpercaya, auth local persistence + cache Firestore. PIN lokal opsional sebagai penghalang tampilan, bukan enkripsi atau autentikasi server. Hindari password plaintext. Perangkat bersama tidak menyalakan persistent cache; logout bersihkan cache akun yang bersangkutan setelah pending diproses dan warning. Tidak boleh switch account ketika antrean masih ada tanpa resolusi.
Provisioning V1: PO/operator menginisialisasi 1 admin dan akun lain melalui Firebase Console atau script admin lokal terpercaya nanti; operator merekam users/{uid} dan linking member dalam proses tervalidasi. Tidak membagikan service account ke client. Admin UI mengaktifkan/nonaktifkan profil aplikasi, bukan membuat password atau arbitrary Auth users. Reset email melalui Auth online. No public signup; akun tanpa profil aktif gagal akses. Admin tidak menaikkan hak sendiri, tidak mengubah ranting sendiri, dan role admin baru melalui operator. Penonaktifan Auth juga lewat operator bila diperlukan.
Rules deny all by default; helper auth + active user + branch match, role dan finance flag, ownership, published/level match. Query harus memiliki constraint yang sesuai (rules bukan filter). Validate allowed fields, types/ranges, server audit timestamp dan UID, immutable IDs dan relationship, status transitions dan versi; tolak field injection. Data yang hanya boleh staff lihat harus dipisah dari dokumen yang readable oleh santri; jangan bergantung field masking. Dua operasi terkait diverifikasi dengan getAfter pada atomic batch/transaction bila relevan. Security rules bukan log tamper-proof; operator privileged memiliki akses dan harus diaudit prosedural.
QR bukan autentikasi; token unik random minimal 128-bit, pelatih mengonfirmasi pemilik secara fisik. Hindari PII pada query string/log/analytics. CSP/escape data user; embed hanya host YouTube yang diizinkan dan ID sah. Penggunaan unlisted membutuhkan izin isi dan tidak menjamin privat. Jangan cache video YouTube.
Cache lama tidak bisa ditarik kembali secara remote ketika offline; role sensitif dan konfigurasi hanya online. Tampilan menunjukkan terakhir diverifikasi; batasi sesi offline staf menjadi usulan 7 hari sejak verifikasi online, reauth setelah itu. Uji akses negatif sebelum deploy. Perangkat hilang: PO menonaktifkan users/profile dan Auth, cabut sesi melalui operator, beri pemberitahuan agar device dibersihkan; server menolak write baru.

## 5. Offline & konflik
Firestore web persistentLocalCache (multi-tab manager jika diperlukan) untuk dokumen; service worker precache app shell dan lazy chunks penting; IndexedDB terpisah hanya untuk outbox intent absensi/draft yang membutuhkan resolusi eksplisit. Jangan menumpuk salinan penuh database. Namespace UID+branch; sanitize saat logout. Storage persistence request bila tersedia; tidak dijamin.
- Persiapan online: auth/role verified, cache roster, sesi sudah dibuka online dan snapshot peserta, level, materi teks, scanner chunk; indikator siap offline hanya jika semua resource minimum ada. Data fresh vs cached dibedakan.
- Scan: validate token pada roster cache, buat intent durable berisi sessionId/memberId, staff UID, createdLocalAt, operationId; cek key deterministik lokal; UI segera pending. Simpan lokal sebelum memberi feedback. Ketika app aktif dan server reachable, drain queue serial/bounded, create attendance dengan deterministic doc id. Server rules hanya create untuk scan dan memastikan sesi open/roster cocok. Tidak overwrite record existing; jika create ditolak karena sudah ada, baca server saat online dan tandai duplikat setelah verifikasi. Tolak/simpan konflik untuk review jika status berbeda, sesi closed, roster berubah/role ditolak. Intent dikeluarkan hanya setelah ack atau resolusi eksplisit. Koneksi browser bukan bukti server reachable.
- Sinkronisasi: gunakan metadata fromCache/hasPendingWrites jika memakai SDK cache; jangan otomatis submit outbox dua kali melalui dua jalur. Retry exponential backoff dan jitter untuk transient error, hindari retry permission/invalid tanpa resolusi. Single writer per tab/session via lock atau leader fallback; deterministic ID tetap menjaga duplikasi lintas perangkat.
- Finalisasi sesi online setelah semua petugas menyatakan selesai sync; buat alfa untuk roster tanpa hadir/izin/sakit menggunakan operasi bounded dan idempotent, pastikan semua roster terisi sebelum closed. Scan terlambat pada sesi closed masuk review, admin dapat koreksi dengan alasan. Jangan hilangkan intent.
- Perubahan master, koreksi, penilaian final, akun, level dan transaksi finance online menggunakan version check/transaction. Konflik memunculkan data terbaru dan pilihan review, bukan silent last-write-wins. Firestore transactions tidak berfungsi offline. Pembayaran draft lokal tidak berarti lunas; dukung transaksi idempotent, period invoice deterministic, opId stabil. Rules wajib enforce perubahan invoice sesuai event, reversal tidak melebihi saldo, event immutable; jika tidak dapat dibuktikan aman dengan rules, blokir modul finance sampai desain diperbaiki.
- Update SW: aset hashed version, cache app shell saja; tunggu outbox terselesaikan/aman, tampilkan update, reload melalui konfirmasi. Schema lokal versioned migration non-destructive; old clients ditangani compatibility window. Tidak overwrite pending bila storage penuh.

## 6. Biaya, backup dan operasi
Target Spark tanpa kartu/billing: Firestore 1 GiB, 50.000 reads/hari, 20.000 writes/hari, 20.000 deletes/hari, transfer keluar 10 GiB/bulan; Hosting 10 GB storage/10 GB transfer bulanan. Verifikasi ulang sebelum deploy, kuota dapat berubah. 36 akun x 100 reads = 3.600/hari; x 30 writes = 1.080/hari (simulasi, tidak termasuk listener/reconnect/rules/index). Monitor actual; alert internal manual bila >70% kuota, paginasi, query terarah, unsubscribe, cache dan lazy load. Spark tidak menjamin unlimited; layanan bisa dibatasi. Jangan upgrade ke Blaze tanpa PO. Cloud Storage dan managed backup/restore berbayar tidak digunakan.
Backup manual terstruktur menggunakan operator tepercaya melalui akses Firebase sah, schemaVersion + manifest collection counts dan waktu + checksum. Ekspor JSON encrypted dengan alat lokal yang disetujui; rahasia terpisah; simpan pada media/folder privat PO, bukan hosting/Git/YouTube. Jadwal usulan mingguan dan sebelum perubahan besar. CSV laporan bukan backup. Restore dry-run emulator, validasi ID/ref/checksum, simpan backup sebelum restore, persetujuan PO, operator melakukan import deterministik tanpa menghapus data lain; verifikasi jumlah dan login. Auth account recovery terpisah; data Auth/password tidak dicadangkan lewat export client.
Deploy hosting setelah build + rules/index tes; staging emulator, kemudian pilot; tag release dan rollback Hosting ke versi sebelumnya; aturan/schema kompatibel backward. Rollback hosting tidak rollback data. Firebase project dan akses milik PO. Monitor error lokal tanpa mengirim PII; catat versi, browser dan kode error saja.

## 7. Referensi teknis resmi
- https://firebase.google.com/docs/firestore/manage-data/enable-offline
- https://firebase.google.com/docs/firestore/manage-data/transactions
- https://firebase.google.com/docs/firestore/security/rules-query
- https://firebase.google.com/docs/firestore/security/rules-conditions
- https://firebase.google.com/docs/firestore/pricing
- https://firebase.google.com/docs/auth/web/auth-state-persistence
- https://firebase.google.com/docs/hosting/usage-quotas-pricing
- https://firebase.google.com/docs/storage/faqs-storage-changes-announced-sept-2024
- https://web.dev/learn/pwa/update/
- https://developers.google.com/youtube/iframe_api_reference
- https://developers.google.com/youtube/terms/developer-policies
