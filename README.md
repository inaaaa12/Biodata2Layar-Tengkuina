# Aplikasi Profil Mahasiswa (Multi-Layar)

Proyek Tugas Pertemuan 07: Implementasi Intent pada Android — Pemrograman Mobile.

**Identitas Mahasiswa:**
- **Nama:** Tengku Ina Nazwa Safina
- **NPM:** 2409020231
- **Mata Kuliah:** Pemrograman Mobile
- **Dosen Pengampu:** Mhd. Iqbal Pradipta, S.Si., M.Kom.

## Tentang Aplikasi

Aplikasi Android berbasis bahasa Kotlin yang dirancang untuk mendemonstrasikan perpindahan halaman serta pertukaran data antar-tiga layar menggunakan mekanisme *Intent*.

## Fitur Utama

- **MainActivity (Halaman Input):** Berisi formulir pengisian data diri (Nama, NIM, dan Program Studi) yang dilengkapi pengecekan agar tidak ada kolom yang terlewat.
- **DetailActivity (Halaman Tampil):** Menampilkan rincian biodata yang dikirim dari halaman sebelumnya, lengkap dengan opsi untuk mengubah data atau membagikannya ke aplikasi lain.
- **EditActivity (Halaman Ubah):** Memungkinkan pembaruan data nama dan program studi, lalu mengembalikan data terbaru ke halaman detail via *Activity Result API*.
- **Berbagi Data (Implicit Intent):** Fitur *Bagikan* yang memunculkan pilihan aplikasi eksternal untuk mengirim ringkasan profil mahasiswa.

## Teknologi & Konsep yang Diterapkan

- Implementasi **Explicit Intent** (antar-layar internal) dan **Implicit Intent** (berbagi ke luar aplikasi).
- Pengiriman serta penerimaan data menggunakan `extras` dengan *constant* sebagai kunci kontrak (*contract key*).
- Pengelolaan hasil kembalian layar memakai **Activity Result API** (`registerForActivityResult`, `setResult`, dan `finish`).
- Pencegahan *crash* saat tidak ada aplikasi tujuan dengan blok `ActivityNotFoundException`.
- Pengaturan keamanan `android:exported="false"` bagi layar internal.
- Akses komponen tampilan secara aman menggunakan **View Binding**.

## Skenario Pengujian

Seluruh alur fungsionalitas telah melewati tahap uji coba, meliputi:
- Pengecekan input kosong pada formulir.
- Fungsi tombol *Simpan*, *Batal*, navigasi *Back*, serta tombol *Bagikan*.
- Ketahanan tampilan dan data saat orientasi layar berubah (rotasi).

## Panduan Menjalankan Proyek

1. Buka folder proyek ini melalui **Android Studio**.
2. Biarkan proses sinkronisasi **Gradle** berjalan hingga tuntas.
3. Siapkan perangkat uji (hubungkan ponsel Android dengan *USB Debugging* menyala, atau jalankan *Emulator*).
4. Tekan ikon **Run** untuk memasang dan membuka aplikasi.

<img src="output1-Biodata2Layar.png" width="250">
<img src="output2-Biodata2Layar.png" width="250">
<img src="output3-Biodata2Layar.png" width="250">