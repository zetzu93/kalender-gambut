# Kalender Panas Risiko Kebakaran Gambut

UAS Sistem Informasi Kehutanan, Politeknik Pertanian Negeri Samarinda.
**Konsep (NIM berakhiran 5):** Kalender Panas Risiko, yaitu heatmap kalender risiko harian untuk seluruh periode data.

URL Vercel:https://kalender-gambut-gules.vercel.app/

## Cara menjalankan
1. Salin CSV dari dosen ke `data/sabangau.csv`.
2. Jalankan server statis, misalnya `python -m http.server 8000`, lalu buka `http://localhost:8000`.
3. Deploy: dorong ke GitHub publik, impor di Vercel (Framework: Other, tanpa build command).

## Tangkapan layar
![kalender](kalender.png)

![grafik imputasi](grafik%20imputasi.png)

![tabel evaluasi](tabel%20evaluasi.png)

## Ringkasan Hasil
- Metode imputasi terbaik: interpolasi linier (muka air tanah: RMSE 0,023 m, MAPE 1,6%; seed 2026, 30 pengulangan).
- Aturan risiko: kelas dasar dari muka air tanah (≥ -0,4 / -0,6 / -0,8 m), +1 kelas bila kelembapan tanah < persentil ke-25, -1 kelas bila hujan 7 hari ≥ 50 mm.
- Keterbatasan:
  - Evaluasi imputasi hanya menguji celah tunggal, belum celah panjang berturut-turut.
  - Muka air tanah yang datar di -1,04 m mungkin merupakan batas baca sensor.
  - MAPE curah hujan tidak bermakna.
  - Aturan risiko belum dikalibrasi dengan kejadian kebakaran.
  - Proyeksi linier hanya untuk 4 hari.
  - Aplikasi ini bukan alat peringatan resmi.
- Keterbatasan: aturan belum dikalibrasi dengan kejadian kebakaran, proyeksi linier hanya untuk 4 hari, bukan alat peringatan resmi.

## Sumber dan pustaka
- Mahdiyasa et al. (2025), Ecological Informatics, doi:10.1016/j.ecoinf.2025.103532
- Taufik et al. (2022), Agricultural and Forest Meteorology
- Syam'ani (2025), Pemrosesan Citra Penginderaan Jauh Berbasis Python dan GEE, ULM Press
- PP No. 57 Tahun 2016
- Tanpa pustaka JavaScript eksternal; font: Public Sans dan Source Serif 4 (Google Fonts)
- Dibantu AI (Claude) dalam penyusunan kode; kode sepenuhnya ditulis sendiri, tanpa menyalin peatfr-web atau pfrsim.
