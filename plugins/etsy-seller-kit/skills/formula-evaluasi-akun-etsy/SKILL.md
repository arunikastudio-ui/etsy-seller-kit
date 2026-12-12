---
name: formula-evaluasi-akun-etsy
description: "Gunakan saat seller Etsy ingin membuat atau memperbarui halaman Evaluasi akun Etsy pribadinya: review akun dari screenshot Shop Manager, laporan evaluasi, tab SEO (judul, tag, alt text), tab CSing, dan metode evaluasi. Pemicu: \"evaluasi akun etsy\", \"review akun etsy\", \"buat halaman evaluasi\", \"update halaman evaluasi\"."
---

# Formula Evaluasi Akun Etsy

Skill ini membuat halaman **Evaluasi akun Etsy** di akun Claude milik pengguna sendiri. Halamannya privat dan berisi:

- **Review akun:** pengguna mengunggah screenshot Shop Manager, Claude membaca angkanya, lalu pengguna mengisi Payment account secara manual.
- **Laporan:** aturan evaluasi diterapkan ke data itu. Hasilnya status per area, 3 temuan terpenting, kandidat perbaikan SEO, dan kalender aksi.
- **SEO:** membuat judul, tag, dan alt text dari keterangan produk, memakai skill formula-judul-etsy, formula-tag-etsy, dan formula-alt-text-etsy versi terbaru di plugin ini.
- **CSing:** membalas chat client memakai skill formula-cs-etsy.
- **Metode:** penjelasan cara berpikir evaluasi dan metode SEO.

Setiap pengguna membuat halamannya sendiri. Jangan membagikan link halaman milik orang lain, karena data yang diunggah tersimpan di browser pemilik halaman.

Ajak bicara pengguna dalam bahasanya (biasanya Indonesia).

## Langkah 1: Cari kurs hari ini

Cari kurs 1 USD ke Rupiah hari ini dengan pencarian web. Ambil angka bulat (misalnya 18400) dan tanggalnya. Kurs ini dipakai untuk menghitung total order berjalan dalam Rupiah. Pengguna tetap bisa mengubahnya di halaman.

Kalau pencarian web tidak tersedia, tanyakan kurs ke pengguna, atau pakai perkiraan terakhir yang kamu tahu dan sebutkan bahwa angkanya perlu dicek.

## Langkah 2: Rakit halaman

Jalankan script build dari folder skill ini:

```bash
python3 <folder skill ini>/scripts/build.py --kurs 18400 --tanggal "12 Desember 2026" --out <folder kerja>/evaluasi-akun-etsy
```

Script mengisi kurs, memasukkan isi skill judul, tag, alt text, dan CS terbaru, lalu menyalin gambar contoh. Hasilnya `index.html` dan folder `contoh/`, dengan daftar file di output script.

Jangan mengubah isi `index.html` dengan tangan.

## Langkah 3: Terbitkan sebagai artifact

Kalau alat Artifact Claude tersedia (misalnya `publish_files` dan `declare_capabilities`):

1. **Halaman baru:** terbitkan semua file dari output script dengan `publish_files`. Pakai path yang sama dengan output (`index.html`, `contoh/01-dashboard.jpg`, dan seterusnya), judul **Evaluasi akun Etsy**, dan ikon `chart`.
2. Setelah terbit, panggil `declare_capabilities` dengan `{"sample":{"images":true}}`. Tanpa ini, fitur baca screenshot, tab SEO, dan tab CSing tidak bisa memanggil Claude.
3. **Memperbarui halaman lama:** kalau pengguna sudah punya halaman Evaluasi akun Etsy (cari dengan `list_artifacts` berdasarkan judul), terbitkan ulang ke slug yang sama dengan `base_version` terbaru dan mode `patch`. Data pengguna tetap tersimpan karena alamat halamannya sama.

Kalau alat Artifact tidak tersedia (misalnya di Claude Code tanpa koneksi artifact), kirim `index.html` sebagai file dan jelaskan bahwa baca screenshot, SEO, dan CSing hanya berjalan kalau halaman dibuka sebagai artifact di Claude.

## Langkah 4: Sampaikan ke pengguna

Singkat saja:

- Halamannya sudah jadi dan hanya bisa dibuka oleh pengguna sendiri.
- Mulai dari tab **Review akun**: unggah screenshot sesuai contoh di setiap kotak, lalu isi Payment account secara manual. Payment account sengaja tidak diunggah supaya data rekening aman.
- Tab **SEO** dan **CSing** bisa langsung dipakai.
- Saat pertama kali memakai fitur yang memanggil Claude, halaman akan meminta izin. Pengguna perlu menyetujuinya.
- Kalau plugin diperbarui, pengguna cukup meminta "update halaman evaluasi akun etsy" supaya halamannya memakai skill terbaru.
