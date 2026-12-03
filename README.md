# Article Parse Hallo Depok

Kumpulan skrip PHP sederhana (tanpa database maupun Composer) untuk mem-parsing dan memformat artikel HTML melalui formulir web berbasis TinyMCE dan Bootstrap.

## Halaman Tersedia

- `/index.php` — Parser artikel utama
- `/blog.php` — Format artikel blog
- `/auto.php` — Mode parsing otomatis
- `/alter.php` — Mode parsing alternatif
- `/parser.php` — Utilitas parser artikel

Semua halaman menerima input melalui field POST `article`.

## Cara Menjalankan

Jalankan PHP built-in server dari root repositori:

```bash
php -S 127.0.0.1:8000 -t .
```

Lalu buka `http://127.0.0.1:8000/index.php` di browser.
