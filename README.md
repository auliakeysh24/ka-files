# KA File Manager

Android Native project using Kotlin + Jetpack Compose.

## Identitas
- App: KA File Manager
- Application ID / namespace: `com.ka.filemanager`
- Min SDK: 23 (Android 6.0)
- Compile SDK: 36
- Target SDK: 35
- UI: Bahasa Indonesia, dark theme (`#151923`, `#242B3A`, `#9DAFFF`)

## Implementasi yang tersedia di source saat ini
- Beranda dengan informasi kapasitas penyimpanan internal.
- Akses file melalui Android Storage Access Framework (pengguna memilih folder yang diizinkan Android).
- Izin folder disimpan menggunakan persistable URI permission jika provider mendukungnya.
- Navigasi isi folder dan subfolder.
- Pencarian nama pada folder yang sedang dibuka.
- Pengurutan nama, ukuran, tanggal, dan ekstensi.
- Pembuatan folder.
- Buka file dengan aplikasi Android yang kompatibel.
- Bagikan file.
- Detail, ubah nama, dan hapus file.
- Pilih banyak file, salin/potong/tempel.
- Penyalinan folder secara rekursif; sumber baru dihapus setelah penyalinan berhasil.
- Kategori ekstensi dasar (saat ini berdasarkan isi folder yang dipilih, belum pemindaian seluruh perangkat).
- Daftar terbaru selama sesi aplikasi berjalan.
- Ikon launcher legacy dan adaptive icon KA.
- GitHub Actions untuk build APK; tag `v*` memicu publikasi GitHub Release.

## Batasan yang belum boleh dianggap selesai
- Kategori belum memindai seluruh penyimpanan secara rekursif.
- SD Card dan USB OTG belum dideteksi otomatis; akses bergantung pada folder yang dipilih melalui SAF.
- Riwayat terbaru belum disimpan permanen setelah aplikasi ditutup.
- Preview gambar/video/audio di dalam aplikasi belum tersedia; file dibuka melalui aplikasi Android yang mendukung.
- Tampilan Grid belum diimplementasikan.
- Pengujian instalasi dan runtime pada perangkat fisik belum dilakukan.

Aplikasi tidak meminta akses ke direktori Android yang dilindungi dan tidak mengklaim akses tanpa batas.

## Build melalui GitHub Actions
1. Upload **isi folder project** ini ke root repository GitHub.
2. Pastikan `.github/workflows/android.yml` ikut terupload.
3. Buka tab **Actions** dan jalankan workflow `Build KA File Manager`.
4. APK hasil build tersedia pada bagian Artifacts.
5. Untuk membuat GitHub Release, buat dan push tag versi seperti `v1.0.0`. Workflow memiliki izin `contents: write` pada job build.

## Build lokal
Project menggunakan Gradle 8.13 dan JDK 17. Jalankan `gradle assembleDebug` dari root project pada lingkungan yang sudah memiliki Android SDK.

## Catatan kualitas
Build yang berhasil tidak sama dengan pengujian di perangkat. Verifikasi izin SAF, operasi file, penyedia dokumen, SD Card/OTG, dan kompatibilitas perangkat sebelum menyebut rilis produksi.
