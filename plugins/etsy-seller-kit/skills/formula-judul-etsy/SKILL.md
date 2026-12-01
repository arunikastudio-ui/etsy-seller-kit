---
name: formula-judul-etsy
description: Gunakan saat menyusun atau memperbaiki judul listing Etsy dengan formula 3 blok dan bank keyword dari judul best seller. Pemicu: "judul etsy", "title etsy", "bikin judul listing".
---

# Formula Judul Etsy

Skill ini menyusun judul listing Etsy dengan cara:
1. membedah judul-judul best seller,
2. mengumpulkan keyword uniknya menjadi bank keyword,
3. merakit 3 sampai 4 judul berbeda untuk satu produk, supaya tiap listing menjangkau kata pencarian yang berbeda dan mengerucut ke target pembeli yang spesifik.

Ajak bicara pengguna dalam bahasanya (biasanya Indonesia). Judul ditulis dalam bahasa Inggris, kecuali pengguna meminta bahasa lain.

## Langkah 1: Kumpulkan bahan

Tanyakan sekaligus dalam satu pesan, hanya yang belum diketahui:

1. **Produk dan niche.** Contoh: Custom VTuber Model, Custom PFP, Chibi PNGtuber, Emotes.
2. **Judul best seller.** Minta pengguna menempelkan 3 sampai 5 judul listing laris dari niche yang sama di Etsy.
3. **Jumlah listing.** Berapa listing yang mau dibuat untuk produk ini (biasanya 3 sampai 4).
4. **Kegunaan atau penerima.** Untuk apa produk ini dipakai dan siapa pembelinya: streamer, VTuber debut, Twitch, Discord, VTube Studio, hadiah, media sosial.

Kalau pengguna belum punya judul best seller, minta ia mencarinya di Etsy dulu. Jangan mengarang judul best seller.

## Langkah 2: Bedah judul best seller jadi bank keyword

Pecah setiap judul best seller menjadi frasa-frasa pendek. Cari **keyword unik** dari tiap judul, yaitu kata andalan yang tidak dimiliki listing lain. Lalu buat variasi setiap konsep: kata yang berbeda tapi maknanya sama. Setiap variasi menangkap pembeli yang mengetik kata berbeda.

Susun bank keyword per kelompok. Contoh dari judul *Custom VTuber Model: Live2D Bust Up model, Rigged for VTube Studio*:

| Kelompok | Variasi |
|---|---|
| Kata personalisasi | Custom, Personalized, Customizable, Digital, Hand Drawn |
| Nama produk | VTuber, Live2D, VTuber Avatar, Live2D Avatar, Stream Avatar, VTuber Model |
| Fitur | Rigged, Fully Rigged, With Rigging |
| Target "for" | for VTube Studio, for Twitch and YouTube, for VTuber Debut, for Streamer, for Gift |
| Gaya atau kesan | Anime, Chibi, Cute, Kawaii |

Tunjukkan bank keyword ini ke pengguna sebelum merakit judul, supaya ia bisa menambah atau mencoret kata.

## Langkah 3: Rakit judul dengan formula 3 blok

```
[Blok 1: ±3 kata], [Blok 2: ±3 kata], [Blok 3: ±3 kata + for target]
```

- **Blok 1 (pembuka):** kata personalisasi + gaya + nama produk. Contoh: *Custom Anime PFP*. Ini bagian terpenting, karena Etsy menyarankan ciri utama ditaruh di depan dan di HP hanya sekitar 40 karakter awal yang terlihat.
- **Blok 2:** sinonim produk, format, atau fitur. Contoh: *OC Commission*, *Animated Twitch Asset*, *Rigged Live2D Anime Model*.
- **Blok 3:** detail lalu **for** siapa atau untuk apa. Tujuan blok ini adalah **mengerucutkan** listing ke satu target pembeli atau kegunaan yang spesifik. Contoh: *for Twitch Channel*, *for VTuber Debut*, *for Gift*, *for Streamer*.

Pisahkan blok dengan **koma**. Jangan pakai `|`, tanda pisah, atau simbol lain.

## Langkah 4: Terapkan aturan

### Aturan dalam satu judul

- [ ] Maksimal 140 karakter, spasi dan tanda baca dihitung.
- [ ] **Tidak ada kata yang persis sama muncul 2×.** Kalau ada, ganti salah satunya dengan kata lain yang maknanya mirip. Contoh: *Avatar … Avatar* menjadi *Avatar … Model*. *Profile Picture … Twitch Profile* menjadi *Profile Picture … Twitch Channel*.
- [ ] **Tidak ada kata yang akarnya sama.** Stream, Streaming, Streamer, atau Custom dan Customizable, tidak boleh ada bersamaan dalam satu judul. Ini wajib, terutama di target "for": kalau judul sudah memuat *Streaming*, jangan tutup dengan *for Streamer*, pakai target lain seperti *for Twitch* atau *for VTuber Debut*.
  - Pengecualian: nama platform resmi (VTube Studio, YouTube, Twitch, Discord, veadotube) boleh dipakai walaupun mirip kata lain di judul, misalnya *VTuber … for VTube Studio*.
- [ ] **Sinonim dianjurkan.** Kata berbeda yang maknanya sama (PFP dan Profile Picture, Cute dan Kawaii) boleh ada dalam satu judul, karena mesin pencari membacanya sebagai kata yang berbeda.
- [ ] Ejaan benar dan nama platform ditulis dengan huruf yang tepat: VTuber, Live2D, VTube Studio, YouTube, Twitch, Discord, veadotube.
- [ ] Tidak ada info harga, diskon, atau ongkir, dan tidak ada huruf kapital semua (ALL CAPS).
- [ ] Tidak memakai nama merek, karakter, atau tokoh milik pihak lain.

Kata seperti *Cute*, *Kawaii*, dan *for Gift* **boleh** ada di judul.

### Aturan antar listing (rotasi)

Berlaku untuk listing dalam **niche yang sama**. Kalau niche-nya berbeda, aturan ini tidak berlaku.

- [ ] **Blok 1 setiap listing harus berbeda.**
- [ ] **Kata pembuka tidak boleh dipakai ulang.** Kalau listing pertama sudah diawali *Custom*, listing kedua dan seterusnya diawali kata lain: *Personalized*, *Customizable*, *Digital*, *Hand Drawn*, atau langsung nama produk.
- [ ] **Target "for" setiap listing harus berbeda**, supaya tiap listing mengerucut ke pembeli atau kegunaan yang berbeda. Contoh dalam satu niche: for Social Media, for Twitch Channel, for Gift, for Streamer.
- [ ] Usahakan setiap listing menonjolkan keyword unik yang berbeda, supaya tiap listing menjangkau pencarian yang berbeda.

## Langkah 5: Cek otomatis

Kalau bisa menjalankan kode, jalankan ini untuk semua judul dalam satu niche sebelum menyerahkan hasil:

```python
judul = ["...", "..."]
pembuka, target = [], []
for s in judul:
    kata = [k.strip(',').lower() for k in s.split()]
    dobel = sorted({k for k in kata if kata.count(k) > 1})
    akar = sorted({(a, b) for i, a in enumerate(kata) for b in kata[i+1:]
                   if a != b and len(a) >= 5 and len(b) >= 5 and a[:5] == b[:5]})
    pembuka.append(kata[0])
    target.append(s.split(" for ")[-1].lower() if " for " in s else "-")
    print(len(s), "karakter | dobel:", dobel or "-", "| akar sama:", akar or "-", "|", s)
print("Pembuka sama:", sorted({p for p in pembuka if pembuka.count(p) > 1}) or "-")
print("Target for sama:", sorted({t for t in target if t != "-" and target.count(t) > 1}) or "-")
```

Pasangan akar sama yang berupa nama platform resmi (misalnya vtuber dan vtube dari VTube Studio) boleh dibiarkan. Selain itu, setiap temuan harus diperbaiki.

## Langkah 6: Sajikan hasil

1. **Bank keyword** (tabel per kelompok).
2. **Judul per listing**, masing-masing dengan jumlah karakter.
3. **Tabel cek:** kata pembuka, target "for", kata dobel atau akar sama (harus kosong), jumlah karakter.
4. Catatan singkat kalau ada pilihan kata yang perlu diputuskan pengguna.

Kalau pengguna memperbaiki judul listing yang sudah laris, sarankan perubahan sekecil mungkin. Mengganti judul listing yang laris berisiko menurunkan performanya. Sarankan juga memantau Etsy Stats selama 2 sampai 4 minggu setelah perubahan.

## Contoh hasil

**Custom VTuber Model**
1. Custom VTuber Model, Live2D Anime Avatar, Fully Rigged for VTube Studio (71)
2. Personalized Live2D Avatar, VTuber Model With Rigging for Twitch and YouTube (76)
3. Customizable Streaming Avatar, Rigged Live2D Anime Model for VTuber Debut (73)

**Custom PFP**
1. Custom Anime PFP, Character Portrait Commission, Digital Avatar for Social Media (80)
2. Personalized Profile Picture, OC Commission, Anime PFP for Twitch Channel (73)
3. Customizable Portrait Character, PFP Avatar Commission, Original Persona Drawing for Gift (89)
4. Digital Avatar Commission, Custom Anime Portrait, Hand Drawn OC for Streamer (76)

**Emotes**
1. Custom Twitch Emotes, Personalized Animated Sticker, Cute Emoji for Streamers (77)
2. Personalized Chibi Emotes, Animated Twitch Asset, Custom Sticker for YouTube Channel (84)
3. Customizable Animated Emotes, Kawaii Discord Asset, Cute Twitch Emoji for Gift (78)
4. Hand Drawn Animated Emotes, Custom Chibi Sticker for Discord and Twitch (71)

**Contoh salah:**
- *Custom Twitch Emote, Custom Chibi Emote for Gift*: kata "Custom" dan "Emote" muncul 2×.
- *Cute Streaming Avatar, Chibi Stream Model for Streamer*: Streaming, Stream, dan Streamer berakar sama, dan target "for" jadi tidak mengerucut.
