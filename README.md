# Yutitip Hub - Dummy Aplikasi Android

Aplikasi Android (dummy) yang membungkus web Yutitip Hub memakai Capacitor.
Data disimpan di HP (localStorage), belum ada server. Pustaka web (Tailwind, ikon, QR) sudah lokal, jadi
tampilan jalan tanpa CDN; font Inter memakai internet kalau tersedia.

## Cara mendapatkan APK (tanpa Android Studio)
1. Buat repo baru di GitHub, lalu unggah SEMUA isi folder ini (termasuk folder `.github`).
2. Buka tab **Actions** -> **Build APK (debug)** -> **Run workflow** (atau otomatis setelah push ke `main`).
3. Tunggu sekitar 5-10 menit sampai hijau, buka run-nya, unduh artifact **yutitip-hub-apk** (zip berisi `app-debug.apk`).
4. Kirim `app-debug.apk` ke HP, buka, izinkan "Instal dari sumber tidak dikenal", lalu pasang.

## Kalau mau ubah isi aplikasi
- Edit `www/index.html`, lalu jalankan `npm run sync` dan push lagi.
- Ganti nama/ID aplikasi di `capacitor.config.json` (ID sebaiknya diganti sebelum dipakai serius).

## Catatan
- Ini APK **debug** untuk demo/presentasi. Untuk Play Store perlu APK/AAB bertanda tangan (release).
- Ikon masih bawaan Capacitor; ganti di `android/app/src/main/res/mipmap-*`.
- Peran Shopper/Jastiper/Admin berpindah lewat bar "Demo peran" di kiri bawah.
