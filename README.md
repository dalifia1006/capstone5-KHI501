
# Capstone 5: Dari Kasus ke Klaim

## Informasi Proyek
- Nama Proyek: Capstone 5 Mini-EMR
- Kelompok: KHI501
- Program Studi: D-III Rekam Medis dan Informasi Kesehatan
- Universitas: Universitas Esa Unggul
- Semester: Ganjil 2026/2027
- Periode: Minggu 9–14

## Deskripsi Proyek
Proyek ini bertujuan untuk mengembangkan sistem Mini-EMR
(Electronic Medical Record) menggunakan 10 kasus pasien fiktif.

Proyek mencakup proses pengkodean diagnosis dan tindakan,
pemetaan terminologi kesehatan, pembuatan bundel FHIR,
integrasi dengan server uji SATUSEHAT, serta persiapan
lembar klaim INA-CBG.

Seluruh data yang digunakan dalam proyek ini adalah data fiktif.

## Tujuan Proyek
1. Melakukan pengkodean diagnosis dan tindakan.
2. Melakukan pemetaan terminologi kesehatan.
3. Membuat bundel FHIR sesuai standar.
4. Mengembangkan aplikasi Mini-EMR.
5. Melakukan pengujian dan audit keamanan.
6. Menyiapkan lembar klaim INA-CBG.

## Anggota Kelompok dan Pembagian Tugas

## Anggota Kelompok dan Pembagian Peran

| Nama | NIM | Peran |
|---|---|---|
| Isya Syilviana Putri | 20240306001 | A - SNOMED CT dan KFA |
| Sabrina Tasya Rahmadani | 20240306037 | B - ICD-10, ICD-9-CM dan audit coding AI |
| Alfath Muhammad Yuhyinnufus | 20240306023 | C - LOINC, model data dan FHIR |
| Dinar Alifia Nurshabrina | 20240306035 | D + E - INA-CBG, klaim, keamanan dan kualitas |

## Struktur Repository
- AGENTS.md
- README.md
- .gitignore
- .env.example
- data/
- docs/
- audit/
- fhir/
- app/
- klaim/
- log/
- worklog/

## Teknologi yang Digunakan
- [Bahasa pemrograman]
- [Framework]
- [Database]
- FHIR R4
- GitHub

## Aturan Proyek
- Seluruh data wajib menggunakan data fiktif.
- Dilarang menggunakan data pasien asli.
- Setiap perubahan kode harus melalui Pull Request.
- Setiap pekerjaan harus diperiksa sebelum digabungkan ke main.
- Jangan mengunggah token, password, atau API key ke GitHub.

## Status Pengerjaan
Proyek dimulai pada Minggu ke-9 dan diselesaikan
hingga Minggu ke-14.

## Dokumentasi
Dokumentasi proyek tersedia di folder `docs/`.
