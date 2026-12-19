# TugasBesar-AnalisisDeretWaktu-Kelompok5

Tugas Besar Mata Kuliah **CDK3EAB3 – Analisis Deret Waktu**  
Program Studi Sains Data — Telkom University Kampus Surabaya

## Topik
Pemodelan dan Peramalan Konsentrasi Harian $\text{PM}_{2.5}$ di **Stasiun Wanliu, Beijing** (1 Maret 2013 – 28 Februari 2017) menggunakan pendekatan **Moving Average (MA)**, **ARIMA**, **SARIMAX**, dan **Hybrid ARIMA–Machine Learning (FFNN, SVR, Random Forest)**.

## Anggota Kelompok 5

| Nama | NIM | Bagian / Model yang Dikerjakan |
|---|---|---|
| Muhammad Ridwan | 103102400012 | Moving Average (MA) |
| Zahid Abdullah Nur Mukhlishin | 103102400034 | Hybrid ARIMA–FFNN/SVR/RF |
| Talitha Ineztasia | 103102400067 | SARIMAX |
| Sesilia Widya Nurmala Diaz | 103102400074 | ARIMA |

## Struktur Repositori

```text
├── notebooks/
│   ├── 01_Moving_Average_PM25_Wanliu.ipynb
│   ├── 02_ARIMA_PM25_Wanliu.ipynb
│   ├── 03_SARIMAX_PM25_Wanliu.ipynb
│   └── 04_Hybrid_ARIMA_ML_PM25_Wanliu.ipynb
├── data/
│   └── beijing+multi+site+air+quality+data.zip
└── README.md
```

## Pembagian Data & Skema Evaluasi
- **Training**: 1 Maret 2013 – 28 Februari 2015 (730 hari)
- **Validasi**: 1 Maret 2015 – 29 Februari 2016 (366 hari)
- **Testing**: 1 Maret 2016 – 28 Februari 2017 (365 hari)
- **Jangka Pendek**: Blok 7 hari tidak tumpang tindih sepanjang periode testing (53 blok, 365 hari)
- **Jangka Panjang**: 365 hari testing sekaligus
- **Peramalan Ke Depan**: 1 – 7 Maret 2017 (7 hari ke depan)
- **Metrik Evaluasi**: MAE, RMSE, MAPE, dan sMAPE
