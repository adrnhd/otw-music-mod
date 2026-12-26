# OTW Music

Mod client untuk Minecraft Java 26.3 dan 26.4 dengan Java 25. Unduh **satu** JAR sesuai loader profil Minecraft yang kamu pakai.

| Loader | Unduh | Kebutuhan |
| --- | --- | --- |
| Fabric | [OTWMusic.jar](https://github.com/aqky29/otw-music-mod/releases/download/latest/OTWMusic.jar) | Fabric Loader 0.20.0 atau lebih baru dan Fabric API sesuai versi game |
| NeoForge | [OTWMusic-NeoForge.jar](https://github.com/aqky29/otw-music-mod/releases/download/latest/OTWMusic-NeoForge.jar) | NeoForge 26.3.0.119 atau NeoForge 26.4.x sesuai versi game |

Tutup game, ganti JAR OTW Music lama di folder `mods` profil yang dipakai, lalu buka Minecraft. Jangan pasang kedua JAR pada satu profil. Versi NeoForge berjalan tanpa Fabric API. Pengaturan dan playlist tersimpan di folder `config` masing-masing profil.

## Pembaruan 0.9.2

Lagu tidak lagi terputus sekitar satu menit setelah mulai. Mod sekarang mengunduh lagu lebih dulu, lalu memutarnya dari memori. Jika koneksi tetap terputus, lagu pribadi dilanjutkan dari posisi terakhir, sedangkan zona dan party menyambung kembali ke jadwal bersama.

## Antrean dan lirik

HUD dan tab Lirik tidak menampilkan lagu berikutnya. Di tab Lirik, sampul, progres, kontrol putar, dan volume berada di kiri. Lirik dan pengaturan waktu berada di kanan. Buka `/music` dan klik **Antrean** di pemutar bawah atau kartu **Zona** untuk melihat daftar putar bersama, dimulai dari lagu yang sedang diputar. Gulir atau gunakan panah untuk melihat semua lagu. Tombol **+** menyimpan lagu ke playlist pribadi tanpa mengubah siaran. Gunakan `/music queue` untuk melihat urutan di chat.

## Pemutar

Buka panel dengan `/music` atau `/music panel`. Beranda menampilkan kartu Pilihan untukmu, riwayat putar, dan pilihan suasana. Gunakan roda mouse untuk menggulir, klik panah untuk melihat kartu berikutnya. Saat tidak mengikuti zona, kartu Zona menampilkan lagu area yang bisa diputar pribadi. Untuk mengikuti siaran area gunakan Kontrol atau `/music zone join`. Ketik judul atau artis di Cari untuk melihat hasil langsung. Klik lagu untuk mendengarkan atau tekan Enter untuk hasil pertama.

Saat panel terbuka, F1 sampai F5 memilih Beranda, Cari, Playlist, Lirik dan Kontrol. Sampul utama menggunakan versi resolusi tinggi jika tersedia.

Autoplay pribadi menyiapkan lagu berikutnya setelah kamu memilih hasil pencarian. Jika rekomendasi kosong, mod mencoba hasil pencarian lain. Atur dari Kontrol → Autoplay atau `/music radio on` dan `/music radio off`. Preferensi lama dipertahankan. Playlist mengikuti urutannya sendiri. Autoplay pribadi tidak mengubah siaran party atau zona.

Buka Playlist, pilih Baru, masukkan nama dan tekan Buat. Pilih playlist tujuan dengan mengeklik namanya, lalu klik + di samping lagu. Klik tanda centang untuk menghapus lagu dari playlist terpilih. Riwayat dan playlist disimpan per akun di perangkat ini. Tab Lirik dan Kontrol tetap bisa dibuka saat lagu diputar.

Zona streaming satu lagu dengan durasi yang diketahui mendapat antrean bersama berisi lagu awal dan hingga 12 rekomendasi dari backend OTW Music terbaru jika tersedia. Antrean diulang setelah lagu terakhir. Semua pemain perlu versi 0.9.0 atau lebih baru agar saat masuk mereka mengikuti lagu dan posisi yang sama. Playlist folder lokal dan siaran live tidak memakai jadwal ini. Tombol sebelumnya dan berikutnya tidak mengubah jadwal zona. Autoplay pribadi tetap terpisah.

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
