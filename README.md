# OTW Music Mod

Distribusi file `.jar` untuk **OTW Music** (Fabric Client Mod).

## Download

- **Latest JAR (Direct):** [OTWMusic.jar](https://github.com/aqky29/otw-music-mod/releases/download/latest/OTWMusic.jar)
- **Raw JAR:** [OTWMusic.jar](https://raw.githubusercontent.com/aqky29/otw-music-mod/main/OTWMusic.jar)

## Cara Pasang

1. Pastikan **Fabric Loader** (`>= 0.20.0`) dan **Fabric API** sudah terpasang (Minecraft `26.3+`, Java `25+`).
2. Letakkan `OTWMusic.jar` ke dalam folder `.minecraft/mods/`.
3. Jalankan Minecraft.

## Pembaruan 0.5.2

Tutup Minecraft, ganti JAR lama di folder mods, lalu jalankan kembali game. Pastikan daftar mod menampilkan OTW Music 0.5.2.

Panel lirik memakai animasi sapuan warna. Mod menggunakan timestamp dari sumber lirik bila tersedia dan memperkirakan waktu suku kata untuk baris yang hanya punya satu timestamp.

## Kontrol pribadi

| Perintah | Efek untuk pemain yang mengetik |
| --- | --- |
| `/music stop` | Menghentikan pemutaran dan menonaktifkan party serta zona sampai bergabung kembali |
| `/music party leave` atau `/music party join` | Keluar dari siaran global atau ikut kembali |
| `/music zone leave` atau `/music zone join` | Menonaktifkan atau mengaktifkan musik zona |
| `/music play <judul>` | Memutar musik pribadi tanpa diambil alih siaran global |
| `/music radio on` atau `/music radio off` | Mengatur rekomendasi pribadi |

Pilihan mendengarkan party, zona, dan Radio disimpan per akun di perangkat ini. Alias `area` berlaku untuk `zone`. Gunakan `leave` untuk keluar sendiri. Perintah `/music zone stop` menghapus zona untuk semua pemain.

## Kontrol bersama

`/music party radio on` dan `/music party radio off` mengatur rekomendasi seluruh siaran pada backend terbaru. Radio awalnya nonaktif. Menonaktifkan Radio menghapus rekomendasi berikutnya dan mempertahankan lagu yang sedang diputar. `/music all stop` menghentikan siaran untuk semua pemain.
