# Sistem Informasi Keuangan Terintegrasi Terminal Coffee

**Sisi Gelap SisFor** adalah Kelompok 1 (G01), Kelas K01, pada mata kuliah IF3141 Sistem Informasi.

| Nama | NIM |
| --- | --- |
| Audric Y. M. Simatupang | 13524010 |
| Wafiq Hibban Robbany | 13524016 |
| Kloce Paul William Saragih | 13524040 |
| Zeki Amani | 13524082 |
| Vara Azzara Ramli Pulukadang | 13524091 |

## Deskripsi sistem

Sistem ini membantu Terminal Coffee menyatukan pencatatan penjualan, penerimaan outlet, dan biaya dalam Odoo 17 Community. Transaksi dari POS eksternal dapat disinkronkan menjadi jurnal penjualan. Captain mengirim rekap penerimaan harian, lalu Accounting mencocokkannya dengan penjualan POS dan dapat meminta klarifikasi jika terdapat selisih. Tim keuangan juga dapat mencatat pendapatan non-POS dan tagihan pemasok melalui fitur faktur dan tagihan bawaan Odoo.

Cost Control dapat menelusuri data pembelian dan pemakaian bahan, serta membandingkan harga pokok penjualan (HPP) dan omzet antarperiode. Accounting menggunakan buku besar dan menyusun laporan laba rugi serta arus kas bulanan untuk diperiksa oleh Support sebelum diajukan kepada CEO. Sistem menyediakan impor jurnal historis dan membatasi akses berdasarkan peran serta penugasan outlet. Fitur khusus Terminal Coffee dikembangkan dalam add-on `terminal_coffee_finance`. Lingkungan demo memuat data fiktif untuk outlet DU dan Makmur. Integrasi POS dapat dicoba melalui simulator API yang tersedia dalam repositori.

## Menjalankan sistem untuk penilaian

Siapkan Git, Docker dengan Compose v2, dan PowerShell 7. Jalankan perintah berikut dari PowerShell dengan Docker aktif. Panduan menggunakan basis data `odoo_demo` dan mengasumsikan port lokal `8069` tersedia.

### 1. Siapkan repositori dan konfigurasi

```powershell
git clone --branch main https://github.com/wafhr/IF3141-Implementasi-K01-G01.git
Set-Location IF3141-Implementasi-K01-G01
```

```powershell
Copy-Item .env.example .env
```

Buka `.env`, ganti nilai `POSTGRES_PASSWORD` dengan kata sandi PostgreSQL pilihanmu, lalu simpan. Setelah itu, periksa daftar layanan.

```powershell
docker compose config --services
```

Terminal menampilkan dua layanan Compose, yaitu `db` dan `web`.

![Keluaran Docker Compose yang menampilkan layanan db dan web](docs/readme/01-layanan-compose.jpg)

### 2. Pasang add-on dan muat data demo

Jalankan blok ini untuk menyiapkan `odoo_demo`. Kata sandi contoh di bawah berlaku untuk akun fiktif pada instalasi ini dan digunakan kembali pada langkah 4.

```powershell
docker compose up -d --wait db
docker compose run --rm -T --no-deps web odoo -d odoo_demo -i terminal_coffee_finance --without-demo=all --stop-after-init --no-http

$env:TC_DEMO_PASSWORD = 'TerminalCoffeeDemo2026'
Get-Content -Raw .\scripts\load_demo.py | docker compose run --rm -T --no-deps -e TC_DEMO_PASSWORD web odoo shell -d odoo_demo --no-http
Remove-Item Env:TC_DEMO_PASSWORD
```

Setelah pemuatan berhasil, terminal menampilkan pesan `Data demo Terminal Coffee siap` dan daftar nama pengguna.

![Keluaran pemuat data yang mengonfirmasi akun demo Terminal Coffee siap](docs/readme/02-data-demo-siap.jpg)

### 3. Buka halaman masuk Odoo

Jalankan Odoo khusus untuk basis data demo. Setelah layanan siap, buka [halaman masuk Odoo](http://127.0.0.1:8069/web/login).

```powershell
docker compose run --rm -d --no-deps --name terminal-coffee-demo -p 127.0.0.1:8069:8069 web odoo -d odoo_demo --without-demo=all '--db-filter=^odoo_demo$' --no-database-list
```

Tunggu beberapa saat jika Odoo masih memulai. Saat siap, Odoo menampilkan formulir masuk dengan logo Terminal Coffee.

![Halaman masuk Odoo dengan logo Terminal Coffee](docs/readme/03-halaman-masuk.jpg)

### 4. Masuk dan buka Terminal Coffee

Masuk dengan nama pengguna `accounting.demo` dan kata sandi demo pada langkah 2. Buka aplikasi **Terminal Coffee** melalui menu aplikasi. Accounting akan melihat halaman **Rekonsiliasi Penjualan Harian** dengan rekap demo outlet DU dan Makmur. Menu yang tersedia mengikuti peran akun yang digunakan.

![Aplikasi Terminal Coffee setelah masuk sebagai Accounting](docs/readme/04-terminal-coffee.jpg)

## Akun untuk penilaian

Kata sandi semua akun pada tabel ini adalah `TerminalCoffeeDemo2026` jika data dimuat dengan perintah pada langkah 2. Jika kamu mengisi nilai lain saat memuat data, gunakan kata sandi pilihanmu.

| Peran | Nama pengguna |
| --- | --- |
| Captain DU | `captain.du.demo` |
| Captain Makmur | `captain.makmur.demo` |
| Accounting | `accounting.demo` |
| Administrator fungsional Accounting | `admin.accounting.demo` |
| Finance | `finance.demo` |
| Cost Control | `cost.demo` |
| Support | `support.demo` |
| CEO | `ceo.demo` |
| Developer | `developer.demo` |

## Referensi pengujian

- [Skenario F-01 sampai F-08, data masukan, dan hasil yang diharapkan](docs/demo-data/README.md)
- [Panduan integrasi POS dan impor historis](docs/f01-f07.md)
- [Konfigurasi awal dan dokumentasi add-on Terminal Coffee](custom_addons/terminal_coffee_finance/README.md)

Untuk mencoba F-01, jalankan simulator POS dengan `docker compose --profile pos up -d --build mock-pos`, lalu ikuti skenario F-01. Untuk menghentikan lingkungan demo dan menyimpan hasil percobaan, jalankan `docker stop terminal-coffee-demo`, lalu `docker compose --profile pos down`.

## Kesimpulan dan saran

Implementasi ini menghubungkan pencatatan penjualan, pemeriksaan penerimaan outlet, dan penyusunan laporan keuangan dalam satu sistem. Sebelum dipakai untuk operasional, Terminal Coffee dapat menguji koneksi POS dengan sampel transaksi, mencocokkan hasilnya dengan jurnal dan bukti penerimaan, lalu meninjau hak akses setiap peran sesuai pembagian tugas di outlet.
