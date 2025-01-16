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

* Buka Git Bash, Command Prompt atau PowerShell.
* Jalankan perintah berikut untuk mengunduh kode sumber:

> git clone https://github.com/ari5nugroho/School.git

![](https://media-hosting.imagekit.io//c29da71f48144c5c/Screenshot%202025-01-16%20214902.png?Expires=1831647126&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=yaBuo9FvFmI7C0nPtpZgbnp3qHnTrED~jhRapFKQiEG1ddp-SsyocfujVoiCyD5jGXTr-H7Kh9siqeTZY4gbXj~vIjs8ZzsGy3L1oa~87u2fRRuPVZd4FP5~-~YtN8vogZnQFBt0f0YEcNVEpCFQ9qU9nP7Nxl7ODBul37yh~gX4gDdzVedkfBW7kgpRm3G3GDiHo8d0v2vIE4ZsyPEMpRdDENwOnm0W0FmowsI2hDMGiXfp-fpWEWe12Qumn7rCjic8sQHdOVeSLkuGGgrcOL3bJo-XhzBqu2ZhAovCpbcl~BusBqkM610bWUdxbhUnOzJ1tGKzSGqTO-ECm5hFsw__)

Langkah 2: Buka Proyek di Visual Studio

* Buka Microsoft Visual Studio.
* Pilih Open a project or solution dan arahkan ke folder School.
* Pilih file School.sln untuk membuka proyek.

Langkah 3: Instalasi GunaUI

* Di Visual Studio, buka Tools > NuGet Package Manager > Manage NuGet Packages for Solution....
* Cari dan instal paket Guna.UI2.WinForms dari tab Browse.

Langkah 4: Setup Database SQLite

* SQLite sudah terintegrasi dengan proyek. Pastikan file database DbContext.cs (database.db) berada di folder proyek.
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
