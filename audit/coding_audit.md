
# Laporan Audit Pengodean Berbantuan AI

## 1. Tujuan Audit

Audit ini dilakukan untuk memeriksa kesesuaian hasil pengodean diagnosis dan tindakan yang dihasilkan oleh AI dengan hasil pengodean manual berdasarkan sumber referensi yang digunakan.

## 2. Ruang Lingkup Audit

Audit mencakup:
- Pengodean diagnosis menggunakan ICD-10 WHO.
- Pengodean tindakan menggunakan ICD-9-CM.
- Perbandingan hasil pengodean manual dengan hasil pengodean AI.
- Pemeriksaan ketepatan kode berdasarkan sumber referensi.

## 3. Metode Audit

Audit dilakukan melalui tahapan berikut:

1. Melakukan pengodean diagnosis dan tindakan secara manual.
2. Mencatat hasil pengodean manual pada workbook.
3. Meminta bantuan AI untuk menghasilkan kode berdasarkan informasi kasus yang tersedia.
4. Membandingkan hasil pengodean manual dengan hasil pengodean AI.
5. Memeriksa kesesuaian setiap kode dengan sumber referensi.
6. Mencatat kesalahan dan hasil pemeriksaan pada file audit.

## 4. Hasil Audit

| Keterangan | Hasil |
|---|---|
| Jumlah kasus yang diperiksa | [Diisi] |
| Jumlah kode yang dibandingkan | [Diisi] |
| Jumlah kode yang sesuai | [Diisi] |
| Jumlah kode yang tidak sesuai | [Diisi] |
| Jumlah kode yang perlu diperiksa lebih lanjut | [Diisi] |

## 5. Jenis Kesalahan yang Ditemukan

Jenis kesalahan yang diperiksa meliputi:

- Kode tidak sesuai dengan diagnosis atau tindakan.
- Kode kurang spesifik.
- Pemilihan kode tidak sesuai dengan aturan klasifikasi.
- Kesalahan dalam membaca informasi kasus.
- Kode tidak memiliki sumber referensi yang jelas.

Jika tidak ditemukan kesalahan, tuliskan bahwa tidak ditemukan kesalahan berdasarkan pemeriksaan yang telah dilakukan.

## 6. Aturan Pengodean yang Dilanggar

Tuliskan aturan pengodean yang tidak dipenuhi apabila ditemukan kesalahan.

Jika tidak ditemukan pelanggaran, tuliskan bahwa tidak ditemukan pelanggaran berdasarkan hasil pemeriksaan.

## 7. Tindakan Perbaikan

Tuliskan perbaikan yang dilakukan terhadap kode yang tidak sesuai.

Contoh:
- Memeriksa kembali kode berdasarkan ICD-10 WHO.
- Memeriksa kembali kode tindakan berdasarkan ICD-9-CM.
- Memperbaiki kode yang tidak sesuai dengan informasi kasus.
- Memperbarui hasil perbandingan pada ai_codes.csv.

## 8. Kesimpulan

Tuliskan kesimpulan berdasarkan hasil audit, termasuk tingkat kesesuaian hasil pengodean AI dengan hasil pengodean manual.

## 9. Bukti Audit

Bukti audit disimpan dalam:
- data/workbook/icd10.csv
- data/workbook/icd9cm.csv
- audit/ai_codes.csv
- Sumber referensi pengodean yang digunakan.
