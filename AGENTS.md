# Aturan untuk Semua AI Agent di Repository

**Proyek:** Capstone 5 Mini-EMR  
**Kelompok:** KHI501

## Anggota Kelompok dan Pembagian Peran

| No. | Nama | NIM | Peran |
|---|---|---|---|
| 1 | Isya Syilviana Putri | 20240306001 | A - SNOMED CT dan KFA |
| 2 | Sabrina Tasya Rahmadani | 20240306037 | B - ICD-10, ICD-9-CM dan Audit Coding AI |
| 3 | Alfath Muhammad Yuhyinnufus | 20240306023 | C - LOINC, Model Data dan FHIR |
| 4 | Dinar Alifia Nurshabrina | 20240306035 | D + E - INA-CBG, Klaim, Keamanan dan Kualitas |

## 1. Aturan Data

- SEMUA data yang digunakan dalam proyek ini harus bersifat FIKTIF.
- Gunakan hanya data dari folder `data/cases/`, `data/workbook/`, dan file `data/identities.csv`.
- Jangan membuat pasien, nama, atau NIK tambahan di luar data kasus fiktif yang telah disediakan.
- Dilarang menggunakan data pasien asli.

## 2. Aturan Pengodean Medis

- Gunakan hanya kode yang tersedia di file dalam folder `data/workbook/`.
- Dilarang membuat atau mengubah kode medis berdasarkan perkiraan sendiri.
- ICD-10 yang digunakan adalah ICD-10 WHO, bukan ICD-10-CM.
- Kode tindakan menggunakan ICD-9-CM.
- Untuk mencari dan memverifikasi kode obat serta alat kesehatan, gunakan KFA Browser SATUSEHAT: https://satusehat.kemkes.go.id/kfa-browser/

### URL Sistem Koding FHIR

- SNOMED CT: `http://snomed.info/sct`
- ICD-10 WHO: `http://hl7.org/fhir/sid/icd-10`
- ICD-9-CM: `http://hl7.org/fhir/sid/icd-9-cm`
- LOINC: `http://loinc.org`
- UCUM: `http://unitsofmeasure.org`
- KFA: `http://sys-ids.kemkes.go.id/kfa`

## 3. Aturan Keamanan

- API Key dan informasi rahasia lainnya hanya boleh disimpan dalam file `.env`.
- Dilarang menampilkan, mencatat, mengunggah, atau membagikan informasi rahasia.
- Jangan menampilkan Authorization Header atau token akses.
- Samarkan token dan informasi sensitif dalam log server.
- Jangan pernah mengunggah file `.env` asli ke GitHub.

## 4. Aturan Pengerjaan

- Satu issue dikerjakan dalam satu branch dan Pull Request (PR).
- Sebelum melakukan perubahan, AI agent harus menjelaskan rencana pengerjaan dan menunggu persetujuan terlebih dahulu.
- Setiap PR harus mencantumkan:
  - Situation: masalah atau kebutuhan yang ingin diselesaikan.
  - Action: perubahan atau tindakan yang dilakukan.
  - Result: hasil yang diharapkan atau diperoleh.
  - Pemeriksaan dan pengujian yang sudah dilakukan.
  - Hal-hal yang belum diuji.
- Jangan menambahkan fitur di luar ruang lingkup yang tercantum dalam `docs/PRD.md`.
- Jangan menghapus atau menimpa hasil pekerjaan anggota lain tanpa persetujuan.
- Setiap PR harus diperiksa anggota kelompok lain sebelum digabungkan ke branch `main`.

## 5. Teknologi dan Aplikasi

- Code Editor: Visual Studio Code (VS Code).
- Bahasa pemrograman: Python.
- Framework: Flask.
- Database: SQLite.
- Alat pengujian: Pytest.
- Perintah menjalankan aplikasi: `python app.py`.
- Perintah pengujian: `pytest`.

Catatan: Teknologi dan perintah di atas merupakan usulan awal dan harus disetujui kelompok serta disesuaikan dengan struktur aplikasi yang benar-benar dibuat.

## 6. Ketentuan Umum

- Jelaskan perubahan penting sebelum mulai mengerjakannya.
- Jangan mengubah file di luar kebutuhan tugas.
- Pastikan dokumentasi sesuai dengan kondisi aplikasi sebenarnya.
- Laporkan kesalahan, keterbatasan, dan hasil pengujian secara jujur.
- Anggota kelompok bertanggung jawab memeriksa dan menyetujui hasil pekerjaan AI agent.
