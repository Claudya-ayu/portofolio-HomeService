# Skrip Demo (4 menit) - HomeService

Server: `php artisan serve`, basis data berisi seeder. Akun: customer@gmail.com / password. Cadangan: tangkapan layar di `03-evidence/run-2-v2/screenshots/`.

| Langkah | Aksi | Hasil diharapkan | Cadangan |
|---|---|---|---|
| 1. Alur normal | Login → pilih "AC Regular Cleaning" → Tambah ke Keranjang → Lanjut ke Booking → isi form valid → kirim | Pesan sukses, kode booking BK..., status "Menunggu Konfirmasi", jadwal, alamat, total tampil | `v2_uat01_detail_booking.png` |
| 2. Skenario negatif | Pada form booking, kosongkan tanggal dan isi alamat "abc" (nonaktifkan validasi browser) | Pesan kesalahan validasi tampil dan tidak ada booking tersimpan | `v2_usa02_validasi_form.png` |
| 3. Pemulihan dari gangguan | Buka halaman detail booking → klik Batalkan → konfirmasi | Status berubah "Dibatalkan"; booking milik pelanggan lain tidak bisa dibuka (404) | `v2_uat02_setelah_batal.png`, `v2_uat03_booking_orang_lain.png` |
| 4. Perbandingan | Tunjukkan v1 (tag v1.0.0): halaman detail minimal dan tanpa tombol Batalkan | Menunjukkan defect D-04, D-05, D-06 dan perbaikannya | `v1_uat01_detail_booking.png` |

Rencana cadangan: bila server gagal, putar video/tampilan screenshot cadangan dan tampilkan `KPI_Dashboard_HomeServe_v2.0.xlsx`.
