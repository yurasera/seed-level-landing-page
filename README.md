# Product Requirements Document (PRD)

# Flashsoft Indonesia Landing Page (HTML & CSS)

## 1. Ringkasan Produk

Flashsoft Indonesia Landing Page adalah website company profile sederhana yang bertujuan memperkenalkan Flashsoft Indonesia sebagai penyedia layanan software development dan pelatihan programming.

Project ini dibuat sebagai latihan HTML dan CSS sehingga seluruh konten bersifat statis tanpa database maupun backend.

---

# 2. Tujuan Project

## Tujuan Pembelajaran

Melatih kemampuan:

* Semantic HTML
* CSS Layout
* Flexbox
* CSS Grid
* Responsive Design
* Struktur Website Modern

## Tujuan Website

* Memperkenalkan Flashsoft Indonesia
* Menjelaskan layanan yang tersedia
* Menampilkan portfolio
* Menampilkan testimoni
* Menyediakan informasi kontak

---

# 3. Target User

### Mahasiswa

Mencari tempat belajar coding.

### Fresh Graduate

Meningkatkan skill untuk persiapan kerja.

### Profesional

Belajar teknologi baru.

### Pemilik Bisnis

Mencari jasa pembuatan website atau aplikasi.

---

# 4. Scope MVP

Landing page terdiri dari:

1. Header
2. Hero Section
3. About Section
4. Services Section
5. Portfolio Section
6. Testimonial Section
7. Contact Section
8. Footer

Tidak termasuk:

* Login
* Register
* Database
* Dashboard
* Form submission
* CMS
* Backend API

---

# 5. Struktur Halaman

## Header

Berisi:

* Logo Flashsoft
* Home
* About
* Services
* Portfolio
* Contact

Posisi:

* Sticky Navigation

---

## Hero Section

Headline:

Belajar Coding dan Bangun Software Bersama Flashsoft Indonesia

Deskripsi:

Pelatihan programming dan layanan software development untuk individu maupun bisnis.

Button:

* Lihat Program
* Hubungi Kami

Konten:

* Judul besar
* Deskripsi singkat
* Ilustrasi atau gambar

---

## About Section

Judul:

Tentang Flashsoft Indonesia

Konten:

* Profil singkat perusahaan
* Visi
* Misi

Layout:

2 kolom

* Gambar
* Deskripsi

---

## Services Section

Judul:

Layanan Kami

Card layanan:

### Programming Class

Belajar coding dengan mentor.

### Private Mentoring

Belajar secara personal.

### Website Development

Pembuatan website bisnis.

### Mobile App Development

Pembuatan aplikasi Android dan iOS.

Jumlah card:

4

Layout:

Grid

---

## Portfolio Section

Judul:

Portfolio Project

Menampilkan contoh project.

Isi setiap card:

* Screenshot
* Nama Project
* Deskripsi Singkat

Jumlah:

6 Project

Layout:

CSS Grid

---

## Testimonial Section

Judul:

Apa Kata Mereka?

Isi:

* Foto
* Nama
* Pekerjaan
* Testimoni

Jumlah:

3 Testimoni

Layout:

Card Horizontal

---

## Contact Section

Judul:

Hubungi Kami

Menampilkan:

* Email
* Nomor Telepon
* Alamat
* WhatsApp

Tambahkan tombol:

Hubungi Sekarang

Catatan:

Tombol belum perlu berfungsi.

---

## Footer

Berisi:

* Logo
* Menu Navigasi
* Sosial Media
* Copyright

---

# 6. Responsive Requirements

## Desktop

≥ 1024px

* Multi-column layout
* Grid 3 kolom

## Tablet

768px – 1023px

* Grid 2 kolom

## Mobile

≤ 767px

* Semua section menjadi 1 kolom
* Navigation menjadi hamburger dummy (tanpa JavaScript)

---

# 7. Komponen yang Harus Dibuat

* Navbar
* Button
* Hero
* Card Service
* Card Portfolio
* Card Testimonial
* Contact Card
* Footer

---

# 8. Struktur Folder

project/

├── index.html

├── css/
│   └── style.css

├── images/
│   ├── hero.jpg
│   ├── about.jpg
│   └── portfolio/

└── README.md

---

# 9. Kriteria Selesai

* Menggunakan semantic HTML
* Tidak ada inline CSS
* Responsive di mobile dan desktop
* Menggunakan Flexbox dan CSS Grid
* Semua section tampil rapi
* Lighthouse Performance ≥ 90
* Lighthouse Accessibility ≥ 90
