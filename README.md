# Money Record

Aplikasi mobile **pencatatan keuangan pribadi** (pemasukan dan pengeluaran) yang dibangun dengan **Flutter** dan state management **GetX**, terhubung ke REST API backend.

## Fitur

- Registrasi dan login pengguna (sesi disimpan dengan `shared_preferences`).
- Beranda berisi ringkasan dan grafik keuangan.
- Tambah, lihat detail, ubah, dan hapus catatan transaksi.
- Riwayat transaksi serta halaman pemasukan/pengeluaran, lengkap dengan pencarian.

## Struktur Kode

```
lib/
├── config/          # konfigurasi API, warna, aset, format, sesi
├── data/
│   ├── model/       # model User dan History
│   └── source/      # pemanggilan REST API
└── presentation/
    ├── controller/  # controller GetX
    └── page/        # halaman auth, home, dan history
```

## Tech Stack

Flutter · Dart · GetX · http · shared_preferences · intl · d_chart

## Menjalankan Proyek

```bash
flutter pub get
flutter run
```

Atur alamat backend API pada `lib/config/api.dart` (`baseUrl`) sebelum menjalankan aplikasi.
