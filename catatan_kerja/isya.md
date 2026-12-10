# Catatan Kerja Isya

## Tugas
Bertanggung jawab pada Bagian A, yaitu pemetaan terminologi klinis menggunakan SNOMED CT dan pemetaan obat menggunakan KFA (Kamus Farmasi dan Alat Kesehatan).

## Progres
1. Melakukan pemeriksaan dan pencocokan istilah klinis berdasarkan data kasus pasien menggunakan SNOMED CT.
2. Mengidentifikasi istilah yang sesuai dengan kondisi klinis pada masing-masing kasus.
3. Melakukan pemetaan nama obat ke dalam kode KFA berdasarkan nama, bentuk sediaan, dan kekuatan obat.
4. Mengisi data pemetaan obat pada `data/workbook/KFA.csv` untuk kasus A-01, A-02, dan A-03.
5. Melakukan pemeriksaan ulang hasil pemetaan KFA pada kasus A-07 dan A-08.
6. Mencatat sumber referensi dan keterangan hasil pemetaan untuk memudahkan proses verifikasi.

## Kendala
1. Terdapat beberapa nama obat dengan penulisan, merek, dan bentuk sediaan yang berbeda sehingga perlu dilakukan pencocokan lebih teliti.
2. Beberapa kode KFA masih memerlukan verifikasi ulang melalui KFA Browser.
3. Pencocokan istilah klinis perlu memperhatikan kesesuaian makna agar tidak hanya berdasarkan kemiripan nama.

## Catatan
Pemetaan SNOMED CT dan KFA dilakukan berdasarkan data kasus pasien fiktif. Setiap istilah dan kode perlu diperiksa kembali kesesuaiannya dengan sumber terminologi resmi sebelum digunakan dalam integrasi sistem Mini-EMR. Hasil pekerjaan didokumentasikan dalam workbook proyek untuk mendukung proses pengolahan data selanjutnya.
