# Modul 10 — Time Series Forecasting: Exponential Smoothing

![Modul](https://img.shields.io/badge/Modul-10-E11D48?style=flat-square)
![Topik](https://img.shields.io/badge/Topik-Time%20Series%20Forecasting-2563EB?style=flat-square)
![Metode](https://img.shields.io/badge/Metode-Exponential%20Smoothing-10B981?style=flat-square)
![Tools](https://img.shields.io/badge/Python-Pandas%20%7C%20Statsmodels%20%7C%20Matplotlib-F59E0B?style=flat-square)

> **Program Studi S1 Bisnis Digital — Telkom University Surabaya**  
> Mata Kuliah: **Praktikum Business Analytics**

---

## 🎯 Tujuan Praktikum

Setelah menyelesaikan Modul 10 ini, mahasiswa mampu:
1. Memahami konsep **Forecasting** dan karakteristik data **Time Series** dalam konteks bisnis digital.
2. Mengidentifikasi **4 pola utama Time Series** (*Trend*, *Seasonality*, *Noise*, dan *Level*) secara visual maupun melalui dekomposisi data.
3. Memahami prinsip **Exponential Smoothing** (*bobot eksponensial yang lebih besar pada data terbaru*).
4. Memilih dan mengimplementasikan metode **Simple Exponential Smoothing (SES)**, **Holt's Linear Trend (Double)**, dan **Holt-Winters (Triple)** menggunakan Python (`statsmodels`).
5. Mengevaluasi akurasi prediksi menggunakan **MAE**, **RMSE**, dan **MAPE**, lalu menerjemahkannya menjadi rekomendasi keputusan bisnis (stok, promo tanggal kembar, dan anggaran).

---

## 🧠 Peta Konsep Modul 10

Diagram alur berikut merangkum keterkaitan antara **Forecasting**, **Time Series**, **4 Pola Data**, dan **Exponential Smoothing** hingga pemilihan model peramalan yang tepat:

```mermaid
flowchart TD
    ROOT["Modul 10: Forecasting Time Series<br/>dengan Exponential Smoothing"]

    %% Cabang 1: Forecasting
    ROOT --> FC["Forecasting"]
    FC --> FC_DEF["Memprediksi nilai di masa depan<br/>berdasarkan data sebelumnya"]
    FC_DEF --> GOAL["Goals terhadap Data:<br/>'Kalau penjualan sebelumnya seperti ini,<br/>kira-kira berapa penjualan bulan depan?'"]

    %% Cabang 2: Time Series
    ROOT --> TS["Time Series"]
    TS --> TS_DEF["Data yang dikumpulkan<br/>berdasarkan urutan waktu"]
    TS_DEF --> POLA["4 Pola pada Time Series:<br/>1. Trend (arah naik/turun)<br/>2. Seasonality (pola berulang, mis. tanggal kembar)<br/>3. Noise (perubahan acak)<br/>4. Level (titik tengah aktual)"]

    %% Cabang 3: Exponential Smoothing
    ROOT --> ES["Exponential Smoothing"]
    ES --> ES_DEF["Metode forecasting yang memberi<br/>bobot lebih besar pada data terbaru"]
    ES_DEF --> ES_KEY["Prinsip Utama:<br/>Tidak menganggap semua data masa lalu<br/>sama pentingnya"]

    %% Titik Temu: Pemilihan Metode
    POLA --> MATCH{"Sesuaikan Pola Time Series<br/>dengan Varian Exponential Smoothing"}
    ES_KEY --> MATCH

    MATCH -->|"Hanya Level"| M1["Simple Exponential Smoothing (SES)<br/>Parameter: α"]
    MATCH -->|"Level + Trend"| M2["Holt's Double Exponential Smoothing<br/>Parameter: α, β"]
    MATCH -->|"Level + Trend + Seasonality"| M3["Holt-Winters Triple Exponential Smoothing<br/>Parameter: α, β, γ"]

    style ROOT fill:#0F172A,stroke:#38BDF8,stroke-width:2px,color:#F8FAFC
    style GOAL fill:#1E3A8A,stroke:#60A5FA,color:#EFF6FF
    style POLA fill:#451A03,stroke:#F59E0B,color:#FEF3C7
    style ES_KEY fill:#4C0519,stroke:#FB7185,color:#FFE4E6
    style MATCH fill:#064E3B,stroke:#34D399,stroke-width:2px,color:#ECFDF5
```

---

## 1. Apa itu Time Series Forecasting?

- **Forecasting** adalah proses memprediksi nilai yang akan terjadi pada masa depan berdasarkan pola data historis.
- **Time Series** adalah kumpulan data yang dicatat secara berurutan berdasarkan indeks waktu (harian, mingguan, bulanan, atau tahunan).
- **Pertanyaan bisnis utama (*goal*):** *"Kalau penjualan sebelumnya seperti ini, kira-kira berapa penjualan bulan depan?"*

<p align="center">
  <img src="./assets/01_konsep_forecasting_timeseries.svg" alt="Animasi Konsep Time Series Forecasting" width="100%"/>
</p>

---

## 2. Empat Pola Utama pada Data Time Series

Sebelum memilih model *forecasting*, seorang *business analyst* wajib mengenali 4 komponen pembentuk data *time series*:

<p align="center">
  <img src="./assets/02_empat_pola_timeseries.svg" alt="Animasi 4 Pola Time Series" width="100%"/>
</p>

| No | Komponen | Definisi | Contoh Kasus Bisnis Digital |
| :-: | :--- | :--- | :--- |
| **1** | **Trend ($T_t$)** | Kecenderungan arah penjualan dalam jangka panjang (naik, turun, atau stagnan). | Pertumbuhan pengguna aktif & omzet bulanan toko *e-commerce* selama 3 tahun terakhir. |
| **2** | **Seasonality ($S_t$)** | Pola fluktuasi yang berulang pada interval waktu tetap (mingguan, bulanan, tahunan). | Lonjakan pesanan setiap **tanggal kembar** (10.10, **11.11**, **12.12 Harbolnas**), *payday*, atau menjelang Ramadan/Lebaran. |
| **3** | **Noise / Residual ($\varepsilon_t$)** | Perubahan acak tidak terduga yang sulit diprediksi oleh model. | Lonjakan sesaat karena satu konten tiba-tiba viral atau gangguan server *payment gateway*. |
| **4** | **Level ($L_t$)** | Titik tengah (*baseline*) aktual dari data pada suatu waktu setelah efek musiman dan acak dibersihkan. | Rata-rata dasar penjualan normal di luar efek promo musiman dan fluktuasi acak. |

Secara matematis, data aktual $y_t$ dapat didekomposisi ke dalam dua bentuk:
- **Model Aditif** *(besar lonjakan musiman relatif konstan)*:
  $$y_t = L_t + T_t + S_t + \varepsilon_t$$
- **Model Multiplikatif** *(besar lonjakan musiman makin melebar seiring naiknya tren)*:
  $$y_t = L_t \times T_t \times S_t \times \varepsilon_t$$

---

## 3. Prinsip Kerja Exponential Smoothing

**Exponential Smoothing** adalah metode peramalan yang menggunakan seluruh data historis, tetapi **tidak menganggap semua data masa lalu sama pentingnya** — data terbaru mendapatkan bobot paling besar, dan bobot tersebut **meluruh secara eksponensial** untuk periode yang semakin lampau.

<p align="center">
  <img src="./assets/03_bobot_exponential_smoothing.svg" alt="Animasi Peluruhan Bobot Exponential Smoothing" width="100%"/>
</p>

### Rumus Dasar Simple Exponential Smoothing (SES)

$$\hat{y}_{t+1} = \alpha \cdot y_t + (1 - \alpha) \cdot \hat{y}_t$$

Jika dijabarkan ke belakang, setiap observasi masa lalu $y_{t-k}$ memperoleh bobot:

$$w_k = \alpha (1 - \alpha)^k, \quad \text{dengan } 0 < \alpha \le 1$$

- **$\alpha$ kecil (misal `0.1 – 0.3`)**: kurva lebih halus (*smooth*), bobot tersebar ke banyak periode sebelumnya, cocok untuk data dengan banyak *noise*.
- **$\alpha$ besar (misal `0.7 – 0.9`)**: kurva sangat responsif terhadap perubahan data terbaru, cocok ketika pola bisnis berubah cepat.

---

## 4. Diagram Alur Pemilihan Metode Exponential Smoothing

Gunakan diagram keputusan berikut untuk menentukan varian *Exponential Smoothing* yang paling sesuai dengan karakteristik dataset bisnis Anda:

```mermaid
flowchart TD
    START(["Mulai: Visualisasikan & Dekomposisi<br/>Data Time Series"]) --> Q1{"Apakah data memiliki<br/>pola TREND (naik/turun)?"}

    Q1 -->|"Tidak (Stasioner / Datar)"| Q2A{"Apakah ada pola<br/>SEASONALITY berulang?"}
    Q1 -->|"Ya (Ada Trend)"| Q2B{"Apakah ada pola<br/>SEASONALITY berulang?"}

    Q2A -->|"Tidak"| SES["Simple Exponential Smoothing (SES)<br/>Fokus: Level (α)<br/>Hasil forecast: garis datar"]
    Q2A -->|"Ya"| HW_NT["Holt-Winters Seasonal (Tanpa Trend)<br/>Fokus: Level (α) + Seasonality (γ)"]

    Q2B -->|"Tidak"| HOLT["Holt's Linear Trend (Double ES)<br/>Fokus: Level (α) + Trend (β)<br/>Hasil forecast: garis miring naik/turun"]
    Q2B -->|"Ya"| Q3{"Apakah amplitudo musiman<br/>makin besar seiring tren?"}

    Q3 -->|"Konstan (Tetap)"| HWA["Holt-Winters Additive (Triple ES)<br/>Parameter: α, β, γ<br/>trend='add', seasonal='add'"]
    Q3 -->|"Membesar proporsional"| HWM["Holt-Winters Multiplicative (Triple ES)<br/>Parameter: α, β, γ<br/>trend='add', seasonal='mul'"]

    style START fill:#0F172A,stroke:#38BDF8,color:#F8FAFC
    style SES fill:#881337,stroke:#FB7185,color:#FFE4E6
    style HOLT fill:#78350F,stroke:#F59E0B,color:#FEF3C7
    style HWA fill:#064E3B,stroke:#34D399,color:#ECFDF5
    style HWM fill:#064E3B,stroke:#34D399,color:#ECFDF5
```

### Ringkasan Varian Metode & Parameter

| Metode | Komponen yang Dimodelkan | Parameter Smoothing | Persamaan Prediksi $h$ Langkah ke Depan |
| :--- | :--- | :---: | :--- |
| **Simple (SES)** | Level | $\alpha$ | $\hat{y}_{t+h} = L_t$ |
| **Holt (Double ES)** | Level + Trend | $\alpha, \beta$ | $\hat{y}_{t+h} = L_t + h \cdot T_t$ |
| **Holt-Winters Additive (Triple ES)** | Level + Trend + Seasonality | $\alpha, \beta, \gamma$ | $\hat{y}_{t+h} = L_t + h \cdot T_t + S_{t+h-m}$ |
| **Holt-Winters Multiplicative (Triple ES)** | Level + Trend + Seasonality | $\alpha, \beta, \gamma$ | $\hat{y}_{t+h} = (L_t + h \cdot T_t) \cdot S_{t+h-m}$ |

*Keterangan: $m$ adalah panjang periode musiman (misal $m = 12$ untuk data bulanan dengan siklus tahunan, atau $m = 7$ untuk data harian dengan siklus mingguan).*

---

## 5. Perbandingan Hasil Model pada Studi Kasus E-Commerce

Pada dataset praktikum [`penjualan_bulanan_ecommerce.csv`](../../datasets/penjualan_bulanan_ecommerce.csv) (36 bulan penjualan *e-commerce* Indonesia dengan tren pertumbuhan + lonjakan tanggal kembar **11.11** & **12.12**), kita melatih model pada 24 bulan pertama (2024–2025) lalu mengujinya pada 12 bulan terakhir (2026):

<p align="center">
  <img src="./assets/04_perbandingan_ses_holt_hw.svg" alt="Animasi Perbandingan SES, Holt, dan Holt-Winters" width="100%"/>
</p>

| Model | Pola yang Ditangkap | MAE (Rp Juta) | RMSE (Rp Juta) | MAPE (%) | Kesimpulan |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Simple (SES)** | Level saja | 24,61 | 30,40 | 10,95% | Gagal mengikuti tren naik & lonjakan musiman |
| **Holt (Double ES)** | Level + Trend | 16,16 | 18,30 | 7,93% | Menangkap tren naik, tapi melewati puncak 11.11 & 12.12 |
| **Holt-Winters (Triple ES)** | **Level + Trend + Seasonality** | **3,41** | **4,29** | **1,63%** | **Paling akurat!** Menangkap tren & siklus tanggal kembar |

---

## 6. Diagram Alur Praktikum (*End-to-End Workflow*)

Ikuti alur kerja berikut saat mengerjakan notebook praktikum Modul 10:

```mermaid
flowchart LR
    S1["1. Load Dataset<br/>penjualan_bulanan_ecommerce.csv"] --> S2["2. Visualisasi &<br/>Dekomposisi<br/>(Level, Trend, Seasonal, Noise)"]
    S2 --> S3["3. Split Chronological<br/>Train (24 bln) & Test (12 bln)<br/>(Jangan di-shuffle!)"]
    S3 --> S4["4. Fitting Model<br/>SES, Holt, Holt-Winters<br/>(statsmodels)"]
    S4 --> S5["5. Evaluasi Akurasi<br/>MAE, RMSE, MAPE"]
    S5 --> S6["6. Refit & Forecast<br/>6–12 Bulan ke Depan"]
    S6 --> S7["7. Business Insights<br/>Stok, Promo 11.11/12.12,<br/>Target Revenue"]

    style S1 fill:#1E293B,stroke:#94A3B8,color:#F8FAFC
    style S2 fill:#1E293B,stroke:#38BDF8,color:#F8FAFC
    style S3 fill:#451A03,stroke:#F59E0B,color:#FEF3C7
    style S4 fill:#1E293B,stroke:#A78BFA,color:#F8FAFC
    style S5 fill:#1E293B,stroke:#FB7185,color:#F8FAFC
    style S6 fill:#064E3B,stroke:#34D399,color:#ECFDF5
    style S7 fill:#1E3A8A,stroke:#60A5FA,color:#EFF6FF
```

> ⚠️ **Aturan Penting Time Series:** Jangan pernah mengacak (*random shuffle*) data saat membagi *Train* dan *Test*! Pembagian wajib dilakukan **secara kronologis** (masa lalu untuk melatih, masa yang lebih baru untuk menguji) agar tidak terjadi *data leakage*.

---

## 🛠️ File Praktikum Modul 10

| File | Deskripsi |
| :--- | :--- |
| [`modul_10_forecasting_exponential_smoothing.ipynb`](./modul_10_forecasting_exponential_smoothing.ipynb) | Notebook praktikum lengkap (dekomposisi, SES manual & `statsmodels`, Holt, Holt-Winters, evaluasi MAE/RMSE/MAPE, forecast, dan kode animasi `FuncAnimation`). |
| [`simulasi_interaktif.html`](./simulasi_interaktif.html) | Simulator interaktif berbasis browser — geser slider $\alpha, \beta, \gamma$ untuk melihat perubahan bobot eksponensial, kurva forecast, dan MAPE secara *real-time*. |
| [`../../datasets/penjualan_bulanan_ecommerce.csv`](../../datasets/penjualan_bulanan_ecommerce.csv) | Dataset transaksi bulanan *e-commerce* (36 bulan, Jan 2024 – Des 2026). |

### Cara Menjalankan
1. **Notebook (Python / Google Colab):**
   - Pastikan paket terpasang: `pip install -r ../../requirements.txt` (membutuhkan `statsmodels`).
   - Buka [`modul_10_forecasting_exponential_smoothing.ipynb`](./modul_10_forecasting_exponential_smoothing.ipynb) melalui VS Code, Jupyter Notebook, atau Google Colab.
2. **Simulator Interaktif (Tanpa Instalasi):**
   - Unduh / buka langsung file [`simulasi_interaktif.html`](./simulasi_interaktif.html) di browser (Chrome/Edge/Firefox) untuk bereksperimen dengan parameter $\alpha, \beta, \gamma$ secara interaktif.

---

## 📝 Tugas & Studi Kasus Praktikum

Kerjakan tugas berikut pada bagian akhir notebook atau gunakan [`templates/template_laporan_praktikum.ipynb`](../../templates/template_laporan_praktikum.ipynb):

1. **Eksperimen Parameter $\alpha$ (SES):**
   - Bandingkan hasil *Simple Exponential Smoothing* dengan $\alpha = 0.1$, $\alpha = 0.5$, dan $\alpha = 0.9$ pada data `penjualan_juta`.
   - Plot ketiga kurva dalam satu grafik dan jelaskan perbedaannya terhadap responsivitas dan *noise*.
2. **Pembandingan Model (SES vs Holt vs Holt-Winters):**
   - Lakukan pembagian kronologis (Train: 24 bulan pertama, Test: 12 bulan terakhir).
   - Hitung **MAE**, **RMSE**, dan **MAPE** untuk ketiga model (termasuk membandingkan `seasonal='add'` vs `seasonal='mul'` pada Holt-Winters).
3. **Forecasting & Rekomendasi Bisnis Digital:**
   - Gunakan model terbaik untuk memprediksi **jumlah transaksi (`jumlah_transaksi`)** selama **6 bulan ke depan (Jan–Jun 2027)**.
   - Tuliskan minimal **3 rekomendasi keputusan bisnis** untuk tim operasional & pemasaran (misalnya: persiapan stok gudang, kapasitas kurir/CS, dan alokasi *budget* iklan menjelang periode puncak).

### 📊 Rubrik Penilaian Singkat

| Komponen | Bobot | Indikator |
| :--- | :---: | :--- |
| Eksplorasi & Dekomposisi Time Series | 20% | Visualisasi rapi + interpretasi tepat terhadap Level, Trend, Seasonality, Noise |
| Implementasi Model & Eksperimen Parameter | 30% | Kode SES, Holt, Holt-Winters berjalan tanpa error + split kronologis benar |
| Evaluasi Akurasi (MAE, RMSE, MAPE) | 20% | Perbandingan metrik jelas dan pemilihan model terbaik beralasan |
| Interpretasi & Rekomendasi Bisnis | 30% | Rekomendasi strategis terukur, relevan dengan angka forecast |

---

*Program Studi S1 Bisnis Digital — Telkom University Surabaya*
