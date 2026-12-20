# Praktikum 11 - Laravel Routing, Otentikasi, dan Rate Limiting (E-Commerce)

Project ini dibuat untuk memenuhi tugas **Praktikum 11** menggunakan framework **Laravel**. Project ini merupakan pengembangan dari aplikasi e-commerce sebelumnya dengan menambahkan fitur **otentikasi** (registrasi, login, dan logout) menggunakan **Laravel Breeze**, **rate limiting** pada fitur login, serta perlindungan halaman CRUD kategori dan produk menggunakan **middleware**.

## Identitas

- **Nama** : Yuli Andriani
- **NIM** : 2511501042
- **Mata Kuliah** : Pemrograman Fullstack

## Fitur

- Registrasi dan login pengguna menggunakan Laravel Breeze
- Halaman dashboard yang tampil setelah login berhasil
- Rate limiting pada login: setelah gagal login lebih dari 5 kali berturut-turut, pengguna diblokir sementara dan muncul pesan batas waktu tunggu
- Middleware `auth` untuk melindungi halaman CRUD kategori (`/categories`) dan produk (`/products`)
- Tombol logout pada navigasi yang sejajar dengan nama pengguna yang sedang login

## Teknologi yang Digunakan

- PHP
- Laravel
- Laravel Breeze (Blade & Tailwind CSS)
- Composer
- Node.js & NPM (Vite)
- MySQL (via Laragon)
- Git & GitHub

## Kebutuhan Sistem

Pastikan sudah terpasang:

- PHP 8.2 atau lebih baru
- Composer
- Node.js & NPM
- MySQL
- Laragon

## Cara Menjalankan Project

1. Clone repository:

   ```bash
   git clone https://github.com/andrianiyuli969-sys/praktikum-11_Laravel_Routing_Otentikasi_Rate-Limiting.git
   cd praktikum-11_Laravel_Routing_Otentikasi_Rate-Limiting
   ```

2. Install dependensi PHP:

   ```bash
   composer install
   ```

3. Salin file environment dan buat application key:

   ```bash
   copy .env.example .env
   php artisan key:generate
   ```

4. Atur koneksi database pada file `.env`, lalu buat database dengan nama yang sama (misalnya lewat phpMyAdmin atau HeidiSQL di Laragon):

   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=nama_database
   DB_USERNAME=root
   DB_PASSWORD=
   ```

5. Jalankan migrasi untuk membuat tabel, termasuk tabel pengguna:

   ```bash
   php artisan migrate
   ```

6. Install dependensi front-end dan jalankan Vite:

   ```bash
   npm install
   npm run dev
   ```

   Jika PowerShell menolak perintah `npm`, gunakan `npm.cmd install` dan `npm.cmd run dev`.

7. Pada terminal baru, jalankan server Laravel:

   ```bash
   php artisan serve
   ```

8. Buka `http://127.0.0.1:8000` di browser.

## Halaman Aplikasi

| Halaman | URL | Keterangan |
|---|---|---|
| Registrasi | `/register` | Membuat akun baru |
| Login | `/login` | Masuk ke sistem |
| Dashboard | `/dashboard` | Tampil setelah login berhasil |
| Kategori | `/categories` | CRUD kategori (wajib login) |
| Produk | `/products` | CRUD produk (wajib login) |

Pengguna yang belum login dan mencoba membuka `/categories` atau `/products` akan diarahkan ke halaman login.

## Struktur Folder Utama

| Folder / File | Keterangan |
|---|---|
| `app/Http/Controllers/Auth/` | Controller autentikasi bawaan Breeze |
| `app/Http/Requests/Auth/LoginRequest.php` | Validasi login dan rate limiting |
| `app/Models/` | Model `User`, `Category`, dan `Product` |
| `database/migrations/` | File migrasi tabel database |
| `resources/views/auth/` | Tampilan login dan registrasi |
| `resources/views/layouts/navigation.blade.php` | Navigasi, termasuk tombol logout |
| `resources/views/categories/` dan `products/` | Tampilan CRUD kategori dan produk |
| `routes/web.php` | Route aplikasi, dilindungi middleware `auth` |
| `routes/auth.php` | Route autentikasi dari Breeze |
| `public/` | Entry point aplikasi dan aset publik |

## Catatan

- File `.env`, folder `vendor/`, dan `node_modules/` tidak disertakan di repository ini (sengaja di-ignore oleh Git). Gunakan langkah pada bagian **Cara Menjalankan Project** untuk menyiapkannya.
