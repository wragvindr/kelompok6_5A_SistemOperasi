# Portofolio Praktikum Sistem Operasi

## Identitas

- Nama: Audira Syifa Amalia Rasyid
- NIM: 2510512011
- Kelompok: 6 (Kelas A)
- Judul proyek: Rancangan dan Implementasi Sistem Otomasi Backup Data Linux Berbasis Checksum dan Pembatasan Akses Docker
- Pilihan proyek: 5A Otomasi Backup dan Pemulihan Data
- Peran: Anggota 2, Pembuatan Arsip dan Kompresi Data

## Asal Proyek

Proyek ini dikerjakan secara berkelompok. Repository ini adalah *fork* dari repository utama kelompok:
https://github.com/SO-Kelompok6/kelompok6_5A_SistemOperasi

| Nama | NIM | Komponen |
| --- | --- | --- |
| Dimah Alika Cahyani | 2510512014 | Validasi sumber dan parameter |
| Audira Syifa Amalia Rasyid | 2510512011 | Pembuatan arsip dan kompresi data |
| Lucky Ardillah | 2510512029 | Pemulihan data (restore) dan verifikasi |
| Dinda Azzahra | 2510512035 | Pembatasan akses Docker dan penguncian (locking) |
| Alya Dyah Sari | 2510512036 | Verifikasi integritas data dan checksum |

Proyek ini bukan karya pribadi sepenuhnya. Bagian yang saya kerjakan dijelaskan di bawah.

## Kontribusi Pribadi

**Skrip**

- `scripts/backup.sh`: memanggil `validasi.sh` sebagai gerbang pra-backup, membuat arsip terkompresi `.tar.gz` berpenamaan *timestamp* (`YYYY-MM-DD_HHMMSS`), memverifikasi keterbacaan struktur arsip menggunakan `tar -tzf`, menghapus arsip parsial secara otomatis bila terjadi kegagalan, serta mengunci hak akses berkas arsip ke mode `640` (`-rw-r-----`).

**Pengujian**

- Skenario Uji 2 (KU-2.1 sampai KU-2.4): uji positif pembuatan arsip dan hak akses `640`, uji kesesuaian hasil ekstraksi (`diff -r`), uji negatif direktori tujuan *read-only* (`chmod 555`), serta uji negatif kegagalan baca berkas sumber (`chmod 000`), beserta bukti log (`evidence/KasusUji2.log`) dan tangkapan layar.

**Dokumentasi (laporan)**

- Bagian 3.2, 4.2, dan 5.2, serta kontribusi analisis dan evaluasi pada Bab 7 (bagian Anggota 2).

## Bukti Kontribusi

| Pekerjaan | Tautan |
| --- | --- |
| `scripts/backup.sh` | https://github.com/SO-Kelompok6/kelompok6_5A_SistemOperasi/commit/bf44cee |
| Bukti pengujian (`evidence/KasusUji2.log`) | https://github.com/SO-Kelompok6/kelompok6_5A_SistemOperasi/commit/bf44cee |
| Commit akhir repository pribadi | https://github.com/wragvindr/kelompok6_5A_SistemOperasi |

## Skenario Individu: Pembuatan Arsip dan Kompresi Data

**Tujuan.** Membuktikan bahwa `backup.sh` mampu mengarsipkan dan memampatkan direktori sumber secara aman dengan penamaan berbasis *timestamp* dan hak akses `640`, serta menolak proses atau menghapus arsip parsial dengan *exit status* yang sesuai saat terjadi kesalahan izin akses.

**Kondisi awal.** Dijalankan sebagai pengguna biasa `audi` dari direktori `~/kelompok6_5A_SistemOperasi/scripts`. Direktori sumber `~/data_uji_anggota2` berisi berkas uji, direktori tujuan `../dataBackup` memiliki izin tulis penuh, direktori `../readonly` diatur bermode `555` (`dr-xr-xr-x`), dan direktori `~/uji_tar` berisi berkas `rahasia.txt` bermode `000` untuk menguji kegagalan internal `tar`.

| ID | Perintah | Diharapkan | Aktual | Status |
| --- | --- | --- | --- | --- |
| KU-2.1 | `./backup.sh ~/data_uji_anggota2 ../dataBackup` | exit 0, arsip `.tar.gz` terbentuk dan izin `640` (`-rw-r-----`) | exit 0, arsip terbentuk dengan izin `-rw-r-----` | Lulus |
| KU-2.2 | `tar -xzf` arsip hasil KU-2.1 ke `/tmp/cek_ekstrak` lalu `diff -r` | exit 0, isi hasil ekstraksi identik dengan sumber | exit 0, tidak ada perbedaan isi | Lulus |
| KU-2.3 | `./backup.sh ~/data_uji_anggota2 ../readonly` | exit 3, ditolak pada tahap validasi *read-only*, tanpa arsip | exit 3, pesan `[ERROR]` ditampilkan dan folder tetap kosong | Lulus |
| KU-2.4 | `./backup.sh ~/uji_tar ../dataBackup` | exit 4, `tar` gagal (`Permission denied`), arsip parsial dihapus | exit 4, pesan `[ERROR]` tercatat dan arsip parsial dihapus otomatis | Lulus |

**Verifikasi.** *Exit status* dibaca langsung menggunakan `echo $?` setelah eksekusi skrip, hak akses diperiksa dengan `ls -l ../dataBackup`, keutuhan isi diverifikasi dengan `diff -r`, dan seluruh riwayat eksekusi tercatat di `evidence/KasusUji2.log`.

**Pemulihan.** Pada KU-2.3 proses berhenti di tahap validasi sehingga tidak ada berkas korup tercipta; pemulihan cukup dilakukan dengan mengarahkan tujuan ke direktori berizin tulis (`../dataBackup`) atau mengubah izin direktori dengan `chmod 770`. Pada KU-2.4, skrip otomatis menjalankan `rm -f "$ARSIP"` untuk menghapus arsip parsial yang rusak dan berkas uji dibersihkan setelah pengujian selesai.

## Analisis Konsep Sistem Operasi

- **Manajemen I/O dan kompresi streaming.** Utilitas `tar` membaca berkas sumber secara sekuensial dari sistem berkas `ext4` melalui *buffer cache* kernel, lalu mengalirkannya lewat mekanisme *pipe* ke algoritma kompresi `gzip` level 6 (*default*). Pendekatan *streaming* ini menjaga penggunaan memori fisik (RAM) tetap rendah dan konstan di kisaran 2,8 MB meskipun ukuran direktori sumber bertambah besar.
- **Proteksi sistem berkas POSIX.** Setelah arsip selesai dibuat dan diverifikasi, perintah `chmod 640` mengubah bit izin pada *inode* berkas arsip menjadi `-rw-r-----`. Pemilik berkas (*owner*) memiliki izin baca dan tulis, anggota grup berwenang hanya dapat membaca untuk keperluan verifikasi *checksum* maupun *restore*, sedangkan pengguna lain di luar grup ditolak sepenuhnya oleh kernel.
- **Manajemen proses dan exit status.** Skrip `backup.sh` memanggil `validasi.sh`, `tar`, dan `chmod` sebagai proses anak, lalu meneruskan kode keluaran (`$?`) secara konsisten (`0` untuk sukses, `3` jika validasi izin tulis gagal, `4` jika `tar` gagal, dan `5` jika verifikasi arsip rusak) agar modul lain dalam alur kerja otomatis dapat mengambil keputusan tanpa mengurai teks pesan.
- **Atomisitas parsial pada penanganan kegagalan.** Apabila terjadi galat pembacaan di tengah proses pengarsipan, blok penanganan kesalahan segera menghapus arsip setengah jadi (`rm -f "$ARSIP"`) sehingga tidak meninggalkan berkas korup di direktori tujuan.

Keterbatasan yang saya sadari: pengaturan kepemilikan grup arsip masih bergantung pada *primary group* pengguna yang menjalankan skrip (`audi`) apabila direktori tujuan belum menerapkan bit `setgid` (`chmod g+s`), serta nama arsip bergranulasi detik (`YYYY-MM-DD_HHMMSS`) berpotensi bertabrakan jika dua proses backup dijalankan pada detik yang sama tanpa mekanisme penguncian (*locking*). Perbaikan yang terpikir: menerapkan bit `setgid` pada direktori tujuan backup agar kepemilikan grup arsip otomatis terwarisi ke grup operator backup, serta menjalankan `backup.sh` di bawah perlindungan *file lock* (`flock`) yang dikerjakan Anggota 5.

## Kendala dan Penyelesaian

| Kendala | Penyelesaian |
| --- | --- |
| Salah membaca kode keluar `validasi.sh` ketika direktori tujuan tidak memiliki izin tulis (`chmod 555`) | Menangkap *exit status* `validasi.sh` ke variabel `RC=$?` dan langsung meneruskannya (`exit $RC`) sehingga menghasilkan kode `3` sesuai rancangan |
| Berkas log pengujian di repository sempat tercampur antara `backup.log` dan `KasusUji2.log` | Memisahkan log mentah harian dan menyusun log pengujian terstruktur pada `evidence/KasusUji2.log` agar selaras dengan laporan |
| Konflik *branch* (*merge conflict*) saat menyinkronkan *fork* pribadi dengan pembaruan terbaru di repository utama kelompok | Melakukan penyelarasan ulang *branch* `main` pada *fork* pribadi (`Discard` perubahan lokal yang bertabrakan) lalu menambahkan `portofolio.md` |

## Refleksi

**Yang sudah saya kuasai.** Saya mampu menulis dan menguji skrip Bash untuk pengarsipan serta kompresi data menggunakan `tar` dan `gzip`, mengelola bit perizinan berkas POSIX dengan `chmod`, memanfaatkan *exit status* (`$?`) untuk alur kontrol antar-skrip, serta melakukan pengujian skenario positif dan negatif di lingkungan Linux VirtualBox.

**Yang masih perlu saya pelajari.** Pemanfaatan bit izin lanjutan seperti `setgid` untuk pewarisan grup otomatis pada direktori bersama, mekanisme konkurensi menggunakan `flock` untuk mencegah tabrakan proses pada detik yang sama, serta manajemen cabang (*branch*) dan resolusi konflik Git secara lebih teliti saat berkolaborasi dalam tim.

## Sumber dan Atribusi

Proyek dikerjakan berkelompok. Referensi: dokumentasi GNU `tar` dan `gzip`, halaman manual Linux (`man chmod`, `man tar`, `man bash`), serta buku *Operating System Concepts* (Silberschatz dkk.). Menggunakan bantuan AI untuk membantu menyusun struktur skrip, merapikan dokumentasi laporan, dan menyusun draf portofolio; seluruh perintah, skrip, dan pengujian dijalankan serta diverifikasi secara mandiri di mesin virtual Debian.
