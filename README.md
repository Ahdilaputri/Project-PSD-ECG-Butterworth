# Project Akhir Pengolahan Sinyal Digital

## Judul Penelitian

Analisis Pengaruh Orde Filter Butterworth IIR terhadap Reduksi Electrode Motion Artifact pada Sinyal ECG

## Anggota Kelompok

- Maydina Aulia Putri
- Julia Nur Faizah
- Ahdila Putri Tahta Rohma

Universitas Negeri Surabaya — 2026

## Deskripsi Proyek

Proyek ini bertujuan untuk menganalisis pengaruh variasi orde filter Butterworth IIR dalam mereduksi Electrode Motion Artifact pada sinyal ECG.

Eksperimen menggunakan record 118, 119, 118e12, 119e12, dan em dari PhysioNet. Filter Butterworth IIR dirancang menggunakan variasi orde prototipe 2, 4, dan 8 dengan cutoff 0,5–40 Hz.

Evaluasi dilakukan menggunakan SNR, ΔSNR, PRD, korelasi Pearson, analisis morfologi, dan spektrum frekuensi.

## Hasil Penelitian

Berdasarkan evaluasi tanpa komponen DC terhadap enam segmen pengujian, filter Butterworth IIR orde prototipe 2 memberikan kinerja relatif terbaik dengan rata-rata peningkatan SNR sebesar 1,6741 dB.

## Sumber Dataset

- MIT-BIH Arrhythmia Database: https://physionet.org/content/mitdb/1.0.0/
- MIT-BIH Noise Stress Test Database: https://physionet.org/content/nstdb/1.0.0/

## Cara Menjalankan Program

1. Unduh file notebook Project_Akhir_PSD.ipynb.
2. Buka notebook menggunakan Google Colaboratory.
3. Pilih Runtime → Run all.
4. Dataset akan diunduh secara otomatis.
5. Hasil filtering, grafik, dan evaluasi akan ditampilkan.

## Referensi Utama

Saputri et al. (2022). Enhancing the Electrocardiogram Signal Quality by Applying Butterworth Infinite Impulse Response Filter 8th Order.

https://doi.org/10.35882/jeeemi.v4i4.259
