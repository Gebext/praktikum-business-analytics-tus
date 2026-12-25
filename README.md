# Praktikum Business Analytics — Prodi S1 Bisnis Digital, Telkom University Surabaya

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

Repository untuk berbagi **modul praktikum, dataset latihan, notebook interaktif, dan template laporan** mata kuliah **Business Analytics** pada **Program Studi S1 Bisnis Digital, Telkom University Surabaya**.

---

## 🎯 Tujuan Pembelajaran

Melalui rangkaian praktikum ini, mahasiswa diharapkan mampu:
1. Menggunakan **Python** dan **Jupyter Notebook** (atau Google Colab) untuk pengolahan data bisnis.
2. Melakukan **data cleaning & data wrangling** menggunakan `pandas` dan `numpy`.
3. Menerapkan **Exploratory Data Analysis (EDA)** serta visualisasi data yang komunikatif menggunakan `matplotlib` dan `seaborn`.
4. Menghitung dan menganalisis **Key Performance Indicators (KPI)** bisnis digital (seperti *revenue*, *AOV*, *repeat rate*, dan *conversion*).
5. Membangun model analitik lanjutan seperti **segmentasi pelanggan (RFM & K-Means Clustering)** serta **prediksi bisnis (Regresi & Klasifikasi)** dengan `scikit-learn`.
6. Menyajikan *business insights* dan rekomendasi strategis berbasis data (*data-driven decision making*).

---

## 📚 Daftar Modul Praktikum

| No | Modul | Topik Utama | Folder | Status |
| :-: | :--- | :--- | :--- | :-: |
| 01 | **Data Exploration** | Python & Google Colab, Import CSV (`sep=';'`), `.head/.tail/.shape/.info`, Mean/Median/Mode, Statistika Deskriptif, Korelasi Kendall & Scatterplot + Animasi & Analogi | [`modul-01`](./modul/modul-01/) | ✅ Tersedia |
| 02 | **Data Preparation & Data Cleaning** | Definisi Clean vs Dirty (6 Dimensi), Dampak *Garbage In Garbage Out*, 7 Teknik Cleaning (`drop_duplicates`, `strip/title`, `replace`, `to_numeric`, `dropna/fillna`) + Lab Interaktif & Animasi | [`modul-02`](./modul/modul-02/) | ✅ Tersedia |
| 03 | **Data Modelling: Regresi Linier** | Konsep Regresi & OLS, 5 Jenis Regresi, Hitung Manual Iklan IoT ($Y=a+bX$, $r$, $R^2$), OLS Summary (`statsmodels`), Multiple Linear Regression (`scikit-learn`), Evaluasi `MAE/MSE/RMSE/R²` + Lab Interaktif & 4 Animasi SVG | [`modul-03`](./modul/modul-03/) | ✅ Tersedia |
| 04 | **Data Modelling: Classification** | Konsep Klasifikasi, *Decision Tree* (Entropy, Gini, Information Gain) vs *Naive Bayes* (Teorema Bayes), One-Hot Encoding, Confusion Matrix, Precision/Recall/F1/Kappa & ROC-AUC pada *Customer Churn* + Lab Interaktif & 4 Animasi SVG | [`modul-04`](./modul/modul-04/) | ✅ Tersedia |
| 05 | **Asistensi Project 1 (Tahap 1: Proposal & Metode)** | Alur CRISP-DM, Rumus 4-Pilar Latar Belakang & Urgensi, Tujuan SMART, Pohon Pemilihan Metode (Regresi vs Klasifikasi), Audit Dataset Colab + Wizard Interaktif & 4 Animasi SVG | [`modul-05`](./modul/modul-05/) | ✅ Tersedia |
| 06 | **Asistensi Project 1 (Tahap 2: Modelling & Finalisasi)** | Blueprint Eksekusi Regresi vs Klasifikasi, Translasi Angka → Insight Bisnis, Diagnosa Overfit/Underfit, Template Laporan Akhir PDF, Notebook End-to-End + Simulasi Q&A & Model Doctor Lab | [`modul-06`](./modul/modul-06/) | ✅ Tersedia |
| 07 | **Data Modelling: Clustering (*K-Means*)** | Konsep *Unsupervised Learning*, Algoritma *K-Means* (Hitung Manual 6 Pelanggan), *StandardScaler*, *Elbow Method (WCSS)*, *Silhouette Score*, Segmentasi 3 Persona Bisnis (`clustering.csv`) + Sandbox Interaktif & 4 Animasi SVG | [`modul-07`](./modul/modul-07/) | ✅ Tersedia |
| 10 | **Time Series Forecasting: Exponential Smoothing** | Konsep Forecasting, 4 Pola Time Series (Level, Trend, Seasonality, Noise), SES, Holt, Holt-Winters + Visualisasi Animasi | [`modul-10`](./modul/modul-10/) | ✅ Tersedia |

---

## 📂 Struktur Repository

```text
praktikum-business-analytics-tus/
├── README.md                                  # Informasi utama & daftar modul
├── requirements.txt                           # Daftar library Python praktikum
├── CONTRIBUTING.md                            # Panduan kontribusi untuk dosen & asisten
├── LICENSE                                    # Lisensi MIT
├── docs/
│   └── panduan-instalasi.md                   # Panduan setup lokal & Google Colab
├── datasets/
│   ├── README.md                              # Katalog & kamus data (data dictionary)
│   ├── sample_ecommerce_sales.csv             # Dataset transaksi e-commerce
│   ├── data_praktikum_modul1.csv              # Dataset transaksi kemasan/percetakan (Modul 1)
│   ├── dataset_regresi_kotor.csv              # Dataset kotor karyawan untuk Data Cleaning (Modul 2)
│   ├── dataset_regresi_bersih.csv             # Dataset bersih karyawan hasil Modul 2 untuk Regresi (Modul 3)
│   ├── data_iklan_iot.csv                     # Dataset studi kasus hitung manual Iklan IoT (Modul 3)
│   ├── customer_churn.csv                     # Dataset pelanggan telekomunikasi 7.043 baris (Modul 4)
│   ├── clustering.csv                         # Dataset pendapatan & belanja 303 pelanggan untuk K-Means (Modul 7)
│   └── data_penjualan.csv                     # Dataset time series bulanan 2018–2023 (Modul 10)
├── templates/
│   ├── template_modul.md                      # Template penyusunan modul baru
│   └── template_laporan_praktikum.ipynb       # Template laporan praktikum mahasiswa
└── modul/
    ├── modul-01/
    │   ├── README.md                                        # Modul 1 + diagram alur Mermaid + analogi + 4 animasi SVG
    │   ├── Modul_01_Data_Exploration.ipynb                  # Notebook praktikum Data Exploration (Google Colab)
    │   ├── data_praktikum.csv                               # Dataset praktikum Modul 1 (1.076 baris, sep=';')
    │   ├── simulasi_interaktif.html                         # Simulator Mean vs Median (Outlier) & Korelasi Kendall
    │   └── assets/                                          # 4 visualisasi animasi vektor (SVG)
    ├── modul-02/
    │   ├── README.md                                        # Modul 2 + definisi Clean vs Dirty + dampak + 4 animasi SVG
    │   ├── Modul_2.ipynb                                    # Notebook Colab praktikum Data Cleaning lengkap
    │   ├── dataset_regresi_kotor.csv                        # Dataset kotor 127 baris (7 penyakit data, sep=';')
    │   ├── simulasi_interaktif.html                         # Interactive Data Cleaning Lab (Before/After real-time)
    │   └── assets/                                          # 4 visualisasi animasi vektor (SVG)
    ├── modul-03/
    │   ├── README.md                                        # Modul 3 + analogi + hitung manual + OLS/ML + 4 animasi SVG
    │   ├── Modul_03_Data_Modelling_Regresi.ipynb            # Notebook Colab Regresi Linier (IoT manual & Gaji karyawan)
    │   ├── dataset_regresi_bersih.csv                       # Dataset bersih 121 karyawan hasil Modul 2
    │   ├── data_iklan_iot.csv                               # Dataset studi kasus hitung manual Iklan IoT (10 baris)
    │   ├── simulasi_interaktif.html                         # Interactive Regression & OLS Lab + Simulator Gaji
    │   └── assets/                                          # 4 visualisasi animasi vektor (SVG)
    ├── modul-04/
    │   ├── README.md                                        # Modul 4 + Decision Tree vs Naive Bayes + 4 animasi SVG
    │   ├── Modul_04_Data_Modelling_Classification.ipynb     # Notebook Colab Klasifikasi Customer Churn (DT & GNB)
    │   ├── customer_churn.csv                               # Dataset Customer Churn 7.043 pelanggan (sep=';')
    │   ├── simulasi_interaktif.html                         # Interactive Classification Lab (Tree, Threshold ROC, Biaya)
    │   └── assets/                                          # 4 visualisasi animasi vektor (SVG)
    ├── modul-05/
    │   ├── README.md                                        # Modul 5 + CRISP-DM + Latar Belakang/Urgensi + 4 animasi SVG
    │   ├── Modul_05_Template_Proposal_dan_Audit_Dataset.ipynb # Notebook Colab Audit Dataset & Auto-Deteksi Metode
    │   ├── simulasi_interaktif.html                         # Method Advisor Wizard + Proposal Generator & Checklist
    │   └── assets/                                          # 4 visualisasi animasi vektor (SVG)
    ├── modul-06/
    │   ├── README.md                                        # Modul 6 + Blueprint Regresi/Klasifikasi + Laporan Akhir + 4 SVG
    │   ├── Modul_06_Template_EndToEnd_Project1.ipynb        # Notebook Colab Template End-to-End Project 1 (2 Jalur)
    │   ├── simulasi_interaktif.html                         # Simulasi 10 Q&A Asistensi + Dokter Model & Generator Bab C/E
    │   └── assets/                                          # 4 visualisasi animasi vektor (SVG)
    ├── modul-07/
    │   ├── README.md                                        # Modul 7 + Hitung Manual + Elbow/Silhouette + 3 Persona + 4 SVG
    │   ├── Modul_07_Data_Modelling_Clustering_KMeans.ipynb  # Notebook Colab K-Means Clustering lengkap (clustering.csv)
    │   ├── clustering.csv                                   # Dataset 303 pelanggan (Annual Income & Annual Spend)
    │   ├── simulasi_interaktif.html                         # Sandbox K-Means Step-by-Step + Elbow/Silhouette + Prediksi Baru
    │   └── assets/                                          # 4 visualisasi animasi vektor (SVG)
    └── modul-10/
        ├── README.md                                        # Modul 10 + diagram alur Mermaid + animasi SVG
        ├── Exponential_Smoothing_SES_Holt_HoltWinters.ipynb # Notebook praktikum SES, Holt & Holt-Winters
        ├── data_penjualan.csv                               # Dataset praktikum Modul 10 (72 bulan)
        ├── simulasi_interaktif.html                         # Simulator interaktif slider α, β, γ, φ
        └── assets/                                          # 4 visualisasi animasi vektor (SVG)
```

---

## 🚀 Cara Memulai

### Opsi 1 — Menjalankan di Lokal (Direkomendasikan)

1. **Clone repository ini:**
   ```bash
   git clone https://github.com/Gebext/praktikum-business-analytics-tus.git
   cd praktikum-business-analytics-tus
   ```
2. **Buat dan aktifkan virtual environment:**
   ```bash
   python -m venv .venv
   # Windows (PowerShell):
   .venv\Scripts\Activate.ps1
   # macOS / Linux:
   source .venv/bin/activate
   ```
3. **Install library yang dibutuhkan:**
   ```bash
   pip install -r requirements.txt
   ```
4. **Jalankan Jupyter Notebook / VS Code:**
   ```bash
   jupyter notebook
   ```

Panduan instalasi lebih lengkap (termasuk Anaconda & VS Code) dapat dibaca di [`docs/panduan-instalasi.md`](./docs/panduan-instalasi.md).

### Opsi 2 — Menjalankan di Google Colab (Tanpa Instalasi)

1. Buka [Google Colab](https://colab.research.google.com/).
2. Pilih tab **GitHub**, lalu masukkan URL repository ini.
3. Pilih file `.ipynb` pada folder `modul/` yang ingin dijalankan.

---

## 📝 Ketentuan Praktikum & Pengumpulan Tugas

- Gunakan [`templates/template_laporan_praktikum.ipynb`](./templates/template_laporan_praktikum.ipynb) sebagai dasar penyusunan laporan praktikum.
- Format penamaan file pengumpulan: `NIM_NamaLengkap_ModulXX.ipynb` (contoh: `1201230001_BudiSantoso_Modul02.ipynb`).
- Pastikan seluruh *cell* sudah dijalankan (*Run All*) dan tidak ada *error* sebelum dikumpulkan.
- Sertakan **interpretasi bisnis** di setiap hasil analisis — kode dan grafik tanpa *insight* bisnis dianggap belum lengkap.

---

## 🤝 Kontribusi

Dosen pengampu maupun asisten praktikum yang ingin menambahkan modul, memperbarui dataset, atau memperbaiki *typo* silakan mengikuti panduan pada [`CONTRIBUTING.md`](./CONTRIBUTING.md).

---

## 📄 Lisensi

Seluruh materi di repository ini dirilis di bawah lisensi [MIT](./LICENSE) untuk keperluan pembelajaran dan pengembangan akademik.

---

*Program Studi S1 Bisnis Digital — Telkom University Surabaya*
