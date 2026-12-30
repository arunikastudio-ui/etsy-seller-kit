# Etsy Plugin (etsy-seller-kit)

Kumpulan skill Claude untuk seller Etsy produk digital ilustrasi: PFP, model VTuber, PNGtuber, emote, karakter TTRPG, sticker, clipart, printable, dan sejenisnya. Dibuat oleh Arunika Studio.

## Isi paket

| Skill | Fungsi |
|---|---|
| formula-judul-etsy | Menyusun judul listing dengan formula 3 blok, bank keyword, dan rotasi antar listing |
| formula-alt-text-etsy | Menulis 10 alt text berbeda untuk foto listing, memperkuat keyword judul |
| formula-tag-etsy | Menyusun 13 tag listing yang memperkuat judul, dengan rotasi antar listing |
| formula-cs-etsy | Membalas chat client dengan 2 strategi, bubble chat pendek, cabang jika-maka, follow up, upselling per momen, dan cek aturan Etsy |
| formula-evaluasi-akun-etsy | Membuat halaman Evaluasi akun Etsy pribadi: review akun dari screenshot Shop Manager, laporan evaluasi, tab SEO, tab CSing, dan metode evaluasi |

## Cara pasang

1. Buka aplikasi Claude desktop, lalu masuk ke **Customize > Plugins**.
2. Pilih **Add marketplace**, lalu masukkan `arunikastudio-ui/etsy-seller-kit`.
3. Instal plugin **etsy-seller-kit**.

Di Claude Code, jalankan `/plugin marketplace add arunikastudio-ui/etsy-seller-kit`, lalu `/plugin install etsy-seller-kit@etsy-seller-kit`.

## Cara update

Buka **Customize > Plugins**, lalu klik **Update** pada marketplace ini.

## Cara memakai

Ketik perintah ini di chat, lalu sebutkan produknya:

```
/etsy-seller-kit:formula-judul-etsy buatkan judul untuk custom emotes
/etsy-seller-kit:formula-tag-etsy buatkan tag untuk custom emotes
/etsy-seller-kit:formula-cs-etsy balas chat client ini: [tempel chat client]
/etsy-seller-kit:formula-evaluasi-akun-etsy buatkan halaman evaluasi akun etsy
```

Halaman evaluasi dibuat di akun Claude Anda sendiri dan bersifat privat. Isinya tab Review akun (unggah screenshot Shop Manager), Laporan, SEO, CSing, dan Metode. Kalau plugin diperbarui, minta "update halaman evaluasi akun etsy" supaya halaman memakai skill terbaru.

Anda juga bisa menulis biasa, misalnya "bikin judul etsy untuk sticker hewan". Claude akan langsung membuat:

- bank keyword untuk produk Anda,
- 4 judul listing (atau sesuai jumlah yang Anda sebut),
- tabel cek yang memastikan semua aturan terpenuhi.

Anda tidak wajib menyiapkan judul best seller. Tapi kalau Anda menempelkan 3 sampai 5 judul best seller dari niche yang sama, kata kuncinya akan ikut dipakai supaya hasilnya lebih tajam.

## Formula judul

```
[Blok 1: ±3 kata], [Blok 2: ±3 kata], [Blok 3: ±3 kata + for target]
```

- **Blok 1:** kata personalisasi + gaya + nama produk, misalnya *Custom Anime PFP*.
- **Blok 2:** sinonim produk, format, atau fitur.
- **Blok 3:** detail, lalu wajib diakhiri **for** target pembeli, misalnya *for Gift* atau *for VTuber Debut*.
- Pemisah antar blok: koma atau `|`.

## Aturan utama

**Boleh**
- Singkatan kapital seperti DnD, TTRPG, OC, PFP, berapa pun jumlahnya.
- Nama merek atau gaya yang tidak terlalu besar, seperti DnD, JoJo Style, Genshin, Hololive Style.
- Kata yang mirip atau seakar, seperti Emote dan Emotes, atau Stream dan Streamer.
- Kata fisik seperti Figure, Miniature, Poster, atau Keychain, asal produknya file dan judul memuat penjelas seperti STL, Printable, atau PNG.

**Dilarang**
- Kata yang persis sama muncul 2× dalam satu judul.
- Kata yang persis sama di Blok 1 antar listing dalam satu niche.
- Target "for" yang sama antar listing.
- Blok 1 yang tidak menyebut jenis produk, misalnya *Digital Brand Mascot* untuk produk 3D.
- Blok 2 antar listing yang hanya beda satu kata, misalnya *Custom VRoid Avatar* dan *Custom VRoid Model*.
- Lisensi yang sangat terkenal, seperti One Piece, Marvel, Disney, Pokemon.
- Nama orang nyata yang terkenal, termasuk talent VTuber.
- Klaim resmi (Official, Licensed), kata konten dewasa, info harga atau diskon, kata promosi (Best Seller), status toko (Commission Open), dan emoji.
- Simbol `$ ^ ` °`, karakter `% : &` lebih dari sekali, dan tanda pisah atau garis miring sebagai pemisah.
- Judul lebih dari 140 karakter.

## Formula tag

- **13 tag per listing**, masing-masing maksimal 20 karakter, hanya huruf, angka, dan spasi.
- **Satu kata paling banyak muncul di 2 tag.** Kalau *vtuber* sudah ada di dua tag, tag lain memakai sinonim seperti *live2d* atau *stream avatar*. Kata sambung seperti *for* dan *with* tidak dihitung.
- Komposisi: 3 inti produk, 3 sinonim atau istilah teknis, 2 gaya, 3 target dan platform, 2 pembeli atau kegunaan lain.
- Minimal 3 tag mengulang frasa inti judul, dan minimal satu tag memuat target "for".
- Antar listing dalam satu niche, paling banyak 4 tag yang persis sama.
- Daftar kata yang dilarang sama dengan aturan judul.

Kalau judul sudah ada, tempelkan judulnya supaya tag disusun dari judul itu.

## Formula CS (balas chat client)

Tempelkan chat dari client, untuk produk apa pun. Claude memberikan:

- **Analisis singkat:** gaya client (dry text atau suka bercerita), tahap percakapan, kebutuhan client, peluang upselling, dan momen upsell berikutnya.
- **2 strategi balasan** dengan pendekatan berbeda. Setiap strategi berisi bubble chat pendek yang dikirim berurutan, lalu cabang jika-maka untuk kemungkinan balasan client.
- **Penanda `[[ISI: ...]]`** untuk harga, waktu pengerjaan, atau info yang belum Anda sebutkan. Claude tidak mengarang angka.
- **Catatan Etsy:** pengingat Custom Order untuk biaya tambahan, peringatan penipuan, dan jadwal follow up.

Aturan utama:
- Balasan untuk client selalu dalam bahasa Inggris.
- Upselling disebar per momen: saat preview atau WIP, lalu saat hasil final. Satu penawaran per momen, dan berhenti setelah ditolak 2×.
- Follow up maksimal 2×, dengan jeda paling lama 2 hari.
- Semua percakapan dan pembayaran tetap di Etsy. Biaya tambahan setelah checkout lewat Custom Order. Tidak ada imbalan untuk review.

## Tips

Kalau Anda memperbaiki judul listing yang sudah laris, ubah sesedikit mungkin, lalu pantau Etsy Stats selama 2 sampai 4 minggu setelahnya.

## Catatan versi

- **2.5.6**: screenshot di setiap area Laporan tampil besar selebar kartu, tanpa terpotong, dan ikut besar di PDF. Lampiran terpisah diganti peringatan screenshot yang perlu diunggah ulang.
- **2.5.5**: Laporan punya bagian Lampiran screenshot berisi foto asli yang diunggah, ukuran besar, dan ikut tercetak di PDF. Penyimpanan screenshot lebih andal (cadangan di penyimpanan browser), dan laporan memberi tahu screenshot mana yang perlu diunggah ulang.
- **2.5.4**: Laporan rapi saat dicetak atau disimpan sebagai PDF: kartu tidak terpotong di tengah halaman, menu dan tombol disembunyikan, tabel order dan iklan otomatis terbuka. Ada tombol Simpan sebagai PDF.
- **2.5.3**: setiap area di Laporan kini menampilkan data yang dipakai: grafik harian, isian manual, dan screenshot yang diunggah (bisa diperbesar). Screenshot disimpan di browser pengguna.
- **2.5.2**: formula CS membatasi setiap balasan dan setiap cabang jika-maka maksimal 3 bubble chat. Tab CSing di halaman evaluasi ikut aturan ini setelah halaman diperbarui.
- **2.5.1**: laporan iklan di halaman evaluasi memberi alasan untuk setiap saran, membaca mode budget harian (isi budget $ per hari di kotak Etsy Ads), dan mendeteksi budget yang habis dipakai satu iklan. Kotak prosentase kas menampilkan angka yang dipakai. Screenshot Orders hanya sampel untuk mengecek jenis order (digital atau fisik) dan umurnya, dengan arahan per order. Kalau kas di bawah 30%, laporan menyarankan berhenti iklan dulu dan deposit Monthly sampai kas mencapai 40%. Isian fees, marketing, dan net profit dihapus, dan kartu Rekening digabung ke kartu prosentase kas.
- **2.5.0**: skill baru formula-evaluasi-akun-etsy. Claude membuat halaman Evaluasi akun Etsy pribadi berisi review akun dari screenshot, tab SEO dan CSing yang memakai skill terbaru di plugin, dan tab Metode.
- **2.4.1**: formula judul, tag, dan alt text tidak lagi memakai kata gaya yang tidak pasti ada di setiap hasil (*Chibi*, *Cute*, *Kawaii*). Kata personalisasi di Blok 1 cukup satu kata, jadi *Hand Drawn* diganti *Original*. Contoh judul, tag, dan alt text diperbarui.
- **2.4.0**: skill baru formula-cs-etsy untuk membalas chat client: 2 strategi dengan bubble chat dan cabang jika-maka, peta upselling per momen, follow up maksimal 2×, dan cek aturan Messages Etsy.
- **2.3.0**: skill baru formula-tag-etsy untuk menyusun 13 tag listing, lengkap dengan script cek.
- **2.1.0**: produk dibagi menjadi khusus streaming (emotes, VTuber, PNGtuber, VRoid) dan universal (PFP, 3D modeling, 3D sculpting, clipart). Produk universal menyebar target "for" ke pasar yang berbeda. Blok 1 wajib memuat penanda jenis produk. Kata fisik hanya boleh untuk produk file dengan penjelas. Blok 2 antar listing tidak boleh hanya beda satu kata, dan script cek ikut memeriksanya. Contoh baru untuk PFP, VRoid, 3D modeling, dan 3D sculpting.
- **2.0.0**: aturan judul diperbarui. Judul best seller tidak wajib lagi, bank keyword dan judul langsung diberikan dalam satu jawaban, default 4 listing, Blok 1 antar listing tidak boleh memakai kata yang persis sama, pemisah `|` boleh dipakai, nama merek yang tidak terlalu besar boleh dipakai, ada daftar kata yang dilarang, dan script cek diperbarui. Plugin kini mencakup semua produk digital ilustrasi.
- **1.0.0**: rilis pertama, berisi formula-judul-etsy.
