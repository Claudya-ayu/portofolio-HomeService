# Portofolio Testing HomeServe (Kelompok 7)

Aplikasi: **HomeServe / Home Service**, Job Service Telanai, Kota Jambi (Laravel 10).
Mata kuliah: Testing dan Implementasi Sistem (SIF66026), UIN Sulthan Thaha Saifuddin Jambi. Dosen: Fatima Felawati, S.Kom., M.Kom.

## Anggota dan peran
| Nama | NIM | Peran |
|---|---|---|
| Claudya Ayu Lestari | 701240047 | Test Lead |
| Ummi Nadia | 701240051 | Quality Analyst |
| Zhabita Adia Nopitri | 701240055 | Integration/System Tester |
| Aqilla Taslamiyah Zahra | 701240061 | Implementation/Documentation Lead |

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
