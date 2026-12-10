# Ayo Membaca

Aplikasi belajar membaca untuk anak (7 level, dari suku kata hingga kata panjang).

## Cara membuat APK lewat GitHub

1. Buat repositori baru di GitHub (boleh private).
2. Unggah semua isi folder ini ke repositori, termasuk folder `.github`.
3. Buka tab **Actions**. Build berjalan otomatis setiap ada push ke branch `main`
   (atau klik **Build APK** lalu **Run workflow**).
4. Tunggu sekitar 5-10 menit sampai tanda centang hijau.
5. Buka run tersebut, lalu unduh **ayo-membaca-apk** di bagian Artifacts.
6. Ekstrak zip-nya, kirim `app-debug.apk` ke HP, lalu pasang.
   Aktifkan "Pasang dari sumber tidak dikenal" bila diminta.

## Mengubah isi aplikasi
Edit `www/index.html` (daftar kata ada di variabel `L`), lalu push lagi.
