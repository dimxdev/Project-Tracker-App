[English](README.md) | **Bahasa Indonesia**

# Project Tracker

Project Tracker adalah aplikasi Android yang berfungsi sebagai kotak masuk cepat untuk ide fitur dan bug, dikelompokkan per proyek. Setiap proyek memiliki daftar tugas berupa catatan bebas dengan dua status saja, aktif atau selesai. Tujuannya agar sebuah ide dapat dicatat saat itu juga, sehingga tidak terlupakan sebelum sempat dikerjakan.

Aplikasi ini adalah aplikasi utilitas pribadi yang dibuat dengan Flutter. Seluruh data disimpan di perangkat menggunakan SQLite, sehingga tidak memerlukan akun maupun koneksi internet.

## Tangkapan layar

<p align="center">
  <img src="docs/screenshots/project-tracker-1.webp" width="100%" alt="Project Tracker" />
</p>
<p align="center">
  <img src="docs/screenshots/project-tracker-2.webp" width="49%" alt="Project Tracker" />
</p>

## Fitur

- Dasbor dengan satu kartu yang dapat dibuka per proyek dan lencana jumlah tugas aktif.
- Tambah, ubah, hapus, dan selesaikan tugas. Setiap aksi hapus atau selesai meminta konfirmasi.
- Formulir tambah cepat global ("Tambah List Tugas") dengan pilihan proyek.
- Halaman riwayat berisi tugas yang sudah selesai, dikelompokkan per proyek, dan dapat dihapus.
- Ubah nama dan hapus proyek melalui menu tambahan.
- Nama proyek otomatis diubah ke format Title Case.
- Tema gelap minimalis dengan aksen teal.
- Halaman pengaturan dengan aksi hapus semua data dan halaman dukungan yang menampilkan kode QRIS, yang dapat disimpan ke galeri.

## Teknologi

- Flutter (Dart SDK ^3.12.2)
- SQLite melalui [`sqflite`](https://pub.dev/packages/sqflite)
- [`gal`](https://pub.dev/packages/gal) untuk menyimpan gambar QRIS ke galeri
- [`flutter_launcher_icons`](https://pub.dev/packages/flutter_launcher_icons) untuk membuat ikon aplikasi
- State dikelola dengan `setState` biasa, secara sengaja, agar aplikasi tetap sederhana

## Cara kerja

Aplikasi memiliki dua tab navigasi bawah, Dasbor dan Riwayat. Pengaturan dibuka sebagai layar terpisah dari dasbor. `DatabaseHelper` membuka basis data SQLite lokal (versi skema 1) dengan foreign key aktif, sehingga menghapus proyek juga menghapus tugas di dalamnya.

Skema basis data:

| Tabel | Kolom |
|---|---|
| `projects` | `id` (integer, primary key), `name`, `created_at` |
| `tasks` | `id` (integer, primary key), `project_id` (foreign key ke `projects`, `ON DELETE CASCADE`), `content`, `is_done` (0 = aktif, 1 = selesai), `created_at`, `completed_at` (boleh kosong) |

## Struktur proyek

```
lib/
├── main.dart          # titik masuk, pengaturan tema dan system UI
├── db/                # helper SQLite (DatabaseHelper)
├── models/            # model Project dan Task
├── screens/           # shell utama (navigasi bawah), dasbor, riwayat, pengaturan
├── theme/             # palet warna dan ThemeData
├── utils/             # helper Title Case
└── widgets/           # kartu proyek, item tugas, sheet tambah tugas, dialog input
```

## Memulai

Prasyarat: [Flutter SDK](https://docs.flutter.dev/get-started/install), serta emulator Android atau perangkat fisik.

```bash
git clone https://github.com/dimxdev/Project-Tracker-App.git
cd Project-Tracker-App
flutter pub get
flutter run
```

Membuat APK rilis:

```bash
flutter build apk --release
```

APK dihasilkan di `build/app/outputs/flutter-apk/app-release.apk`.

Opsional: untuk membuat ulang ikon aplikasi, letakkan gambar 1024x1024 di `assets/icon/app_icon.png`, lalu jalankan `dart run flutter_launcher_icons`. Halaman dukungan memuat gambar QR dari `assets/images/qris.png`, jadi tambahkan gambar Anda sendiri di lokasi tersebut agar fitur QRIS berfungsi.

## Konteks

Proyek pribadi, dibuat untuk menyelesaikan masalah nyata: mencatat ide fitur dan bug dari beberapa proyek yang sudah dirilis.

## Lisensi

MIT. Lihat [LICENSE](LICENSE).
