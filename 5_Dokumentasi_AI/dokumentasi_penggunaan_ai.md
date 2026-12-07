# Dokumentasi Penggunaan Artificial Intelligence (AI)

**Mata Kuliah:** Praktikum Analisa Statistika Terapan (3 STr SDT B)  
**Dosen Pengampu:** Alfi Fadliana, S.Si., M.Stat  
**Topik Proyek:** Statistical Forecasting — Peramalan Pendapatan Harian Rantai Pasok (*Supply Chain Deliveries*)

---

## 1. Identitas Penggunaan AI

* **Nama Model / Sistem AI:** Gemini (Google)
* **Peran AI dalam Proyek:** Asisten *Statistical Reasoning*, perancang arsitektur alur pemodelan deret waktu, penyusun kode Python (*statsmodels* / *Prophet* / visualisasi diagnostik), dan mitra verifikasi metodologis.
* **Prinsip Penggunaan:** Seluruh usulan metode diverifikasi secara teoretis menggunakan literatur peramalan standar (*Hyndman & Athanasopoulos, FPP3*) dan dieksekusi langsung oleh mahasiswa pada lingkungan *Kaggle Notebook* (`code_diyak_ast_m11.ipynb`).

---

## 2. Log Dokumentasi Prompt, Output, & Verifikasi Mandiri

### Log 01 — Fase Data Understanding & Preprocessing (Pra-Pemodelan)
* **Konteks:** Dataset mentah transaksi pengiriman rantai pasok (`supply_chain_deliveries.csv`, 126.255 baris) perlu disiapkan menjadi deret waktu harian yang siap dimodelkan.
* **Ringkasan Prompt:** Meminta penyusunan kerangka audit struktur data, agregasi harian, pemeriksaan kontinuitas kalender, dan penanganan tanggal hilang (*missing dates*).
* **Ringkasan Output AI:** Memberikan skrip Python untuk mengagregasi `TotalRevenue` ke tingkat harian (`Date`), mendeteksi 20 tanggal kalender yang hilang dari total 2.007 hari (2 Januari 2020 – 30 Juni 2025), serta menyarankan *zero-imputation* (`fillna(0)`) karena tanggal hilang bertepatan dengan hari libur/non-operasional.
* **Langkah Verifikasi Mandiri & Keputusan:**
  * Mengecek langsung daftar 20 tanggal kosong terhadap kalender hari libur nasional/akhir pekan dan memverifikasi bahwa nilai `0` memang mencerminkan tidak adanya pengiriman (bukan kerusakan sensor).
  * Mempertahankan *outlier* lonjakan pendapatan di akhir tahun karena tervalidasi sebagai puncak permintaan musiman (*Q4 peak season*).

### Log 02 — Perencanaan Arsitektur Pemodelan Berbasis Literatur Ilmiah
* **Konteks:** Memilih kandidat model statistik yang tepat untuk data harian berfrekuensi tinggi dengan musiman ganda (mingguan dan tahunan) serta adanya nilai nol.
* **Ringkasan Prompt:** Mempertanyakan dasar ilmiah pemilihan kandidat model agar tidak bersifat tebak-tebakan dan meminta pembagian rencana kerja teknis secara bertahap.
* **Ringkasan Output AI:** Menyajikan pemetaan karakteristik data terhadap referensi ilmiah resmi (*Hyndman & Athanasopoulos 2021; Taylor & Letham 2018; Hyndman & Koehler 2006*) dan membagi pengerjaan ke dalam empat tahap berurutan dimulai dari *Chronological Train-Test Split* dan diagnostik statistik pra-pemodelan.
* **Langkah Verifikasi Mandiri & Keputusan:**
  * Memverifikasi alasan teknis mengapa SARIMA murni tidak efisien untuk periode musiman $s=365$ sehingga diperlukan pendekatan *Dynamic Harmonic Regression* (SARIMAX + *Fourier Terms*) dan *Prophet*, serta menyetujui metrik evaluasi bebas-nol (MAE, RMSE, MASE, sMAPE) sebagai pengganti MAPE.

### Log 03 — Eksekusi Tahap 1: Chronological Split & Diagnostik Statistik Pra-Pemodelan
* **Konteks:** Melanjutkan *notebook* Kaggle `code_diyak_ast_m11.ipynb` setelah sesi *timeout* untuk melakukan pemisahan data latih-uji dan pengujian asumsi deret waktu sebelum pemodelan.
* **Ringkasan Prompt:** Meminta panduan pemulihan sesi Kaggle dan kode lanjutan dari variabel `df_processed` untuk menjalankan *chronological split*, dekomposisi STL, uji stasioneritas ADF & KPSS, serta analisis ACF/PACF.
* **Ringkasan Output AI:** Memberikan instruksi *Run Before* pada Kaggle serta tiga blok kode Python terstruktur (`TAHAP 6.1` hingga `6.3`) yang memisahkan 365 hari terakhir sebagai *Testing Set* dan menghitung metrik diagnostik khusus pada *Training Set*.
* **Langkah Verifikasi Mandiri & Hasil Empiris:**
  * Seluruh kode berhasil dieksekusi di Kaggle tanpa *error* dan diverifikasi kesesuaian angkanya:
    1. **Pembagian Data:** `train_ts` = 1.642 hari (81,81%) dan `test_ts` = 365 hari (18,19%, 1 Juli 2024 – 30 Juni 2025).
    2. **STL Decomposition ($s=7$):** Kekuatan tren $F_s = 0.6962$ dan kekuatan musiman mingguan $F_t = 0.8930$.
    3. **Uji Stasioneritas Ganda:** Level asli tidak stasioner ($\text{ADF } p = 0.0503$, $\text{KPSS } p = 0.0100$), sedangkan *First Differencing* ($d=1$) dan *Seasonal Differencing* ($D=1, s=7$) terbukti stasioner ($\text{ADF } p < 10^{-15}$, $\text{KPSS } p = 0.1000$).
    4. **Analisis Visual ACF/PACF:** Mengonfirmasi korelasi berulang yang sangat kuat pada kelipatan *lag* 7 (`lag 7, 14, 21, 28, 35`), sehingga diputuskan bahwa kandidat model ARIMA memerlukan pembedaan musiman $D=1$ dengan periode $s=7$.

### Log 04 — Eksekusi Tahap 2: Pelatihan & Penyetelan Empat Kandidat Model Komparatif
* **Konteks:** Melatih empat kandidat model peramalan pada `train_ts` berdasarkan temuan diagnostik Tahap 1 serta menghasilkan prediksi *out-of-sample* 365 hari ke depan.
* **Ringkasan Prompt:** Meminta eksekusi lanjutan untuk Tahap 2 meliputi pelatihan model *Seasonal Naïve*, *Holt-Winters*, *Dynamic Harmonic Regression* (SARIMAX + *Fourier Terms*), dan *Prophet*.
* **Ringkasan Output AI:** Menyusun tiga blok kode Python (`TAHAP 7.1` hingga `7.3`) dengan justifikasi matematis penggunaan musiman aditif pada Holt-Winters (karena adanya nilai 0 pada hari libur), pencegahan *over-differencing* ($d=0, D=1, s=7$) pada SARIMAX disertai seleksi orde harmonik $K \in \{2..6\}$ via AICc, serta pemodelan *Prophet*.
* **Langkah Verifikasi Mandiri & Hasil Empiris:**
  * Kode berhasil dijalankan di Kaggle dan seluruh output diverifikasi:
    1. **Seasonal Naïve ($s=7$):** Rata-rata prediksi `$113,090.97` (berfungsi sebagai *baseline* mingguan).
    2. **Holt-Winters ($s=7$, *Additive Damped*):** $\text{AIC} = 34.756,40$, rata-rata prediksi `$116,339.08`.
    3. **DHR SARIMAX + Fourier:** Orde harmonik optimal terpilih pada $K = 6$ dengan $\text{AICc} = 38.973,06$ dan rata-rata prediksi `$182,306.29`.
    4. **Prophet:** Rata-rata prediksi harian `$196,966.50`, paling mendekati rata-rata aktual *testing set* sebesar **`$196,335.18`**.

### Log 05 — Eksekusi Tahap 3: Evaluasi Out-of-Sample, Pemilihan Model Terbaik, & Diagnostik Residual
* **Konteks:** Mengadu keempat kandidat model secara kuantitatif pada 365 hari *Testing Set* untuk menetapkan model pemenang serta melakukan uji diagnostik residual (*white noise check*).
* **Ringkasan Prompt:** Meminta penyusunan skrip evaluasi metrik *out-of-sample* (`MAE`, `RMSE`, `MASE`, `sMAPE`, `MBE`) untuk memilih model terbaik sekaligus pengujian residual dengan *Ljung-Box Test* dan audit kesalahan terbesar.
* **Ringkasan Output AI:** Memberikan dua blok kode Python (`TAHAP 8.1` dan `8.2`) untuk menyusun papan skor evaluasi komparatif, menyeleksi model terbaik berdasarkan `MAE` dan `RMSE` terendah, serta menghasilkan plot diagnostik 4-panel dan tabel Top 5 *Absolute Error*.
* **Langkah Verifikasi Mandiri & Hasil Empiris:**
  * Kode berhasil dieksekusi di Kaggle dan diverifikasi seluruh hasil numeriknya:
    1. **Papan Skor Evaluasi:** **Prophet** unggul mutlak di peringkat #1 dengan `MAE = $37,704.28` (turun **56,79%** dari *baseline* `Seasonal_Naive_7` yang memiliki `MAE = $87,252.15`), `RMSE = $55,690.70`, `MASE = 1.3765`, `sMAPE = 21.79%`, dan bias harian sangat kecil (`MBE = +$631.32`). Diikuti oleh `DHR SARIMAX` (`MAE = $45,701.68`), `Holt-Winters` (`MAE = $84,093.04`), dan `Seasonal Naïve` (`MAE = $87,252.15`).
    2. **Diagnostik Residual (`Prophet`):** Uji *Ljung-Box* pada *lag* 7, 14, dan 30 menghasilkan $p\text{-value} < 0.0001$ (menolak $H_0$ *white noise*), serta terlihat *heavy tails* pada Q-Q Plot dan heteroskedastisitas pada periode November 2024 – Februari 2025.
    3. **Interpretasi Kritis Mandiri:** Melalui tabel audit Top 5 *Absolute Error*, teridentifikasi bahwa tiga error terbesar berasal dari hari libur nasional (`2025-01-01`, `2024-11-28`, dan `2024-12-25`) yang bernilai aktual `$0.00` namun diprediksi `~$217K–$221K`, sedangkan dua error besar lainnya (`2024-11-18` dan `2024-11-04`) merupakan lonjakan pengiriman hari Senin pada musim puncak Q4.

### Log 06 — Eksekusi Tahap 4: Final Refit, Future Forecasting 365 Hari, & Ekspor Artefak Data
* **Konteks:** Melatih ulang model pemenang (`Prophet`) menggunakan 100% data historis (2.007 hari) untuk memproyeksikan pendapatan harian 1 tahun ke depan (`2025-07-01` s.d. `2026-06-30`) dan mengekspor artefak `.csv` untuk kebutuhan visualisasi interaktif.
* **Ringkasan Prompt:** Meminta eksekusi *final refit* model pemenang dengan interval ketidakpastian 80% dan 95%, tabel proyeksi anggaran kuartalan, serta ekspor dataset hasil analisis.
* **Ringkasan Output AI:** Menyusun tiga blok kode Python (`TAHAP 9.1` hingga `9.3`) untuk melakukan pelatihan ulang model penuh, agregasi skenario kuartalan (`2025Q3`–`2026Q2`), visualisasi komponen model, dan ekspor 4 file `.csv`.
* **Langkah Verifikasi Mandiri & Penanganan Error (*Debugging*):**
  * Saat eksekusi awal `TAHAP 9.1`, terjadi `KeyError: 'Column not found: Total_Revenue'` karena objek `ts_data` bertipe `pd.Series` sehingga metode `.groupby()` pada Pandas versi terbaru di lingkungan Kaggle tidak menerima pengindeksan kolom `['Total_Revenue']` sebelum `.sum()`.
  * Mahasiswa bersama AI mengidentifikasi tipe struktur data tersebut, menghapus pengindeksan kolom berlebih pada `SeriesGroupBy`, dan menjalankan ulang kode hingga berhasil 100% mengekspor keempat file `.csv` (`df_processed_daily.csv`, `test_predictions_comparison.csv`, `model_evaluation_scoreboard.csv`, dan `future_forecast_365d.csv`).
  * Memverifikasi angka proyeksi tahunan (`$76,680,191.22` atau tumbuh `+7.00%` YoY dengan rata-rata harian `$210,082.72`) serta konsistensi komponen musiman mingguan (puncak Senin–Selasa) dan tahunan (puncak Q4–Q1).

---

## 3. Refleksi Kritis Penggunaan AI (Menyeluruh dari Tahap Awal hingga Akhir)

Penggunaan AI dalam proyek *Statistical Forecasting* ini memberikan akselerasi signifikan dalam penyusunan kode diagnostik dan perbandingan algoritma, namun sekaligus menegaskan bahwa **penalaran statistik (*statistical reasoning*) dan kontrol domain bisnis tetap sepenuhnya berada di tangan mahasiswa**:

1. **Integritas Pra-Pemrosesan & Pemaknaan Anomali Domain (Tahap *Data Understanding & Preprocessing*):**
   Pada tahap awal eksplorasi, AI menyarankan deteksi tanggal hilang dan *outlier*. Mahasiswa secara kritis memutuskan tidak menghapus *outlier* bernilai tinggi pada kuartal keempat (Q4) maupun tidak melakukan imputasi rata-rata/interpolasi linier pada 20 tanggal kosong. Verifikasi terhadap kalender membuktikan bahwa nilai ekstrem Q4 adalah fenomena musiman (*peak season*) yang sah, sedangkan tanggal kosong adalah hari libur non-operasional sehingga *zero-imputation* (`0.0`) jauh lebih mencerminkan realitas bisnis dibandingkan interpolasi yang akan menciptakan pendapatan fiktif.
2. **Penolakan Pendekatan "Tebak-Tebakan" & Pencegahan *Data Leakage* (Tahap Diagnostik Pra-Pemodelan):**
   Mahasiswa memastikan pemilihan kandidat model tidak dilakukan secara acak (*trial-and-error* tanpa dasar), melainkan diturunkan dari pengujian stasioneritas ganda (ADF & KPSS), dekomposisi STL, serta pola ACF/PACF. Seluruh pengujian diagnostik dan penyetelan parameter (seperti pemilihan orde Fourier $K=6$ via AICc) dikunci secara ketat hanya pada *Training Set* (`1.642 hari`) sebelum menguji performa pada 1 siklus tahunan penuh *Testing Set* (`365 hari`), sehingga bebas dari kebocoran informasi masa depan (*data leakage*).
3. **Kesesuaian Matematis & Pemilihan Metrik Evaluasi Bebas-Nol (Tahap Pemodelan & Evaluasi):**
   Keberadaan nilai aktual `$0.00` akibat *zero-imputation* pada tahap awal memiliki konsekuensi matematis langsung terhadap pilihan spesifikasi model dan metrik evaluasi: spesifikasi musiman multiplikatif pada *Holt-Winters* serta metrik persentase klasik `MAPE` tidak dapat digunakan karena pembagian dengan nol. Melalui verifikasi metodologis, digunakan musiman aditif teredam pada *Holt-Winters* dan empat metrik evaluasi bebas-nol (`MAE`, `RMSE`, `MASE`, dan `sMAPE`), yang membuktikan secara empiris bahwa model dengan kapabilitas musiman ganda (`Prophet` dan `DHR SARIMAX`) jauh mengungguli model musiman tunggal (`Holt-Winters` dan `Seasonal Naïve`).
4. **Identifikasi Keterbatasan Model Melalui Diagnostik Residual (Tahap *Critical Thinking*):**
   Meskipun `Prophet` memenangkan evaluasi akurasi (`MAE = $37,704.28`, turun `56,79%` dari *baseline*), mahasiswa tidak berhenti pada angka akurasi semata. Melalui uji *Ljung-Box* dan audit 5 kesalahan prediksi terbesar, terungkap bahwa residual belum bersifat *white noise* murni akibat dua keterbatasan struktural: (a) ketiadaan variabel regresor hari libur nasional (*holiday dummy*) yang menyebabkan *over-prediction* pada tanggal libur seperti Tahun Baru, *Thanksgiving*, dan Natal; serta (b) penyempitan asumsi dekomposisi aditif yang belum menangkap sepenuhnya pelebaran amplitudo harian pada puncak Q4. Temuan ini menjadi rekomendasi pengembangan model (*holiday calendar integration* dan pemodelan *multiplicative seasonality*) pada tahap lanjutan.
5. **Pengawasan Kode (*Human-in-the-Loop Debugging*) & Reproduksibilitas Artefak (Tahap *Final Refit & Ekspor*):**
   AI tidak luput dari ketidaksesuaian versi pustaka ketika menghasilkan skrip `groupby` pada objek `pd.Series` di lingkungan Pandas terbaru Kaggle (`KeyError: 'Column not found: Total_Revenue'`). Dengan membaca pesan galat secara teliti dan memodifikasi struktur pemanggilan fungsi secara mandiri, kode dapat dipulihkan, diverifikasi ulang hingga tahap *Save & Run All (Commit)* di Kaggle, serta menghasilkan empat artefak `.csv` yang terstandarisasi dan siap dipakai pada berbagai platform dashboard interaktif.