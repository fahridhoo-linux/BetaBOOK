# KampusLapak - Persiapan MySQL

Proyek ini disiapkan agar Prisma menggunakan MySQL.

## Perubahan yang dilakukan
- `prisma/schema.prisma`: provider diubah menjadi `mysql`.
- `.env.example`: contoh `DATABASE_URL` diubah ke format MySQL XAMPP.
- Migrasi SQL PostgreSQL asli dipindahkan ke `prisma/migrations_postgresql_backup/` sebagai arsip. Jangan jalankan migrasi tersebut pada MySQL.

## Langkah setelah membuka proyek
1. Jalankan MySQL dari XAMPP Control Panel.
2. Buka phpMyAdmin (`http://localhost/phpmyadmin`).
3. Buat database kosong bernama `kampuslapak`.
4. Salin `.env.example` menjadi `.env` (atau edit `.env` yang sudah ada) dan pastikan:
   `DATABASE_URL="mysql://root:@localhost:3306/kampuslapak"`
   Jika akun MySQL root memiliki password, masukkan password itu setelah `root:`.
5. Di terminal pada folder proyek jalankan:
   `npx prisma migrate dev --name init_mysql`
6. Lalu jalankan:
   `npx prisma generate`
7. Jalankan aplikasi:
   `npm run dev`

Catatan: migrasi PostgreSQL bawaan tidak kompatibel dengan MySQL, jadi perintah migrate dev di atas akan membuat migrasi MySQL baru dari `schema.prisma`. Ini membuat tabel, bukan mengimpor data PostgreSQL lama.
