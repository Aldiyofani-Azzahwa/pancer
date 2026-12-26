# Pancer — Roadmap dan pusat kontrol proyek
Versi 1.0 | 26 Desember 2026 | Tahap 1: dokumentasi; implementasi belum diizinkan

## 1. Sasaran dan cara membaca
Target intensif 7 hari kerja setelah persetujuan spesifikasi, bukan tenggat yang dijamin. P0 wajib stabil sebelum P1. P1 tetap sasaran V1, dapat dipindah ke V1.1 hanya dengan persetujuan PO bila gate kualitas gagal. Tidak mengorbankan keamanan atau data demi kecepatan. P2 di luar V1. Task status: TODO, DOING, BLOCKED, DONE; DONE membutuhkan bukti sesuai TESTING. Satu ID unik dan satu owner per task; AI mengerjakan, PO menyetujui keputusan bisnis dan setup akun.
Dependency/AC dicatat di bawah. Hari adalah urutan kerja, bukan komitmen tanggal kalender.

| Hari | Fase | Output/gate |
|---|---|---|
| 1 | Planning | 8 dokumen, validasi scope, pilihan palet dan keputusan kritis |
| 2 | Foundation | repo Svelte PWA, emulator, auth, guard, shell, test scripts |
| 3 | Core | anggota, level, QR, jadwal, dashboard |
| 4 | Attendance & Offline | scanner, durable outbox, dedup, koreksi, finalisasi, dua client |
| 5 | Learning & Finance | materi, penilaian, iuran, pengumuman, laporan |
| 6 | QA & optimization | rules, integration, E2E, performa dan backup; release candidate |
| 7 | Release & UAT | deploy berizin, pilot, uji HP fisik, dokumentasi pengguna; rilis jika gate lulus |

## 2. Backlog eksekusi
| ID | P | Task | Dependensi | AC/gate | Status |
|---|---|---|---|---|---|
| D01 | P0 | Inventaris kebutuhan dan nama Pancer | — | 36 akun, 1 ranting, 4 level, logo, anggaran tercatat | DONE |
| D02 | P0 | Delapan dokumen inti | D01 | silang tautan dan scope konsisten | DONE |
| D03 | P0 | Review dan approval PO | D02 | palette, kebijakan kritis, izin mulai coding | BLOCKED |
| F01 | P0 | Init repo, Svelte TS Vite, lockfile, scripts, emulator | D03 | npm check/lint/unit/build dapat dijalankan | TODO |
| F02 | P0 | UI shell + tokens, route/role skeleton | F01,D03 | layout 3 role responsif, aksesibilitas | TODO |
| F03 | P0 | Auth, provisioning demo, rules deny-by-default | F01 | FR01, FR12; role isolation | TODO |
| F04 | P0 | SW shell/cache, PWA manifest, trusted-device flow | F01,F03 | buka kembali offline, cache aman | TODO |
| C01 | P0 | Anggota, level, arsip, QR | F03 | FR03,04,12 | TODO |
| C02 | P0 | Jadwal/sesi/roster snapshot | C01 | FR05 | TODO |
| C03 | P0 | Dashboard admin/pelatih/santri | C01,C02 | FR02 | TODO |
| A01 | P0 | Scanner QR + manual, validasi roster | C02,F04 | FR04,06; invalid/duplicate/permission fallback | TODO |
| A02 | P0 | Durable outbox, reconcile, ack, conflict queue | A01 | FR13; restart/offline/reconnect/2 client | TODO |
| A03 | P0 | Rekap, koreksi, finalisasi sesi | A02 | FR06; alfa/late scan review | TODO |
| L01 | P0 | Materi teks, publikasi level, YouTube lazy embed | C01,F03 | FR07; rule level dan offline fallback | TODO |
| L02 | P1 | Penilaian dan riwayat tingkat | C01,L01 | FR08 | TODO |
| L03 | P1 | Tagihan, ledger, reversal, izin finance | C01,F03 | FR09; online atomic/negative rules | TODO |
| L04 | P1 | Pengumuman | F03 | FR10 | TODO |
| L05 | P1 | Laporan dan export CSV/print PDF | A03,L03 | FR11; scope/pending | TODO |
| Q01 | P0 | Backup+restore dry run | C01,A03,L01 | FR14 | TODO |
| Q02 | P0 | Uji keamanan lengkap dan concurrent writes | F03,A03,L01,L02,L03 | semua critical rules negatif | TODO |
| Q03 | P0 | E2E 3 role dan lifecycle PWA | Q02,L04,L05 | semua FR lulus | TODO |
| Q04 | P0 | Optimasi bundle, quota, perangkat rendah | Q03 | NFR; laporan metrik | TODO |
| R01 | P0 | Firebase produksi milik PO Spark + rules + indexes | Q02,Q04 | izin, tanpa billing, checklist deployment | TODO |
| R02 | P0 | Pilot dan UAT | R01 | minimal 2 HP fisik, 1 admin + 1 pelatih + 1 santri | TODO |
| R03 | P0 | Perbaikan, rollback readiness, tag dan guide | R02,Q01 | release gate TESTING, persetujuan PO | TODO |

P2 backlog: multi-ranting penuh, push, inventaris, prestasi, AI pose estimation, storage media privat/offline, payment gateway. Jangan dikerjakan tanpa perubahan scope disetujui.

## 3. Keputusan terbuka
| ID | Keputusan | Default desain | Kapan wajib |
|---|---|---|---|
| DEC01 | Palet Pancer A/B/C/D | A Ivory & Sage usulan | sebelum UI final |
| DEC02 | 4 nama sabuk dan aturan naik | Level 1–4 sementara | sebelum data produksi |
| DEC03 | Nama ranting, jadwal, lokasi, daftar akun | data sintetis | sebelum onboarding |
| DEC04 | Aturan hadir/izin/sakit, koreksi, sesi final | BR02/03 | sebelum UAT |
| DEC05 | Nominal/iuran, cicilan, jatuh tempo, petugas finance | nominal kosong, draft only | sebelum finance riil |
| DEC06 | Hak/izin logo, video, data pribadi dan retensi | logo referensi, synthetic only | sebelum publikasi |
| DEC07 | HP/browser terendah dan akun Firebase/Git milik PO | Chrome modern, 2–3 GB target | sebelum deploy |
| DEC08 | Aplikasi offline staf maksimum dan aturan device shared | 7 hari usulan | sebelum UAT |

## 4. Jadwal pengujian dan gerbang
Per task: unit + relevant rule test + build. Per fase: integration/smoke E2E dan review. Pilot: tiga role, dua perangkat fisik, satu latihan offline sungguhan atau sesi dummy terkontrol. Rilis: tidak ada Critical/High, bukti hasil nyata, semua P0/P1 V1 lulus atau scope resmi direvisi, Spark, backup restorability, UAT. Lihat TESTING.

## 5. Catatan handoff
26 Desember 2026: baseline 8 dokumen dibuat. Nama Pancer dipilih; logo resmi diberikan; emas tetap brand, tema terang, empat opsi warna belum disahkan. Belum ada source code, Git init, proyek Firebase, deployment atau uji aplikasi. Progress development 0%. D01 dan D02 selesai, D03 menunggu keputusan dan persetujuan.
Tugas pertama sesi berikutnya: baca AGENTS dan PRD, konfirmasi D03/DEC01, lalu mulai F01 hanya setelah izin eksplisit. Gunakan data dummy, jangan akses akun nyata. Jangan mengulang pembuatan dokumen. Catat setiap sesi: tanggal, task ID, perubahan, command & hasil, risiko, decision, task berikutnya. Catatan versi pada CHANGELOG.

## 6. Prompt singkat per fase
Fase dokumentasi: "Review PRD, arsitektur, desain, roadmap dan testing. Selesaikan konflik tanpa coding."
Foundation: "Baca AGENTS dan kerjakan F01–F04 berurutan sesuai dependency. Emulator dulu. Uji dan update roadmap."
Core: "Kerjakan C01–C03 serta A01–A03 sesuai AC; jangan melewati rule tests atau outbox."
Learning: "Kerjakan L01–L05. Jangan finalisasi finance tanpa rule integrity yang terbukti; catat keputusan."
QA: "Kerjakan Q01–Q04, audit Critical/High, perbaiki dan retest. Laporkan bukti, bukan klaim."
Release: "Periksa R01–R03. Jangan deploy tanpa izin dan project Spark milik PO. Lakukan UAT dan release gate."

Perkiraan 7 hari bersifat target; jika akun, keputusan, kompatibilitas atau bug memblokir, pertahankan status BLOCKED dan rekomendasikan langkah cepat yang aman.
