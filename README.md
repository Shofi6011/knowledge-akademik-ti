# Knowledge Akademik TI

Sistem knowledge base dan chatbot informasi akademik untuk mahasiswa Jurusan Teknologi Informasi, Politeknik Negeri Lampung (Polinela).

Project ini dikembangkan sebagai aplikasi web berbasis PHP Native dengan pengelolaan konten akademik melalui dashboard admin.

## Tujuan Pengembangan

- Memusatkan informasi akademik yang sering dicari mahasiswa.
- Menyediakan fitur pencarian dan chatbot berbasis knowledge base.
- Mendemonstrasikan autentikasi admin, CRUD, statistik, dan integrasi database.
- Menjadi project portofolio untuk kebutuhan PKL, pekerjaan, CV, dan LinkedIn.

## Fitur Utama

- **Beranda:** Statistik dan kategori informasi akademik.
- **Eksplorasi Artikel:** Penelusuran artikel berdasarkan kategori.
- **Pencarian:** Pencarian pertanyaan dan jawaban.
- **Chatbot Akademik:** Keyword matching dan tokenization.
- **Riwayat Chat:** Menyimpan riwayat sesi chat.
- **Feedback:** Like/dislike dan pencatatan pertanyaan yang belum terjawab.
- **Login Admin:** Autentikasi menggunakan `password_verify()` dan proteksi session.
- **Dashboard Admin:** Statistik dan pengelolaan knowledge base.
- **CRUD Knowledge Base:** Pengelolaan artikel dan keywords.
- **Integrasi Groq API:** Opsional melalui environment variable atau file `.env` lokal.

## Teknologi yang Digunakan

| Teknologi | Keterangan |
|---|---|
| PHP 8.0+ | Backend |
| MySQL 8.0+ / MariaDB | Database |
| HTML5 | Struktur halaman |
| CSS3 | Styling |
| JavaScript Vanilla | Interaksi frontend |
| PDO | Koneksi database |
| Fetch API / AJAX | Komunikasi asynchronous |
| XAMPP | Local development |
| phpMyAdmin | Pengelolaan database |
| Groq API | Opsional untuk fitur AI |

## Struktur Folder

```text
knowledge-akademik-ti/
├── admin/
│   ├── Dashboard, login, dan CRUD knowledge base
├── assets/
│   ├── CSS, JavaScript, dan gambar
├── chatbot/
│   ├── UI chatbot dan endpoint AJAX
├── config/
│   ├── Koneksi database, helper, dan konfigurasi API
├── database/
│   └── Seed data tambahan untuk demo
├── knowledge/
│   └── Daftar artikel knowledge base
├── pages/
│   └── Kategori dan pencarian
├── database.sql
├── index.php
└── README.md
```

## Persyaratan Sistem

- Windows
- XAMPP
- Apache aktif
- MySQL atau MariaDB aktif
- PHP 8.0 atau lebih baru
- Browser modern

## Instalasi

1. Install dan jalankan XAMPP.
2. Aktifkan Apache dan MySQL.
3. Salin folder project ke direktori `C:\xampp\htdocs\`.
4. Import database melalui phpMyAdmin menggunakan file `database.sql`.
5. Sesuaikan konfigurasi koneksi database.
6. Buka browser dan akses:

```text
http://localhost/knowledge-akademik-ti/
```

## Catatan

Groq API key hanya diperlukan apabila fitur AI digunakan. Simpan konfigurasi API secara lokal dan jangan mengunggah API key ke repository publik.
