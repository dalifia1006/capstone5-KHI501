# Capstone 5: Dari Kasus ke Klaim

## Informasi Proyek

- **Nama Proyek:** Capstone 5 Mini-EMR
- **Kode Kelompok:** KHI501
- **Program Studi:** D-III Rekam Medis dan Informasi Kesehatan
- **Universitas:** Universitas Esa Unggul
- **Semester:** Ganjil 2026/2027
- **Periode:** Minggu 9–14

## Deskripsi Proyek

Proyek ini bertujuan untuk mengembangkan sistem Mini-EMR (*Electronic Medical Record*) menggunakan 10 kasus pasien fiktif.

Proyek mencakup proses pengkodean diagnosis dan tindakan, pemetaan terminologi kesehatan, pembuatan bundel FHIR, integrasi dengan server uji SATUSEHAT, serta persiapan lembar klaim INA-CBG.

Seluruh data yang digunakan dalam proyek ini merupakan data fiktif dan hanya digunakan untuk keperluan pembelajaran.

## Tujuan Proyek

1. Melakukan pengkodean diagnosis dan tindakan.
2. Melakukan pemetaan terminologi kesehatan.
3. Membuat bundel FHIR sesuai standar.
4. Mengembangkan aplikasi Mini-EMR.
5. Melakukan pengujian dan audit keamanan.
6. Menyiapkan lembar klaim INA-CBG.

## Anggota Kelompok dan Pembagian Peran

| No. | Nama | NIM | Peran |
|---|---|---|---|
| 1 | Isya Syilviana Putri | 20240306001 | A - SNOMED CT dan KFA |
| 2 | Sabrina Tasya Rahmadani | 20240306037 | B - ICD-10, ICD-9-CM dan Audit Coding AI |
| 3 | Alfath Muhammad Yuhyinnufus | 20240306023 | C - LOINC, Model Data dan FHIR |
| 4 | Dinar Alifia Nurshabrina | 20240306035 | D + E - INA-CBG, Klaim, Keamanan dan Kualitas |

## Struktur Repository

Repository ini memiliki struktur folder sebagai berikut:

- `AGENTS.md` - Aturan pengerjaan dan penggunaan AI.
- `README.md` - Informasi dan dokumentasi utama proyek.
- `.gitignore` - Daftar file yang tidak boleh dilacak Git.
- `.env.example` - Contoh konfigurasi environment tanpa nilai rahasia.
- `data/` - Data kasus dan workbook pengkodean.
- `docs/` - Dokumentasi proyek.
- `audit/` - Hasil audit pengkodean AI.
- `fhir/` - Bundel FHIR dan hasil validasi.
- `app/` - Source code aplikasi Mini-EMR.
- `klaim/` - Dokumen dan lembar klaim INA-CBG.
- `log/` - Log aktivitas dan komunikasi server.
- `catatan_kerja/` - Catatan kerja AI masing-masing anggota.

## Teknologi yang Digunakan

- Bahasa pemrograman: [Ditentukan kemudian]
- Framework: [Ditentukan kemudian]
- Database: [Ditentukan kemudian]
- FHIR R4
- Git dan GitHub

## Aturan Proyek

1. Seluruh data wajib menggunakan data fiktif.
2. Dilarang menggunakan data pasien asli.
3. Setiap perubahan kode harus melalui Pull Request.
4. Setiap pekerjaan harus diperiksa oleh anggota kelompok sebelum digabungkan ke branch `main`.
5. Jangan mengunggah token, password, API key, atau informasi rahasia lainnya ke GitHub.
6. Setiap kode diagnosis, tindakan, dan terminologi harus memiliki sumber referensi.
7. Setiap anggota wajib membuat catatan kerja AI pribadi.

## Status Pengerjaan

Proyek dimulai pada Minggu ke-9 dan direncanakan selesai pada Minggu ke-14.

Status pengerjaan akan diperbarui sesuai perkembangan setiap minggu.

## Dokumentasi

Dokumentasi proyek, panduan pengerjaan, model data, dan informasi pendukung lainnya tersedia di dalam folder `docs/`.
