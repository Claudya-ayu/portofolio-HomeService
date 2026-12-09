# Portofolio Testing HomeServe (Kelompok 7)

Aplikasi: **HomeServe / Home Service**, Jo Service Telanai, Kota Jambi (Laravel 10).
Mata kuliah: Testing dan Implementasi Sistem (SIF66026), UIN Sulthan Thaha Saifuddin Jambi. Dosen: Fatima Felawati, S.Kom., M.Kom.

# PORTOFOLIO TESTING KELOMPOK 7
Evaluasi Kualitas dan Kesiapan Go-Live Aplikasi Pemesanan Jasa Cleaning Service (Home Service) Berbasis Web

Repository ini merupakan dokumentasi lengkap kegiatan pengujian (Quality Assurance) dan evaluasi kesiapan implementasi (Go-Live) pada aplikasi Home Service milik Jo Service Telanai, Kota Jambi. Pengujian dilakukan untuk memenuhi Tugas Proyek PjBL mata kuliah Testing dan Implementasi Sistem (SIF66026).

## Identitas Proyek
*   **Nama Proyek:** Evaluasi Kualitas dan Kesiapan Go-Live Aplikasi Home Service (JO SERVICE)
*   **Kelompok:** 7
*   **Koordinator:** Claudya Ayu Lestari
*   **Platform:** Website (Laravel 10)

## Anggota Kelompok
| No | Nama | NIM | Peran |
| :--- | :--- | :--- | :--- |
| 1 | Claudya Ayu Lestari | 701240047 | Project Lead / Coordinator & Developer  |
| 2 | Ummi Nadia | 701240051 | Test Planner / QA & Stakeholder Reviewer |
| 3 | Zhabita Adia Nopitri | 701240055 | Integration / System Tester |
| 4 | Aqilla Taslamiyah Zahra | 701240061 | Documentation & Tester Pendukung |

## Metode Pengujian
*   **Integration Testing (INT):** Menguji antarmuka antar komponen (controller, session, database, middleware) menggunakan *PHPUnit Feature Test*.
*   **System Testing (SYS):** Menguji sistem secara utuh, mencakup fungsionalitas, kinerja (*Performance*), keamanan dasar (*Security*), dan *Usability*.
*   **Acceptance Testing (UAT):** Menguji kesiapan sistem menggunakan format *Diberikan-Ketika-Maka (Given-When-Then)*.
*   **Pendekatan:** *Black-box testing* (Partisi Ekuivalensi, Analisis Nilai Batas, Tabel Keputusan) dan otomatisasi skrip uji.

## Fitur yang Diuji (Scope)
1.  **F1:** Registrasi dan Login (Autentikasi Pelanggan)
2.  **F2:** Katalog Layanan (Kategori, Daftar, dan Detail Layanan)
3.  **F3:** Keranjang (Tambah, Perbaiki, Hapus Layanan)
4.  **F4:** Booking/Checkout (Pengiriman Form Pesanan)
5.  **F5:** Status Pesanan (Detail Pesanan dan Pembatalan)
6.  **F6:** Halaman Informasi & Testimoni (FAQ, Kontak, Testimoni)
7.  **F7:** Profil Pelanggan (Ubah Data & Password)

## Lingkungan Pengujian
*   **Browser:** Google Chrome & Chromium Headless (Otomatisasi)
*   **Sistem Operasi:** Windows
*   **Framework:** Laravel 10 (PHP 8.3.6)
*   **Database:** SQLite (Lingkungan Uji Otomatis) & MySQL/MariaDB (Pengembangan)
*   **Tools:** PHPUnit, Xdebug (Code Coverage), Node.js, Postman/Newman (Opsional)

## Ringkasan Hasil Pengujian (Baseline v1 vs Perbaikan v2)
*   **Total Test Case:** 80 Test Case (27 INT, 50 SYS, 3 UAT)
*   **Pass Rate v1 (Baseline):** 81,3% (65 Lulus / 15 Gagal)
*   **Pass Rate v2 (Setelah Perbaikan):** 97,5% (78 Lulus / 2 Gagal)
*   **Defect Ditemukan:** 11 Defect (9 diperbaiki, 2 dilaporkan terbuka)
*   **Keputusan Go-Live:** **Conditional Go** (v1) menjadi **Go Terbatas / Pilot** (v2).

## Isi Repository
Repository ini berisi seluruh artefak pengujian yang disusun secara sistematis:
*   `01-test-plan/`: Dokumen Project Charter dan Rencana Pengujian.
*   `02-test-case/`: Lembar kerja (Excel) berisi 80 Test Case beserta hasil eksekusinya.
*   `03-evidence/`: Berkas log (JUnit XML), *Code Coverage*, tangkapan layar (screenshot) Error/Defect, dan hasil uji non-fungsional.
*   `04-defect-log/`: Daftar 11 defect (D-01 s.d D-11) beserta status perbaikannya.
*   `05-laporan/`: Laporan Akhir Terintegrasi (PDF).
*   `06-metrik/`: Perhitungan KPI, analisis Pareto, dan *5 Whys*.
*   `07-refleksi/`: Refleksi tim menggunakan siklus Gibbs.

## Tujuan
Mendokumentasikan proses pengujian perangkat lunak secara transparan, mengidentifikasi cacat (defect) pada sistem, membuktikan perbaikan kualitas melalui *Regression Testing*, serta memberikan rekomendasi tertulis berbasis bukti (evidence-based) kepada pemilik aplikasi (klien) mengenai kesiapan sistem untuk diluncurkan.

---
**Kelompok 7 - Testing dan Implementasi Sistem (SIF66026)**
**UIN Sulthan Thaha Saifuddin Jambi | 2026**

## Isi
| Folder | Isi |
|---|---|
| `01-test-plan/` | Test plan dan Project Charter kelompok (EV-21) |
| `02-test-case/` | 80 test case beserta hasil v1 dan v2 (xlsx) |
| `03-evidence/` | Bukti Run-0 (kelompok), Run-1 (v1), Run-2 (v2), evidence index dan traceability |
| `04-defect-log/` | Defect log 11 defect |
| `05-laporan/` | Laporan akhir terintegrasi (docx dan pdf), skrip demo |
| `06-metrik/` | KPI dashboard dan kriteria Go/No-Go (xlsx, berumus) |
| `07-refleksi/` | Draf refleksi Gibbs dan template peer assessment |
| `src/` | Kode aplikasi dengan tag `v1.0.0`, `v1.0.0-tested`, `v2.0.0`, tests, `tools-uji/` |

## Cara menelusuri bukti
1. Baca laporan (`05-laporan`), setiap angka punya ID bukti EV-xx.
2. Cari EV-xx di `03-evidence/EVIDENCE_INDEX_dan_TRACEABILITY.xlsx` untuk lokasi berkas.
3. Untuk defect: `04-defect-log` → hash commit → `git show <hash>` → retest pada `02-test-case`.

## Cara mengulang pengujian
```bash
cd src && composer install && cp .env.example .env && php artisan key:generate
# PHPUnit memakai database uji (jangan database pengembangan, RefreshDatabase menghapus data)
DB_CONNECTION=sqlite DB_DATABASE=:memory: APP_ENV=testing php artisan test tests/Feature/HomeServe
# uji HTTP dan browser (server uji di 127.0.0.1:8001, basis data hasil migrate --seed)
# sekali saja: npm init -y && npm i puppeteer-core @sparticuz/chromium@131 bootstrap@5.3.0 @fortawesome/fontawesome-free@6.4.0
# hasil ditulis ke ./hasil (ubah dengan HASIL_DIR), aset CDN dibaca dari ./node_modules (ubah dengan NM_DIR)
node tools-uji/load.mjs http://127.0.0.1:8001 v1
node tools-uji/security.mjs http://127.0.0.1:8001 v1 <folder-app> "<env>"
node tools-uji/ui.mjs http://127.0.0.1:8001 v1 <folder-app> <berkas-sqlite>
```
Pindah versi: `git checkout v1.0.0-tested` (baseline + test) atau `git checkout v2.0.0` (setelah perbaikan).

## Catatan keterbukaan
- Run-1/Run-2 dijalankan pada snapshot kode (modul pelanggan lengkap); modul admin hanya bukti Run-0.
- Lingkungan uji SQLite; verifikasi MySQL belum dilakukan.
- Defect terbuka: D-09 (Sedang), D-11 (Rendah). Peer review antar kelompok belum dilakukan.
- Commit pada repository ini memakai identitas umum kelompok.
- Alat bantu AI (Claude) dipakai untuk menulis skrip uji, mengeksekusi, menghitung metrik, dan menyusun draf laporan.
