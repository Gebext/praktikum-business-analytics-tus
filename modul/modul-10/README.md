# Modul 10 — Time Series Forecasting: Exponential Smoothing

![Modul](https://img.shields.io/badge/Modul-10-E11D48?style=flat-square)
![Topik](https://img.shields.io/badge/Topik-Time%20Series%20Forecasting-2563EB?style=flat-square)
![Metode](https://img.shields.io/badge/Metode-SES%20%7C%20Holt%20%7C%20Holt--Winters-10B981?style=flat-square)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gebext/praktikum-business-analytics-tus/blob/main/modul/modul-10/Exponential_Smoothing_SES_Holt_HoltWinters.ipynb)

> **Program Studi S1 Bisnis Digital — Telkom University Surabaya**  
> Mata Kuliah: **Praktikum Business Analytics**

---

## 🎯 Tujuan Praktikum

Setelah menyelesaikan Modul 10 ini, mahasiswa mampu:
1. Memahami konsep **Forecasting** dan karakteristik data **Time Series** dalam konteks bisnis digital.
2. Mengidentifikasi **4 pola utama Time Series** (*Trend*, *Seasonality*, *Noise*, dan *Level*) serta membedakan *seasonal additive* vs *multiplicative* melalui `seasonal_decompose`.
3. Memahami prinsip **Exponential Smoothing** (*bobot eksponensial yang lebih besar pada data terbaru*) dan mengoptimalkan parameternya menggunakan `statsmodels`.
4. Membangun dan membandingkan 5 variasi model: **SES**, **Holt (Linear)**, **Holt (Damped)**, **Holt-Winters Additive**, dan **Holt-Winters Multiplicative**.
5. Mengevaluasi model menggunakan `scikit-learn` (**MAE, MSE, RMSE, MAPE, $R^2$**) dan melakukan *forecasting* 12 bulan ke depan menggunakan model terbaik.

---

## 🧠 Peta Konsep Modul 10

Diagram alur berikut merangkum keterkaitan antara **Forecasting**, **Time Series**, **4 Pola Data**, dan **Exponential Smoothing** hingga pemilihan model yang tepat:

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
    TS_DEF --> POLA["4 Pola pada Time Series:<br/>1. Trend (arah naik/turun)<br/>2. Seasonality (pola berulang, mis. tanggal kembar/tahunan)<br/>3. Noise (perubahan acak)<br/>4. Level (titik tengah aktual)"]

    %% Cabang 3: Exponential Smoothing
    ROOT --> ES["Exponential Smoothing"]
    ES --> ES_DEF["Metode forecasting yang memberi<br/>bobot lebih besar pada data terbaru"]
    ES_DEF --> ES_KEY["Prinsip Utama:<br/>Tidak menganggap semua data masa lalu<br/>sama pentingnya"]

    %% Titik Temu: Pemilihan Metode
    POLA --> MATCH{"Sesuaikan Pola Time Series<br/>dengan Varian Exponential Smoothing"}
    ES_KEY --> MATCH

    MATCH -->|"Hanya Level"| M1["SES (Simple Exponential Smoothing)<br/>Parameter: α"]
    MATCH -->|"Level + Trend"| M2["Holt / HES (Double Exponential Smoothing)<br/>Parameter: α, β (+ φ jika damped)"]
    MATCH -->|"Level + Trend + Seasonal"| M3["Holt-Winters (Triple Exponential Smoothing)<br/>Parameter: α, β, γ (Add / Mul)"]

    style ROOT fill:#0F172A,stroke:#38BDF8,stroke-width:2px,color:#F8FAFC
    style GOAL fill:#1E3A8A,stroke:#60A5FA,color:#EFF6FF
    style POLA fill:#451A03,stroke:#F59E0B,color:#FEF3C7
    style ES_KEY fill:#4C0519,stroke:#FB7185,color:#FFE4E6
    style MATCH fill:#064E3B,stroke:#34D399,stroke-width:2px,color:#ECFDF5
```

---

## 1. Konsep Time Series & Forecasting

- **Forecasting:** memprediksi nilai yang akan terjadi pada masa depan berdasarkan pola data historis.
- **Time Series:** data yang dicatat **berurutan menurut waktu** dengan interval tetap (harian, bulanan, kuartalan, dst.).
- Pada praktikum ini kita menggunakan dataset [`data_penjualan.csv`](./data_penjualan.csv) yang berisi **72 data bulanan (`2018-01-01` s/d `2023-12-01`)** untuk memproyeksikan penjualan **12 bulan ke depan (2024)**.

<p align="center">
  <img src="./assets/01_konsep_forecasting_timeseries.svg" alt="Animasi Konsep Time Series Forecasting" width="100%"/>
</p>

---

## 2. Empat Pola Utama pada Data Time Series

Sebelum memilih metode, kita melihat pola data melalui plot dan `seasonal_decompose(y, model="multiplicative", period=12)`:

<p align="center">
  <img src="./assets/02_empat_pola_timeseries.svg" alt="Animasi 4 Pola Time Series" width="100%"/>
</p>

| No | Komponen | Definisi | Pengamatan pada `data_penjualan.csv` |
| :-: | :--- | :--- | :--- |
| **1** | **Trend ($b_t$)** | Kecenderungan arah penjualan jangka panjang (naik/turun). | Penjualan naik konsisten dari ~85 (2018) hingga ~281 (2023). |
| **2** | **Seasonality ($s_t$)** | Pola berulang dengan periode tetap (misal tanggal kembar atau siklus tahunan). | Pola berulang tiap **12 bulan** (puncak di Juni–Juli, lembah di Des–Jan) dengan amplitudo yang ikut membesar → **multiplicative**. |
| **3** | **Noise / Residual ($\varepsilon_t$)** | Fluktuasi acak yang tidak bisa dijelaskan pola utama. | Acak di sekitar `1.0` (model *multiplicative*) atau `0` (model *additive*). |
| **4** | **Level ($\ell_t$)** | Titik tengah (*baseline*) aktual data setelah efek musiman dan acak dibersihkan. | Nilai rata-rata dasar penjualan yang terus bergeser naik setiap tahun. |

---

## 3. Prinsip Kerja Exponential Smoothing

**Exponential Smoothing** membuat forecast dari **rata-rata tertimbang** data masa lalu, dengan prinsip utama: **tidak menganggap semua data masa lalu sama pentingnya** — data terbaru mendapat bobot paling besar dan meluruh secara eksponensial untuk periode yang semakin lama:

$$w_k = \alpha (1 - \alpha)^k, \quad 0 < \alpha \le 1$$

Contoh pada $\alpha = 0.5$: bobotnya $0.5 \rightarrow 0.25 \rightarrow 0.125 \rightarrow 0.0625 \rightarrow \dots$

<p align="center">
  <img src="./assets/03_bobot_exponential_smoothing.svg" alt="Animasi Peluruhan Bobot Exponential Smoothing" width="100%"/>
</p>

- Nilai parameter ($\alpha, \beta, \gamma$) **mendekati 1** → model cepat bereaksi terhadap data terbaru (*ingatan pendek*).
- Nilai parameter **mendekati 0** → model lebih halus/stabil, mengandalkan riwayat panjang (*ingatan panjang*).
- Di `statsmodels`, parameter ini **dicari otomatis** dengan meminimalkan **SSE (*Sum of Squared Errors*)** pada data latih.

---

## 4. Diagram Alur Pemilihan Metode Exponential Smoothing

```mermaid
flowchart TD
    START(["Mulai: Plot & seasonal_decompose<br/>Data Time Series"]) --> Q1{"Apakah data memiliki<br/>pola TREND (naik/turun)?"}

    Q1 -->|"Tidak"| Q2A{"Apakah ada pola<br/>SEASONALITY berulang?"}
    Q1 -->|"Ya"| Q2B{"Apakah ada pola<br/>SEASONALITY berulang?"}

    Q2A -->|"Tidak"| SES["SES (Simple Exponential Smoothing)<br/>Komponen: Level (α)<br/>Forecast: Garis datar"]
    Q2A -->|"Ya"| HW_NT["Holt-Winters (Tanpa Trend)<br/>Komponen: Level (α) + Seasonal (γ)"]

    Q2B -->|"Tidak"| Q_DAMP{"Forecast jangka panjang /<br/>perlu redaman tren?"}
    Q_DAMP -->|"Tidak"| HOLT["Holt Linear (Double / HES)<br/>Komponen: Level (α) + Trend (β)<br/>Forecast: Garis miring lurus"]
    Q_DAMP -->|"Ya"| HOLT_D["Holt Damped Trend<br/>Parameter: α, β, φ<br/>Forecast: Miring lalu melandai"]

    Q2B -->|"Ya"| Q3{"Bagaimana tinggi gelombang<br/>musiman saat level naik?"}
    Q3 -->|"Konstan / atau ada nilai ≤ 0"| HWA["Holt-Winters Additive (Triple ES)<br/>trend='add', seasonal='add'<br/>Parameter: α, β, γ"]
    Q3 -->|"Makin besar & semua data > 0"| HWM["Holt-Winters Multiplicative (Triple ES)<br/>trend='add', seasonal='mul'<br/>Parameter: α, β, γ"]

    style START fill:#0F172A,stroke:#38BDF8,color:#F8FAFC
    style SES fill:#881337,stroke:#FB7185,color:#FFE4E6
    style HOLT fill:#78350F,stroke:#F59E0B,color:#FEF3C7
    style HOLT_D fill:#78350F,stroke:#F59E0B,color:#FEF3C7
    style HWA fill:#3B0764,stroke:#C084FC,color:#F3E8FF
    style HWM fill:#064E3B,stroke:#34D399,stroke-width:2px,color:#ECFDF5
```

### Ringkasan Rumus & Parameter

| Metode | Komponen | Parameter | Bentuk Forecast |
| :--- | :--- | :---: | :--- |
| **SES** | Level ($\ell_t$) | $\alpha$ | Garis datar: $\hat{y}_{t+h} = \ell_t$ |
| **Holt (Linear)** | Level + Trend ($\ell_t, b_t$) | $\alpha, \beta$ | Garis miring: $\hat{y}_{t+h} = \ell_t + h\,b_t$ |
| **Holt (Damped)** | Level + Damped Trend | $\alpha, \beta, \phi$ | Garis melandai: $\hat{y}_{t+h} = \ell_t + (\phi + \phi^2 + \dots + \phi^h)\,b_t$ |
| **Holt-Winters Add** | Level + Trend + Seasonal | $\alpha, \beta, \gamma$ | Gelombang konstan: $\hat{y}_{t+h} = \ell_t + h\,b_t + s_{t+h-m}$ |
| **Holt-Winters Mul** | Level + Trend + Seasonal | $\alpha, \beta, \gamma$ | Gelombang membesar: $\hat{y}_{t+h} = (\ell_t + h\,b_t)\,s_{t+h-m}$ |

---

## 5. Hasil Evaluasi 5 Model pada `data_penjualan.csv` (Test: 2023)

Pembagian data dilakukan **secara kronologis** (tanpa diacak):
- **Train:** 60 bulan (`2018-01-01` → `2022-12-01`)
- **Test:** 12 bulan (`2023-01-01` → `2023-12-01`)

<p align="center">
  <img src="./assets/04_perbandingan_ses_holt_hw.svg" alt="Animasi Perbandingan Model pada Data Uji 2023" width="100%"/>
</p>

### Tabel Evaluasi (`sklearn.metrics`, diurutkan berdasarkan RMSE terkecil)

| Peringkat | Model | MAE | MSE | RMSE | MAPE (%) | $R^2$ |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: |
| **1** | **Holt-Winters Mul** (`trend="add", seasonal="mul"`) | **3,190** | **14,181** | **3,766** | **1,423%** | **0,987** |
| 2 | Holt-Winters Add (`trend="add", seasonal="add"`) | 11,402 | 211,539 | 14,544 | 4,536% | 0,801 |
| 3 | SES (`SimpleExpSmoothing`) | 52,999 | 3873,299 | 62,236 | 21,350% | -2,639 |
| 4 | Holt (damped) | 55,958 | 4213,655 | 64,913 | 22,636% | -2,959 |
| 5 | Holt (linear) | 60,872 | 4785,699 | 69,179 | 24,813% | -3,496 |

> 💡 **Insight Penting:**
> - **SES** dan **Holt** menghasilkan error sangat besar ($R^2$ negatif) karena tidak memiliki komponen *seasonal*.
> - **Holt-Winters Multiplicative** unggul jauh (**MAPE 1,42%**) karena amplitudo musiman pada dataset ikut membesar seiring naiknya level penjualan.
> - Jadikan **MAE / RMSE / MAPE** sebagai patokan utama evaluasi time series (jangan hanya mengandalkan $R^2$).

### Proyeksi 12 Bulan ke Depan (2024) — Refit Model Terbaik (`Holt-Winters Mul`)

| Bulan | Jan 24 | Feb 24 | Mar 24 | Apr 24 | Mei 24 | Jun 24 | Jul 24 | Agu 24 | Sep 24 | Okt 24 | Nov 24 | Des 24 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Forecast** | 204,52 | 219,61 | 248,40 | 278,93 | 299,64 | **310,67** | 303,30 | 288,03 | 259,22 | 233,58 | 220,20 | 216,76 |

---

## 6. Diagram Alur Langkah Praktikum (*Workflow Notebook*)

```mermaid
flowchart LR
    S1["1. Load CSV<br/>data_penjualan.csv<br/>asfreq('MS')"] --> S2["2. Eksplorasi &<br/>seasonal_decompose<br/>(multiplicative, m=12)"]
    S2 --> S3["3. Split Kronologis<br/>Train: 60 bln (2018–22)<br/>Test: 12 bln (2023)"]
    S3 --> S4["4. Fitting 5 Model<br/>SES, Holt (Linear/Damped),<br/>Holt-Winters (Add/Mul)"]
    S4 --> S5["5. Evaluasi sklearn<br/>MAE, MSE, RMSE,<br/>MAPE, R²"]
    S5 --> S6["6. Refit Seluruh Data<br/>& Forecast 12 Bulan<br/>(2024)"]

    style S1 fill:#1E293B,stroke:#94A3B8,color:#F8FAFC
    style S2 fill:#1E293B,stroke:#38BDF8,color:#F8FAFC
    style S3 fill:#451A03,stroke:#F59E0B,color:#FEF3C7
    style S4 fill:#1E293B,stroke:#A78BFA,color:#F8FAFC
    style S5 fill:#1E293B,stroke:#FB7185,color:#F8FAFC
    style S6 fill:#064E3B,stroke:#34D399,color:#ECFDF5
```

---

## 🛠️ File Praktikum Modul 10

| File | Deskripsi |
| :--- | :--- |
| [`Exponential_Smoothing_SES_Holt_HoltWinters.ipynb`](./Exponential_Smoothing_SES_Holt_HoltWinters.ipynb) | Notebook praktikum (19 cell kode: load CSV, dekomposisi 2×2, split train–test, SES, Holt linear/damped, HW additive/multiplicative, evaluasi MAE/MSE/RMSE/MAPE/$R^2$ tiap model, visualisasi akhir, & proyeksi 2024). |
| [`data_penjualan.csv`](./data_penjualan.csv) | Dataset praktikum (`Date,Penjualan`, 72 bulan: Jan 2018 – Des 2023). |
| [`simulasi_interaktif.html`](./simulasi_interaktif.html) | Simulator interaktif berbasis browser — geser slider $\alpha, \beta, \gamma, \phi$ untuk melihat perubahan bobot eksponensial, kurva prediksi 2023, dan MAPE secara *real-time*. |

### 🚀 Cara Menjalankan Praktikum
1. **Google Colab (1 Klik):** Klik tombol **Open in Colab** di bagian atas halaman ini, unduh [`data_penjualan.csv`](./data_penjualan.csv), lalu upload ke folder `/content/` pada panel *Files* Colab sebelum menjalankan Cell 2 (`pd.read_csv('/content/data_penjualan.csv')`).
2. **Lokal (VS Code / Jupyter):**
   - Ubah path pada Cell 2 dari `'/content/data_penjualan.csv'` menjadi `'data_penjualan.csv'`, lalu jalankan notebook dari folder `modul/modul-10/`.
3. **Simulator Interaktif:** Buka langsung [`simulasi_interaktif.html`](./simulasi_interaktif.html) di browser tanpa perlu instalasi Python.

---

## ⚠️ Kesalahan yang Sering Terjadi (Checklist Praktikum)

- ❌ **Mengacak data** saat split train–test (wajib berurutan waktu).
- ❌ Index bukan `DatetimeIndex` atau tidak punya `freq` (`asfreq("MS")`).
- ❌ Memakai `seasonal="mul"` pada data yang mengandung angka `0` atau negatif.
- ❌ Data latih kurang dari **2 siklus musiman penuh** (misal kurang dari 24 bulan untuk $m = 12$).
- ❌ Salah mengatur `seasonal_periods` (bulanan = `12`, kuartalan = `4`, harian pola mingguan = `7`).
- ❌ Menilai kualitas model time series hanya dari nilai **$R^2$**.

---

*Program Studi S1 Bisnis Digital — Telkom University Surabaya*
