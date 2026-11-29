# Penerapan Teknik Data Wrangling pada Data Produksi Tanaman Sayuran Provinsi Sumatera Selatan Tahun 2023

## Deskripsi Proyek

Proyek ini merupakan Tugas Besar mata kuliah Komputasi Statistika yang membahas penerapan teknik **Data Wrangling** pada data produksi tanaman sayuran di Provinsi Sumatera Selatan tahun 2023.

Penelitian ini berfokus pada proses pembersihan, transformasi, pengolahan, dan visualisasi data untuk meningkatkan kualitas dataset agar lebih terstruktur, konsisten, dan siap digunakan dalam analisis statistik.

## Tujuan

- Mengidentifikasi permasalahan pada dataset produksi tanaman sayuran.
- Melakukan pembersihan dan penanganan missing values.
- Menyeragamkan struktur dan tipe data.
- Membentuk variabel baru untuk mendukung analisis.
- Melakukan reshaping dan agregasi data.
- Menyajikan informasi melalui visualisasi data.

## Dataset

Dataset yang digunakan bersumber dari Badan Pusat Statistik (BPS), dengan judul:

*Produksi Tanaman Sayuran Menurut Kabupaten/Kota dan Jenis Tanaman di Provinsi Sumatera Selatan, 2023.*

Sumber data: [BPS Provinsi Sumatera Selatan](https://sumsel.bps.go.id/id/statisticstable/3/ZUhFd1JtZzJWVVpqWTJsV05XTllhVmhRSzFoNF FUMDkjMw%3D%3D/produksi-tanaman-sayuran-menurut-kabupaten-kota-dan-jenis-tanaman-di-provinsi-sumatera-selatan--2023.html?year=2023)

## Metodologi

Tahapan pengolahan data yang dilakukan meliputi:

1. **Data Cleaning** – Menghapus baris non-data dan menangani nilai yang hilang.
2. **Data Transformation** – Mengubah tipe data dan menyeragamkan nama variabel.
3. **Feature Creation** – Membentuk variabel total produksi, total cabai, persentase kontribusi cabai, dan total jamur.
4. **Sorting** – Mengurutkan wilayah berdasarkan total produksi.
5. **Recoding** – Mengelompokkan tingkat produksi dan tipe wilayah.
6. **Reshaping** – Mengubah struktur data dari format wide menjadi long.
7. **Aggregation** – Menghitung total produksi berdasarkan komoditas.
8. **Data Visualization** – Menyajikan hasil pengolahan melalui grafik.

## Tools & Technologies

- R
- RStudio
- R Markdown
- Tidyverse
- Readr
- Dplyr
- Tidyr
- Ggplot2

## Hasil Proyek

Hasil pengolahan data mencakup:

- Dataset yang telah melalui proses pembersihan.
- Variabel turunan untuk analisis produksi sayuran.
- Pengurutan wilayah berdasarkan total produksi.
- Pengelompokan tingkat produksi dan tipe wilayah.
- Agregasi produksi berdasarkan komoditas.
- Visualisasi distribusi produksi sayuran di Sumatera Selatan.

## Struktur Repository

```text
├── dataset/
├── src/
├── report/
├── poster/
├── presentation/
├── references/
└── README.md
```

## Cara Menjalankan Proyek

1. Pastikan R dan RStudio sudah terpasang.
2. Unduh atau clone repository ini.
3. Buka file R Markdown pada folder `src/`.
4. Pastikan dataset tersedia pada folder `dataset/`.
5. Instal package yang diperlukan jika belum tersedia.
6. Jalankan proses Knit melalui RStudio untuk menghasilkan laporan HTML.

## Anggota Kelompok

| Nama | NIM |
|---|---|
| Aditya Taufiqurrohman | 123450032 |
| Nurul Izzah Istiqomah | 123450054 |
| Fathya Intami Gusda | 123450095 |
| Cindy Laura Manik | 123450112 |

## Kontribusi Anggota

Proyek ini dikerjakan secara berkelompok dengan pembagian tugas pada bagian pemrograman, penyusunan laporan, penyuntingan video, dan pembuatan poster.

## Mata Kuliah

**Komputasi Statistika**  
Program Studi Sains Data  
Institut Teknologi Sumatera (ITERA)
