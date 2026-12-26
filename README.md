# OTW Music Mod

Distribusi file `.jar` untuk **OTW Music** (Fabric Client Mod).

## Download

- **Latest JAR (Direct):** [OTWMusic.jar](https://github.com/aqky29/otw-music-mod/releases/download/latest/OTWMusic.jar)
- **Raw JAR:** [OTWMusic.jar](https://raw.githubusercontent.com/aqky29/otw-music-mod/main/OTWMusic.jar)

## Cara Pasang

1. Pastikan **Fabric Loader** (`>= 0.20.0`) dan **Fabric API** sudah terpasang (Minecraft `26.3+`, Java `25+`).
2. Letakkan `OTWMusic.jar` ke dalam folder `.minecraft/mods/`.
3. Jalankan Minecraft.

## Pembaruan 0.8.2

Pemeriksaan pergantian lagu party dan zona lebih cepat. Client memperbarui antrean zona tanpa memutar ulang lagu yang sama, mengoreksi selisih jam dan mencoba menyambung kembali setelah stream putus. Gunakan versi yang sama pada semua perangkat.

Perbaikan klik kiri pada kartu Beranda, tab dan tombol pemutar, serta pintasan F1–F5 dan Enter pada Minecraft 26.3 dan 26.4.

Tutup Minecraft, ganti JAR lama di folder mods, lalu jalankan kembali game. Pastikan daftar mod menampilkan OTW Music 0.8.2.

Buka panel dengan `/music` atau `/music panel`. Beranda menampilkan kartu Pilihan untukmu, riwayat putar, dan pilihan suasana. Gunakan roda mouse untuk menggulir, klik panah untuk melihat kartu berikutnya. Kartu Zona membuka daftar lagu untuk diputar pribadi. Untuk mengikuti siaran area gunakan Kontrol atau `/music zone join`. Ketik judul atau artis di Cari untuk melihat hasil langsung. Klik lagu untuk mendengarkan atau tekan Enter untuk hasil pertama.

Saat panel terbuka, F1 sampai F5 memilih Beranda, Cari, Playlist, Lirik dan Kontrol. Sampul utama menggunakan versi resolusi tinggi jika tersedia.

Autoplay pribadi menyiapkan lagu berikutnya setelah kamu memilih hasil pencarian. Jika rekomendasi kosong, mod mencoba hasil pencarian lain. Atur dari Kontrol → Autoplay atau `/music radio on` dan `/music radio off`. Preferensi lama dipertahankan. Playlist mengikuti urutannya sendiri. Autoplay pribadi tidak mengubah siaran party atau zona.

Buka Playlist, pilih Baru, masukkan nama dan tekan Buat. Pilih playlist tujuan dengan mengeklik namanya, lalu klik + di samping lagu. Klik tanda centang untuk menghapus lagu dari playlist terpilih. Riwayat dan playlist disimpan per akun di perangkat ini. Tab Lirik dan Kontrol tetap bisa dibuka saat lagu diputar.

Zona streaming satu lagu dengan durasi yang diketahui mendapat antrean bersama berisi lagu awal dan hingga 12 rekomendasi dari backend OTW Music terbaru jika tersedia. Antrean diulang setelah lagu terakhir. Semua pemain perlu versi 0.8.2 agar saat masuk mereka mengikuti lagu dan posisi yang sama. Playlist folder lokal dan siaran live tidak memakai jadwal ini. Tombol sebelumnya dan berikutnya tidak mengubah jadwal zona. Autoplay pribadi tetap terpisah.

Kontrol mencakup putar, jeda, sebelumnya, berikutnya, stop, volume, bisu, HUD, Radio pribadi, party, dan zona. Saat dalam party, tombol sebelumnya dan berikutnya mengubah lagu untuk semua pendengar. Stop menonaktifkan party dan zona untukmu.

Jika lirik terlambat, gunakan +50 untuk memajukannya 50 ms. Gunakan −50 jika terlalu cepat. Reset mengembalikan offset ke nol. Offset dan pengaturan HUD disimpan per akun. Untuk video, klien meminta gambar sampul ke i.ytimg.com. Equalizer tampil saat gambar tidak tersedia.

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
