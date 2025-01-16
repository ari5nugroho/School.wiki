### Pendahuluan

Aplikasi School Management System adalah aplikasi berbasis Windows Forms (.NET Framework) yang dirancang untuk mempermudah manajemen data sekolah. Panduan ini memberikan langkah-langkah instalasi dan konfigurasi untuk menjalankan aplikasi dengan database SQLite di lingkungan Windows.

### Persyaratan Sistem

Sebelum memulai instalasi, pastikan sistem Anda memenuhi persyaratan berikut:

1. Sistem Operasi
Windows 10/11 (64-bit).
2. Perangkat Lunak yang Dibutuhkan
   * Microsoft Visual Studio (edisi Community atau lebih tinggi).
     > Disarankan versi terbaru dengan workload .NET Desktop Development diinstal.
   * .NET Framework versi 4.8 atau lebih tinggi.
   * SQLite Database Browser (opsional, untuk melihat data secara manual).
   * Git (untuk meng-clone repository).
3. Dependensi Tambahan
   * Library GUI tambahan: GunaUI untuk desain antarmuka.

### Proses Instalasi

Langkah 1: Clone Repository

* Buka Command Prompt atau PowerShell.
* Jalankan perintah berikut untuk mengunduh kode sumber:

git clone https://github.com/ari5nugroho/School.git

cd School

Langkah 2: Buka Proyek di Visual Studio

* Buka Microsoft Visual Studio.
* Pilih Open a project or solution dan arahkan ke folder School.
* Pilih file School.sln untuk membuka proyek.

Langkah 3: Instalasi GunaUI

* Di Visual Studio, buka Tools > NuGet Package Manager > Manage NuGet Packages for Solution....
* Cari dan instal paket Guna.UI2.WinForms dari tab Browse.

Langkah 4: Setup Database SQLite

* SQLite sudah terintegrasi dengan proyek. Pastikan file database (database.db) berada di folder proyek.
* Jika Anda perlu melihat atau mengedit data:
  * Unduh dan instal SQLite Database Browser.
  * Buka file database.db menggunakan SQLite Browser.

Langkah 5: Jalankan Aplikasi

* Pilih proyek utama (School) sebagai Startup Project.
* Klik Start atau tekan F5 untuk menjalankan aplikasi.

### Troubleshooting
Jika Anda menghadapi masalah selama instalasi atau menjalankan aplikasi:

* Masalah dependensi:

  Pastikan semua paket NuGet telah terinstal dengan benar. Klik kanan pada proyek > Manage NuGet Packages > Restore NuGet Packages.

* Database tidak ditemukan:

  Pastikan file database.db berada di folder proyek. Jika hilang, buat database baru dengan struktur tabel yang sesuai.

* Kesalahan Visual Studio:

  Periksa apakah Anda menggunakan versi Visual Studio yang kompatibel dengan .NET Framework 4.8.
