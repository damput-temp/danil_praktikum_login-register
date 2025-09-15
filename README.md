# Danil Amrulloh Flutter Login/Register App

Ini adalah aplikasi Flutter hasil pengembangan oleh Danil Amrulloh sebagai bagian dari praktikum login dan registrasi. Aplikasi ini menawarkan beberapa fitur unggulan yang membedakannya:

- **Validasi Input yang Kuat:** Memastikan format email valid (terdapat '@') dan password minimal 6 karakter.
- **Toggle Visibilitas Password:** Pengguna dapat menampilkan atau menyembunyikan password melalui ikon mata yang interaktif dengan animasi transisi menggunakan Hero widget.
- **Animasi Transisi Halus:** Menggunakan Hero widget untuk transisi animasi antara halaman login dan registrasi.
- **Sesi Login yang Persisten:** Menggunakan package shared_preferences untuk menyimpan status login sehingga pengguna tidak perlu login ulang saat aplikasi dibuka kembali setelah ditutup.

## Fitur Utama

1. Validasi masukan email dan password secara real-time.
2. Tampilan UI yang interaktif dengan kemampuan menampilkan/menghilangkan password.
3. Animasi transisi antar halaman yang halus.
4. Penyimpanan status login menggunakan Shared Preferences.

## Cara Menjalankan Aplikasi

1. Pastikan Flutter telah terpasang di sistem Anda.
2. Jalankan perintah `flutter pub get` untuk mendapatkan seluruh dependency.
3. Gunakan perintah `flutter run` untuk menjalankan aplikasi pada emulator atau perangkat fisik.

## Struktur Proyek

- `lib/`: Kode sumber utama aplikasi.
- `android/`, `ios/`, `web/`: Konfigurasi dan aset untuk masing-masing platform.
- `test/`: Kumpulan widget test untuk memastikan fungsionalitas aplikasi.

## Pengembang

Aplikasi ini dikembangkan oleh **Danil Amrulloh**.
