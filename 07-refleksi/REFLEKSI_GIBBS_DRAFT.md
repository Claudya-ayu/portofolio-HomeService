# Refleksi Tim (Siklus Gibbs) - DRAF UNTUK DILENGKAPI TIM

1. **Description (fakta):** Tim menguji HomeService pada tiga level dengan 80 test case. Versi 1 lulus 65 dari 80 (81,3%) dan menemukan 11 defect; versi 2 lulus 78 dari 80 (97,5%) setelah 9 defect diperbaiki dan 2 sengaja dibiarkan terbuka. Keputusan: v1 Conditional Go, v2 Go terbatas (pilot). Kelompok kami melaksanakan kegiatan pengujian terhadap website HomeService yang merupakan platform pemesanan layanan jasa rumah tangga. Pengujian dilakukan melalui tiga level, yaitu Integration Testing, System Testing, dan Acceptance Testing dengan pendekatan Black Box Testing dan white box testing.

Pada pengujian versi pertama (Run-1), tim menjalankan sebanyak 80 test case. Hasilnya menunjukkan bahwa 65 test case berhasil dan 15 test case gagal, dengan tingkat keberhasilan sebesar 81,3%. Dari proses tersebut, ditemukan 11 defect yang perlu dianalisis dan ditindaklanjuti.

Setelah dilakukan perbaikan terhadap aplikasi, tim melaksanakan pengujian ulang pada versi kedua (Run-2). Hasilnya meningkat menjadi 78 dari 80 test case berhasil, atau sebesar 97,5%. Sebanyak 9 defect telah diperbaiki, sedangkan 2 defect lainnya masih dibiarkan terbuka dan dicatat sebagai hal yang perlu diperhatikan.

Berdasarkan hasil pengujian tersebut, versi pertama memperoleh keputusan Conditional Go, sedangkan versi kedua memperoleh keputusan Go terbatas untuk pelaksanaan pilot pada modul pelanggan dengan tetap memperhatikan rencana rollback.

2. **Feelings:** Selama proses pengujian website HomeServe, anggota kelompok merasakan berbagai pengalaman. Pada awal pengujian, tim merasa cukup tertantang ketika menemukan banyak test case yang belum berhasil dijalankan sesuai harapan. Temuan tersebut membuat tim menyadari bahwa masih terdapat beberapa kekurangan pada fitur dan alur penggunaan aplikasi.

Ketika proses perbaikan dilakukan, tim mulai memahami bahwa setiap defect membutuhkan pemeriksaan yang teliti agar penyebab masalah dapat diketahui. Setelah beberapa perbaikan berhasil dan hasil pengujian meningkat pada Run-2, tim merasa lebih percaya diri dan senang karena usaha yang dilakukan memberikan hasil yang lebih baik.

Namun, tim juga menyadari bahwa masih terdapat dua defect yang belum diselesaikan. Hal tersebut menjadi pengingat bahwa keberhasilan pengujian tidak hanya dilihat dari tingginya persentase kelulusan, tetapi juga dari keterbukaan dalam melaporkan kekurangan aplikasi.

3. **Evaluation:** Berhasil: test otomatis dapat diulang, rantai defect-commit-retest utuh. Kurang: peer review belum dilakukan, modul admin belum diuji ulang, uji hanya pada SQLite. Berdasarkan kegiatan yang telah dilakukan, terdapat beberapa hal positif dan hal yang masih perlu diperbaiki.

Hal-hal yang berhasil:
1.Tim berhasil melaksanakan pengujian pada tiga level menggunakan pendekatan Black Box Testing.
2.Penggunaan test case membantu proses pengujian menjadi lebih terarah dan sistematis.
3.Pengujian otomatis dapat dijalankan kembali sehingga memudahkan proses pemeriksaan setelah perbaikan.
4.Tim berhasil melakukan pencatatan defect dan menghubungkan temuan dengan proses perbaikan serta pengujian ulang.
5.Hasil pengujian meningkat dari 81,3% pada Run-1 menjadi 97,5% pada Run-2.

Hal-hal yang masih menjadi kekurangan:
1.Peer review terhadap hasil pengujian belum dilaksanakan secara optimal.
2.Modul admin belum diuji ulang pada Run-1 dan Run-2 karena tidak tersedia pada snapshot pengujian tersebut.
3.Pengujian masih menggunakan database SQLite sehingga belum sepenuhnya menggambarkan kondisi penggunaan database MySQL.
4.Masih terdapat dua defect terbuka yang perlu diperhatikan sebelum aplikasi dikembangkan lebih lanjut.
5.Pengujian beban dan evaluasi penggunaan nyata masih memiliki keterbatasan.

4. **Analysis:** *(tim mengisi: mengapa aturan data tidak konsisten antarfitur dan mengapa tombol batal terlewat; lihat 5 Whys pada laporan Bagian 4.5)*

Berdasarkan hasil pengujian, tim memahami bahwa munculnya defect pada website HomeService dapat dipengaruhi oleh beberapa hal, seperti penerapan validasi data, pemeriksaan alur penggunaan, dan pengujian terhadap berbagai kondisi masukan.

Ketidakkonsistenan aturan validasi antarfitur menunjukkan bahwa setiap fitur perlu diperiksa berdasarkan kebutuhan dan aturan data yang sama. Apabila validasi hanya diperiksa pada satu bagian aplikasi, kemungkinan masalah pada bagian lainnya dapat terlewat.

Selain itu, adanya masalah pada alur pembatalan booking menunjukkan pentingnya menguji setiap tindakan yang dapat dilakukan pengguna, bukan hanya alur utama seperti melakukan pemesanan. Pengujian perlu mencakup kondisi ketika pengguna ingin mengubah atau membatalkan pesanan.

Tim juga menyadari bahwa keterbatasan pengujian modul admin dan penggunaan database SQLite perlu menjadi perhatian. Hasil pengujian pada lingkungan lokal belum tentu sepenuhnya mewakili kondisi aplikasi ketika diterapkan pada lingkungan sebenarnya.

Dari proses ini, tim memahami bahwa kualitas aplikasi tidak hanya ditentukan oleh keberhasilan menjalankan fitur utama, tetapi juga oleh konsistensi validasi, keamanan, kelengkapan alur, dan kesiapan lingkungan implementasi.

5. **Conclusion:** 
Berdasarkan seluruh kegiatan pengujian dan implementasi website HomeService, kelompok kami memperoleh pemahaman bahwa pengujian perangkat lunak merupakan tahapan penting untuk mengetahui apakah aplikasi telah berjalan sesuai kebutuhan pengguna.

Tim belajar bahwa penyusunan test case yang baik dapat membantu menemukan kesalahan secara lebih terarah. Selain itu, pencatatan defect, perbaikan kode, pengujian ulang, dan regression testing merupakan rangkaian kegiatan yang saling berkaitan.

Peningkatan hasil pengujian dari versi pertama ke versi kedua menunjukkan bahwa proses pengujian dan perbaikan memberikan dampak positif terhadap kualitas aplikasi. Meskipun demikian, masih terdapat keterbatasan yang harus diperhatikan sebelum aplikasi digunakan secara lebih luas.

Melalui proyek ini, setiap anggota juga memperoleh pengalaman dalam bekerja sama, membagi tanggung jawab, menyelesaikan masalah, dan mendokumentasikan hasil pekerjaan. Ke depannya, tim perlu meningkatkan komunikasi, ketelitian, dan koordinasi agar proses pengujian dapat berjalan lebih efektif.

6. **Action plan:** 
 


## Peer assessment (diisi tiap anggota untuk tiga rekan)
| Nama dinilai | Kontribusi (1-4) | Ketepatan waktu (1-4) | Kualitas (1-4) | Komunikasi (1-4) | Catatan |
|---|---|---|---|---|---|
