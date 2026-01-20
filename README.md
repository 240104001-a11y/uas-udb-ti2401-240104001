# Clickjacking Vulnerability Checker

Aplikasi web berbasis Python Flask untuk memeriksa apakah sebuah website rentan terhadap serangan **Clickjacking**.

## 📋 Deskripsi

Clickjacking adalah teknik serangan di mana penyerang memanipulasi tampilan halaman web menggunakan iframe untuk mengelabui pengguna agar mengklik elemen yang tidak mereka sadari.

Aplikasi ini melakukan pengecekan dengan menganalisis HTTP Header berikut:
- **X-Frame-Options**
- **Content-Security-Policy (frame-ancestors)**

## ⚙️ Teknologi yang Digunakan

- Python 3.12
- Flask
- Gunicorn
- Docker
- Docker Compose

## 📁 Struktur Project


