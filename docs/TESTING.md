# Pancer — Quality assurance dan release gate
Versi 1.0 | 26 Desember 2026 | Seluruh tes aplikasi: NOT RUN (belum ada implementasi)

## 1. Strategi
Unit (Vitest): validators, rupiah, periode WIB, attendance key, status, reducers/retry. Integration: Firebase Emulator Auth/Firestore; Rules Unit Testing dengan authenticated contexts untuk role dan branch, transaksi, query dan ACL. Playwright E2E: tiga role, dua browser context terisolasi, reload/network offline, SW update. Kamera asli dan instal PWA membutuhkan UAT fisik; fake media hanya untuk otomatisasi. Production smoke dengan akun pilot fiktif/berizin, tidak memakai data nyata tanpa izin. Tidak menguji data produksi dengan destructive actions.
Target scripts setelah F01: npm run check; npm run lint; npm run test; npm run test:rules; npm run test:e2e; npm run build. Jalankan dalam env emulator, reset fixture antar tes; report actual command/version, exit code, bukti dan known limitations.
Fixture: 1 admin, 4 coach, 31 student fiktif di branch A, branch B tambahan untuk uji isolasi, akun inactive/unlinked, finance coach, 4 level sementara, sesi open/closed/cancelled, invoices dan materi published/draft. Jangan simpan PII asli.

## 2. Daftar test case
N = NOT RUN. Prioritaskan P0 CI dan UAT. Setiap case memiliki hasil yang diharapkan; bukan bukti hasil.
| ID | FR/NFR | Skenario | Hasil yang diharapkan | Status |
|---|---|---|---|---|
| T01 | FR01 | Login online sah, salah password, akun tak terdaftar | valid masuk role; invalid ditolak tanpa bocor akun | N |
| T02 | FR01 | Login pertama offline, reopen sesudah login/cache | pertama tidak; reopen terbatas sesuai policy | N |
| T03 | FR01,13 | Logout/switch dengan pending | warning, sync/resolusi, cache akun lama dibersihkan | N |
| T04 | FR01,12 | Akun nonaktif saat device offline lalu reconnect | cache stale diberi tanda; server menolak write/read baru; tangani pending | N |
| T05 | FR12,NFR05 | Santri self escalation, role injection, request tanpa auth | backend deny | N |
| T06 | FR03 | CRUD member, invalid field, duplicate ID, arsip | valid tersimpan; invalid ditolak; history tetap | N |
| T07 | FR04 | QR digital/cetak, token asing & inactive, deny kamera | valid identitas; invalid ditolak; manual fallback | N |
| T08 | FR05 | Jadwal, open roster, cancelled, edit tertutup | transisi sah, roster immutable, rekap exclude cancelled | N |
| T09 | FR06 | Scan online hadir | tepat satu record server dan ack | N |
| T10 | FR06,13 | Mode pesawat, scan 31, reload/close app | outbox durable, pending count sesuai | N |
| T11 | FR13 | Reconnect/flaky network setelah T10 | 31 valid confirmed; tidak double-submit | N |
| T12 | FR06 | Scan berulang satu HP | satu record, pesan duplicate | N |
| T13 | FR06,13 | Dua pelatih scan santri sama offline lalu sync terbalik | satu record; duplicate/review dengan bukti | N |
| T14 | FR06 | Sesi closed ketika intent pending kembali online | tidak silent loss; conflict review | N |
| T15 | FR06 | Koreksi izin/sakit dengan alasan, final alfa | history audit, total/denominator benar | N |
| T16 | FR07 | Santri level A akses materi level B/draft via SDK | deny; publikasi A read | N |
| T17 | FR07 | Stream YouTube valid, invalid ID, offline | player lazy, invalid ditolak/fallback, offline teks | N |
| T18 | FR08 | Pelatih menilai, santri own read, cross member write/read | own read, forbidden deny, history stabil | N |
| T19 | FR09 | Generate invoice dua kali periode sama | tidak duplikat, nominal snapshot | N |
| T20 | FR09 | Pembayaran, cicilan, retry opId | saldo tepat; satu event per opId | N |
| T21 | FR09 | Dua petugas commit serentak, overpay | transaction retry/deny, invoice tidak corrupt | N |
| T22 | FR09 | Edit/hapus ledger, reversal ganda, ubah saldo tanpa event | rules deny; reversal valid immutable | N |
| T23 | FR09 | Finance tanpa izin, santri baca invoice orang lain | backend deny | N |
| T24 | FR09 | Input offline | draft belum lunas, konfirmasi hanya online | N |
| T25 | FR10 | Publikasi dan filter draft | publikasi tampil; draft hanya staff | N |
| T26 | FR11 | Laporan filter periode, 0 sesi, export | angka benar, role scope, lokal berlabel | N |
| T27 | FR12 | Ubah nama level, arsip level berisi member | nama dinamis, tidak orphan | N |
| T28 | NFR05 | Cross-branch read/write langsung via SDK/query | deny termasuk list dan collection group | N |
| T29 | NFR05 | Field injection, UID palsu, XSS, malformed video URL | data ditolak/escaped, embed whitelist | N |
| T30 | FR13 | Simulasikan permission denied/quota/full storage | tidak sukses palsu, kegagalan jelas dan recoverable | N |
| T31 | FR13 | Update SW saat pending; restart versi baru | data tetap, tidak forced reload; schema kompatibel | N |
| T32 | FR14 | Backup dummy + checksum + restore dry-run | jumlah/ref/checksum cocok; no destructive prod | N |
| T33 | NFR04 | 320/360px, tablet, desktop, keyboard, font zoom | no clipping, label/focus, nyaman, target 44px | N |
| T34 | NFR02 | HP RAM 2–3 GB / terendah aktual, launch dan scan | metrik tercatat; target PRD, fallback berfungsi | N |
| T35 | NFR01,07 | 36 akun synthetic dan 5 client paralel, query count | no unauthorized access; estimasi quota w/ actual logs | N |
| T36 | NFR03 | Cache belum lengkap, browser wipe, offline expiry | tidak mengklaim siap offline; data server recovery ketika online | N |
| T37 | NFR06 | Install PWA dan update via browser, login ulang | ikon/navigasi sesuai, versi baru aktif ketika aman | N |
| T38 | FR02 | Dashboard tiga role, angka cache dan kosong | data scope benar; status cache nyata | N |
| T39 | FR01,NFR05 | Shared device no persistent cache, akun berganti | data privat akun lama tidak tampil | N |
| T40 | NFR05 | Backup export as nonadmin, unprivileged role edits | deny; admin/operator only | N |

## 3. Performance dan kuota
Ukur production build: ukuran initial transfer termasuk shell, font, SDK (exclude video); target ≤2 MB terkompresi, catat cold start di throttled network, cached startup median 5 run ≤2 detik di HP uji, scan decode ke feedback ≤1 detik target. Gunakan JS bundle analyzer, lazy scanner, unsubscribe. Rekam RAM/OS/browser/model yang benar-benar diuji; emulator bukan pengganti HP asli.
Firebase monitor: daily reads/writes/delete, hosting storage/transfer; hitungan simulasi bukan hasil ukur. Target <70% kuota dalam pilot; jika melebihi, optimasikan query/listener. Tidak upgrade billing. Device test minimal 2 fisik, termasuk perangkat terendah yang digunakan pelatih. Cek accessibility contrast dan reduced motion.

## 4. UAT dan checklist rilis
UAT: admin memprovisi akun pilot (operator), membuat level/session, melihat laporan, backup; pelatih persiapan offline, scan QR fisik dan manual, reconnect, review/reconcile; santri login, buka QR offline, lihat jadwal/materi/iuran sendiri. Uji 2 pelatih pada sesi sama. Cek update PWA, offline dan browser unsupported fallback. Catat peserta (tanpa PII di repo), perangkat, hasil, komentar dan persetujuan PO. Gunakan sesi dummy sebelum latihan nyata.
- [ ] Semua FR dalam scope lulus dan bukti linked
- [ ] type check, lint, unit, integration/rules, E2E, production build lulus
- [ ] Tidak ada Critical/High unresolved; Medium/Low diterima PO dengan mitigasi
- [ ] Dua HP fisik dan tiga role UAT; smoke server
- [ ] Offline, duplicate, konflik, update dan data safety diuji
- [ ] Backup restore dry run lulus
- [ ] Rules produksi deny-by-default, indexes siap, project Spark, owner PO
- [ ] Aset/logo/video diizinkan, privacy/retention SOP diterima
- [ ] Changelog dan panduan README diperbarui, rollback plan siap
- [ ] Persetujuan PO untuk rilis

## 5. Bug tracker dan template hasil
Severity: Critical = kehilangan data/akses ilegal/ledger corrupt; High = fitur utama gagal, offline kehilangan data, crash; Medium = fungsi terganggu dengan workaround; Low = kosmetik. Critical/High block release. Jangan menandai fixed sebelum retest.
| Bug ID | Test | Severity | Repro | Status | Fix/retest |
|---|---|---|---|---|---|
| — | — | — | Belum diuji | — | — |
Template run: tanggal; commit/version; environment; command; test IDs; PASS/FAIL/BLOCKED/NOT RUN; counts; log path; device/browser; limitation; bug IDs; retest. Update di dokumen ini setiap milestone, simpan log tanpa PII.
Saat ini hanya validasi dokumentasi, tidak ada hasil pengujian aplikasi.
