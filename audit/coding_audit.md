# LAPORAN AUDIT PENGODEAN BERBANTUAN AI

## 1. Tujuan Audit

Audit ini dilakukan untuk mengetahui kesesuaian hasil pengodean diagnosis dan tindakan yang dihasilkan oleh AI dengan hasil pengodean manual berdasarkan resume medis pasien. Audit bertujuan mengidentifikasi kode yang sesuai, perbedaan kode, kode yang belum tercantum, serta kemungkinan kesalahan dalam proses pengodean.

## 2. Ruang Lingkup Audit

Audit mencakup:
- Pengodean diagnosis menggunakan ICD-10 WHO 2010.
- Pengodean tindakan menggunakan ICD-9-CM.
- Perbandingan hasil pengodean manual dengan hasil pengodean AI.
- Pemeriksaan kesesuaian kode diagnosis utama, diagnosis sekunder, dan tindakan pada 10 resume medis kasus fiktif.
- Identifikasi kode yang berbeda, tidak tercantum, atau memerlukan verifikasi lebih lanjut.

## 3. Metode Audit

Audit dilakukan dengan metode perbandingan (comparative audit), yaitu membandingkan hasil pengodean manual dengan hasil pengodean AI pada setiap kasus.

Tahapan audit:
1. Mengumpulkan 10 resume medis yang telah dikodekan secara manual.
2. Mengumpulkan hasil pengodean diagnosis dan tindakan yang dihasilkan oleh AI.
3. Mengelompokkan kode berdasarkan diagnosis ICD-10 dan tindakan ICD-9-CM.
4. Membandingkan kode manual dan AI pada setiap kasus.
5. Mengidentifikasi kode yang sama, berbeda, belum dicantumkan, atau memerlukan pemeriksaan lebih lanjut.
6. Meninjau kembali perbedaan berdasarkan dokumentasi resume dan pedoman klasifikasi yang digunakan.

## 4. Hasil Audit

Berdasarkan hasil perbandingan terhadap 10 resume medis, diperoleh:

- Jumlah kasus yang diperiksa: 10 kasus.
- Jumlah kode diagnosis pada hasil manual: 27 entri.
- Jumlah kode tindakan pada hasil manual: 35 entri.
- Total entri kode manual: 62 entri.
- Jumlah kode yang dihasilkan AI: 50 entri, terdiri dari 26 kode diagnosis dan 24 kode tindakan.
- Kode diagnosis yang sama secara tertulis antara manual dan AI: 14 entri.
- Kode tindakan yang sama antara manual dan AI: 20 entri.
- Total kecocokan kode secara tertulis: 34 entri.

Dari hasil tersebut, terdapat kode yang belum dicantumkan oleh AI dan beberapa kode yang berbeda antara pengodean manual dengan AI. Perbedaan tersebut masih memerlukan verifikasi untuk menentukan hasil pengodean yang paling tepat.

## 5. Jenis Kesalahan yang Ditemukan

Beberapa perbedaan yang ditemukan dalam perbandingan pengodean manual dan AI meliputi:

1. **Kode diagnosis berbeda:** Pada kasus A-06, kode hipokalemia pada hasil manual tercantum E83.5, sedangkan AI menggunakan E87.6. Kode E87.6 perlu diperiksa karena merupakan kode hipokalemia dalam ICD-10 WHO.
2. **Kode diagnosis utama berbeda:** Pada kasus A-08, hasil manual mencantumkan S52.70, sedangkan AI menggunakan S52.5. Penentuan kode perlu ditinjau berdasarkan dokumentasi fraktur radius dan ulna.
3. **Kode diagnosis tidak tercantum:** Pada kasus A-03, AI belum mencantumkan O82.0 dan Z37.0 yang terdapat pada hasil pengodean manual.
4. **Kode diagnosis tambahan berbeda:** Pada kasus A-09, hasil manual menggunakan I12.0 dan D63.8, sedangkan AI menggunakan N18.5, I10, dan D63.1. Hubungan penyakit ginjal dengan hipertensi serta jenis anemia perlu diperiksa kembali.
5. **Kode diagnosis berbeda:** Pada kasus A-10, hasil manual menggunakan H25.2, sedangkan AI menggunakan H25.8 untuk katarak senilis.
6. **Kode tindakan tidak tercantum:** AI belum mencantumkan beberapa kode pemeriksaan laboratorium 90.59 yang terdapat pada hasil manual.
7. **Kode tindakan tidak lengkap:** Pada kasus A-02, AI hanya mencantumkan 47.01, sedangkan hasil manual juga mencantumkan 88.76, 90.59, dan 45.26.
8. **Kode tindakan tambahan tidak tercantum:** Pada kasus A-10, AI belum mencantumkan kode 99.29 dan 16.21 yang terdapat pada resume.
9. **Kode tindakan yang tidak sesuai dengan daftar manual:** Pada kasus A-01 dan A-04, AI mencantumkan kode 38.93, sedangkan kode tersebut tidak tercantum dalam daftar tindakan pada hasil manual.
10. **Kode tindakan belum lengkap:** Pada kasus A-09, AI belum mencantumkan kode 39.27 untuk AV shunt, 87.44 untuk foto toraks, dan 90.59 untuk pemeriksaan laboratorium darah.

## 6. Aturan Pengodean yang Dilanggar

Perbedaan hasil pengodean menunjukkan beberapa aspek aturan yang perlu diperhatikan kembali, yaitu:

- Ketepatan pemilihan kode berdasarkan Indeks Alfabetis dan Daftar Tabular ICD-10.
- Ketepatan pemilihan kode diagnosis utama dan diagnosis sekunder.
- Penggunaan kode tambahan apabila diwajibkan oleh aturan klasifikasi.
- Ketepatan pemilihan kode berdasarkan lokasi dan jenis penyakit atau cedera.
- Kelengkapan pengodean tindakan berdasarkan seluruh prosedur yang terdokumentasi.
- Ketepatan penggunaan kode ICD-9-CM berdasarkan jenis pemeriksaan dan tindakan yang dilakukan.
- Penggunaan kode yang sesuai dengan versi klasifikasi yang menjadi acuan.

Perbedaan kode belum dapat seluruhnya dinyatakan sebagai pelanggaran aturan sebelum dilakukan verifikasi terhadap buku klasifikasi yang digunakan.

## 7. Tindakan Perbaikan

Tindakan perbaikan yang perlu dilakukan meliputi:

1. Memeriksa kembali kode diagnosis yang berbeda dengan menggunakan ICD-10 WHO 2010.
2. Memastikan kode diagnosis utama dan sekunder sesuai dengan dokumentasi resume medis.
3. Memeriksa kembali kode tindakan menggunakan Indeks Alfabetis dan Daftar Tabular ICD-9-CM.
4. Menambahkan kode pemeriksaan atau tindakan yang terdokumentasi tetapi belum dicantumkan oleh AI.
5. Menghindari penambahan kode tindakan apabila dokumentasi belum cukup mendukung tindakan tersebut.
6. Melakukan validasi akhir terhadap seluruh kode sebelum hasil pengodean digunakan.

## 8. Kesimpulan

Berdasarkan audit terhadap 10 resume medis, hasil pengodean AI belum sepenuhnya sama dengan hasil pengodean manual. Dari 62 entri kode pada hasil manual, terdapat 34 entri yang memiliki kesamaan kode secara tertulis dengan hasil AI. Perbedaan ditemukan pada pemilihan kode diagnosis, kelengkapan kode tindakan, serta pencantuman kode tambahan. Oleh karena itu, hasil pengodean AI masih memerlukan pemeriksaan dan verifikasi menggunakan ICD-10 WHO 2010 dan ICD-9-CM sebelum dapat dinyatakan sesuai.

## 9. Bukti Audit

Bukti yang digunakan dalam pelaksanaan audit meliputi:

1. Resume medis 10 kasus fiktif yang telah dilengkapi hasil pengodean manual.
2. File hasil pengodean AI (`ai_codes_capstone5.xlsx`).
3. Data referensi ICD-10 WHO 2010 (`data/workbook/icd10.csv`).
4. Data referensi ICD-9-CM (`data/workbook/icd9cm.csv`).
5. Hasil perbandingan pengodean manual dan AI (`audit/ai_codes.csv`).
6. Buku atau pedoman klasifikasi ICD-10 WHO 2010 dan ICD-9-CM sebagai dasar verifikasi kode.
