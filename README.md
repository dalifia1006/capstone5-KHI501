# Capstone 5 – From Case to Claim
## Kelompok KHI501

### Anggota Kelompok
1. Isya Syilviana Putri — 20240306001
2. Sabrina Tasya Rahmadani — 20240306037
3. Dinar Alifia Nurshabrina — 20240306035
4. Alfath Muhammad Yuhyinnufus — 20240306023

## Deskripsi
Repository ini digunakan untuk pengerjaan Capstone 5 kelompok KHI501. Seluruh isi proyek dikembangkan berdasarkan panduan resmi Capstone, dokumen kasus fiktif dari dosen, dan arahan dosen pembimbing.

## Struktur Repository
- `data/cases/`: dokumen sumber 10 kasus fiktif dan register kasus.
- `coding/`: hasil coding ICD-10, ICD-9-CM, SNOMED CT, LOINC, dan KFA.
- `audit/`: audit coding, ringkasan, dan log audit.
- `fhir/`: dokumentasi, FHIR Bundle per kasus, dan hasil validasi.
- `app/`: source code dan screenshot aplikasi Mini-EMR.
- `claims/`: template, data, dan validasi klaim.
- `tests/`: skenario dan hasil pengujian.
- `docs/`: dokumentasi metodologi, alur, desain sistem, dan laporan akhir.
- `worklog/`: logbook dan catatan rapat.
- `logs/server/`: dokumentasi log server.

## Aturan Pengelolaan Data
1. Dokumen kasus asli dari dosen disimpan tanpa perubahan.
2. Jangan mengarang diagnosis, prosedur, hasil pemeriksaan, obat, atau kode terminologi.
3. Setiap kode harus memiliki sumber rujukan dan status verifikasi.
4. Data yang belum diperiksa diberi status PENDING.
5. Jangan memasukkan data pasien nyata, password, token, atau informasi rahasia.
6. FHIR Bundle dan data klaim hanya dinyatakan selesai setelah validasi.

## Status Proyek
Struktur awal repository telah disiapkan. Pengisian data kasus dan hasil coding menunggu dokumen sumber resmi dari dosen.
