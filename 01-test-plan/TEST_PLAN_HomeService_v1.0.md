# Test Plan HomeServe (v1.0)

Mata kuliah Testing dan Implementasi Sistem, Kelompok 7. Dokumen ini ringkasan rencana yang dijalankan pada Run-1 dan Run-2.

## 1. Tujuan dan objek
Menilai apakah HomeService (Jo Service Telanai, Kota Jambi) layak diluncurkan (Go / Conditional Go / No-Go) berdasarkan bukti uji pada tiga level: integration, system, acceptance.

## 2. Scope
- **In scope:** registrasi, login/logout dan hak akses, katalog layanan, keranjang, booking, riwayat/status/pembatalan pesanan, testimoni, kontak, profil, kinerja, keamanan dasar, usability.
- **Out of scope:** pembayaran daring (tidak ada pada sistem), uji beban skala besar, penetration test mendalam, aplikasi seluler, modul admin pada Run-1/Run-2 (hanya bukti Run-0).

## 3. Strategi
Black-box. Teknik: partisi ekuivalensi, analisis nilai batas, tabel keputusan, transisi status, Given-When-Then. Prioritas: alur utama (login → katalog → keranjang → booking → status) lebih dulu.

## 4. Peran
| Peran | Nama |
|---|---|
| Test Lead | Claudya Ayu Lestari |
| Integration/System Tester | Zhabita Adia Nopitri |
| Quality Analyst | Ummi Nadia |
| Implementation/Documentation Lead | Aqilla Taslamiyah Zahra |

## 5. Lingkungan dan data
PHP 8.3, Laravel 10.49, PHPUnit 10, SQLite (uji), Chromium headless. Data: seeder (1 admin, 7 pelanggan, 6 kategori, 17 layanan) + 1 layanan nonaktif untuk uji negatif.

## 6. Kriteria
- Lulus: hasil aktual sama dengan yang diharapkan. Gagal: berbeda atau terjadi error 5xx.
- Severity: Kritis (alur bisnis terhenti), Tinggi (fitur utama tidak berfungsi, ada jalan keluar), Sedang (hasil salah/validasi lemah/data tidak lengkap), Rendah (tampilan/konsistensi/kebijakan).
- Go/No-Go: No-Go jika ada defect Kritis/Tinggi terbuka; Go jika K1–K8 terpenuhi; selain itu Conditional Go (lihat laporan Bagian 3.2).

## 7. Jadwal (mengikuti titik kontrol)
CP-1 (P9) uji bertingkat dan defect log v1 → CP-2 (P11) quality checklist dan readiness → CP-3 (P12) KPI dan rekomendasi → CP-4 (P13) regression v2 → Final (P14) laporan.

## 8. Evidence
Seluruh keluaran mentah disimpan di `03-evidence/` dan diindeks pada `EVIDENCE_INDEX_dan_TRACEABILITY.xlsx`.
