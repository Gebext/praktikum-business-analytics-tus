# Modul 3 — Data Modelling: Regresi Linier (*Simple & Multiple*)

![Modul](https://img.shields.io/badge/Modul-03-8B5CF6?style=flat-square)
![Topik](https://img.shields.io/badge/Topik-Data%20Modelling%20%E2%80%94%20Regresi-2563EB?style=flat-square)
![Tools](https://img.shields.io/badge/Tools-Python%20%7C%20Colab%20%7C%20Scikit--Learn%20%7C%20Statsmodels-10B981?style=flat-square)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gebext/praktikum-business-analytics-tus/blob/main/modul/modul-03/Modul_03_Data_Modelling_Regresi.ipynb)

> **Program Studi S1 Bisnis Digital — Fakultas Ekonomi dan Bisnis, Telkom University Surabaya**  
> Mata Kuliah: **Praktikum Business Analysis / Business Analytics**  
> *Disusun berdasarkan Modul 3 Tim Asisten Praktikum Bisnis Digital, diperkaya dengan analogi pemula, bedah hitung manual lengkap, 4 visualisasi animasi SVG, serta Lab Regresi Interaktif*

---

## 🎯 Tujuan Praktikum

Setelah menyelesaikan Modul 3 ini, mahasiswa mampu:
1. **Menyimpulkan konsep *Regression Model*** (perbedaan variabel dependen $Y$ vs independen $X$, cara kerja **OLS / *Ordinary Least Squares***, serta mengenal 5 jenis teknik regresi).
2. **Mengimplementasikan persamaan model regresi secara manual** ($Y = a + bX$), mulai dari menghitung rata-rata, $S_{XX}$, $S_{YY}$, $S_{XY}$, gradien ($b$), intersep ($a$), prediksi data baru, hingga **Koefisien Korelasi ($r$)** dan **Koefisien Determinasi ($R^2$)**.
3. **Mengimplementasikan model regresi linier menggunakan Python di Google Colab** (`statsmodels` OLS untuk seleksi fitur signifikan + `scikit-learn` `LinearRegression` untuk prediksi), mengevaluasi performanya (`MAE`, `MSE`, `RMSE`, `R²`), memvisualisasikan hasilnya, dan melakukan prediksi pada data bisnis baru.

---

## 🧠 Peta Konsep Modul 3

```mermaid
flowchart TD
    ROOT["Modul 3: Data Modelling — Regresi<br/>(Memprediksi Angka Kontinu dengan Python)"]

    ROOT --> CON["1. Konsep Dasar Regresi"]
    CON --> EQ["Persamaan Garis:<br/>Y = a + bX (atau y = mx + c)<br/>a = Intersep, b = Gradien/Slope"]
    CON --> OLS["Cara Kerja OLS:<br/>Cari 1 garis dengan total<br/>kuadrat error (Σ eᵢ²) terkecil"]

    ROOT --> TYPES["2. Lima Jenis Teknik Regresi"]
    TYPES --> T1["Linear (Garis Lurus)"]
    TYPES --> T2["Ridge (L2) & Lasso (L1)"]
    TYPES --> T3["Elastic Net (L1 + L2)"]
    TYPES --> T4["Logistic (Probabilitas 0–1)"]
    TYPES --> T5["Polynomial (Kurva Non-Linear)"]

    ROOT --> MATH["3. Hitung Manual (Iklan IoT)"]
    MATH --> M1["X̄, Ȳ → Sₓₓ, Sᵧᵧ, Sₓᵧ → b & a"]
    MATH --> M2["Prediksi Ŷ(X=25) ≈ 49 unit"]
    MATH --> M3["Korelasi r = 0,76 (Kuat)<br/>Determinasi R² = 57,76%"]

    ROOT --> PY["4. Praktik Python (Data Bersih Modul 2)"]
    PY --> P1["OLS Summary (statsmodels)<br/>Cek P>|t| < 0,05 (Buang Divisi!)"]
    PY --> P2["Train/Test Split + LinearRegression<br/>Fitur: Usia & LamaKerja → Target: Gaji"]
    PY --> P3["Evaluasi & Visualisasi:<br/>MAE, MSE, RMSE, R², regplot, Bar, Residual"]
    PY --> P4["Prediksi Kandidat Baru:<br/>Usia=30, LamaKerja=5 → Rp 6,34 Juta"]

    style ROOT fill:#0F172A,stroke:#38BDF8,stroke-width:2px,color:#F8FAFC
    style CON fill:#1E3A8A,stroke:#60A5FA,color:#EFF6FF
    style TYPES fill:#3B0764,stroke:#C084FC,color:#F3E8FF
    style MATH fill:#451A03,stroke:#F59E0B,color:#FEF3C7
    style PY fill:#064E3B,stroke:#34D399,color:#ECFDF5
```

---

## 1. Apa itu Regresi? (*Analogi "Penggaris Ajaib" untuk Orang Awam*)

**Regresi Linier** adalah metode *supervised machine learning* yang mencari hubungan matematis antara:
- **Variabel Independen ($X$ / Fitur / Penyebab):** informasi yang kita ketahui sebagai **input** (contoh: *lama penayangan iklan*, *usia*, *lama kerja*).
- **Variabel Dependen ($Y$ / Target / Akibat):** **angka kontinu** yang ingin kita **prediksi** sebagai **output** (contoh: *jumlah produk terjual*, *gaji karyawan*, *omzet penjualan*).

> 💡 **Analogi "Penggaris Ajaib" (Tanpa Rumus Rumit):**  
> Bayangkan Anda punya catatan 10 kampanye iklan sebelumnya di atas kertas grafik. Setiap kampanye adalah satu titik: makin lama iklannya tayang ke kanan ($X$), makin banyak produk terjual ke atas ($Y$).  
> Sekarang bos bertanya: *"Kalau minggu depan kita pasang iklan selama 25 satuan waktu, kira-kira laku berapa unit?"*  
> Anda mengambil **sebuah penggaris lurus** dan meletakkannya menembus di tengah-tengah sebaran titik tersebut sepas mungkin. Lalu Anda lihat angka `25` di sumbu mendatar ($X$), tarik ke atas sampai menyentuh penggaris, lalu lihat ke kiri ($Y$): ketemu **~49 unit**!  
> **Nah, "penggaris lurus terbaik" itulah yang disebut Model Regresi Linier!**

### Bedanya Regresi vs Klasifikasi (Biar Tidak Tertukar dengan Modul 4!)

| Pertanyaan Bisnis | Output yang Diprediksi | Metode yang Dipakai |
| :--- | :--- | :--- |
| *"Berapa **Rupiah gaji** kandidat dengan pengalaman 5 tahun?"* | **Angka kontinu** (`Rp 6.340.000`) | ✅ **Regresi** *(Modul 3 ini)* |
| *"Berapa **unit produk IoT** yang akan terjual jika iklan tayang 25 minggu?"* | **Angka kontinu** (`49 unit`) | ✅ **Regresi** *(Modul 3 ini)* |
| *"Apakah pelanggan ini akan **berhenti berlangganan (Churn)** atau **Tidak**?"* | **Kategori / Label** (`Ya` / `Tidak`) | ➡️ **Klasifikasi** *(Modul 4)* |

### Anatomi Persamaan $Y = a + bX$ (atau $y = mx + c$)

<p align="center">
  <img src="./assets/01_konsep_regresi_analogi.svg" alt="Animasi Analogi Penggaris Ajaib dan Anatomi Persamaan Regresi Linier" width="100%"/>
</p>

- **$Y$ (atau $\hat{Y}$):** Nilai prediksi (*output*) yang dicari.
- **$X$:** Nilai input (*fitur*). Jika fitur lebih dari satu ($X_1, X_2, \dots$), disebut **Regresi Linier Berganda (*Multiple Linear Regression*)**: $\hat{Y} = a + b_1 X_1 + b_2 X_2$.
- **$a$ (atau $c$, *Intercept*):** Nilai dasar $Y$ ketika $X = 0$. Contoh: penjualan organik tanpa iklan (`18,95 unit`) atau gaji pokok awal.
- **$b$ (atau $m$, *Slope / Gradien / Koefisien*):** Seberapa besar $Y$ berubah setiap kali $X$ naik **1 satuan**.
  - Jika $b > 0$ (**positif**): garis naik ke kanan (*makin besar $X$, makin besar $Y$*).
  - Jika $b < 0$ (**negatif**): garis turun ke kanan (*makin besar $X$, makin kecil $Y$*, misal harga naik → jumlah order turun).

---

## 2. Bagaimana Komputer Menemukan "Garis Terbaik"? (*Ordinary Least Squares / OLS*)

Kalau 10 orang disuruh meletakkan penggaris di atas sebaran titik yang sama, bisa muncul 10 kemiringan garis yang berbeda. Lalu garis mana yang **paling benar secara matematis**?

Jawabannya adalah metode **OLS (*Ordinary Least Squares* / Metode Kuadrat Terkecil)**:
1. Untuk setiap titik data $i$, hitung selisih vertikal antara **kenyataan ($Y_i$)** dan **tebakan garis ($\hat{Y}_i$)**. Selisih ini disebut **Residual / Error ($e_i = Y_i - \hat{Y}_i$)**.
2. **Kuadratkan** setiap error menjadi $e_i^2$ — secara visual ini sama seperti menggambar **kotak persegi** di samping tiap error!
   - *Mengapa harus dikuadratkan?* Pertama, agar error positif (`+10`) dan negatif (`-10`) tidak saling meniadakan menjadi `0`. Kedua, agar error yang meleset sangat jauh mendapat "hukuman" jauh lebih berat!
3. Jumlahkan seluruh luas kotak error tersebut: $\text{SSE} = \sum_{i=1}^{n} (Y_i - \hat{Y}_i)^2$.
4. Komputer memilih **SATU garis unik** yang membuat total luas kotak error ($\text{SSE}$) **paling kecil (minimum)**!

<p align="center">
  <img src="./assets/02_ols_residual_kuadrat.svg" alt="Animasi Cara Kerja OLS Ordinary Least Squares dan Kuadrat Residual" width="100%"/>
</p>

> 🎮 **Ingin merasakan sendiri cara kerja OLS?** Buka [`simulasi_interaktif.html`](./simulasi_interaktif.html) di browser, geser-geser sendiri slider **a** dan **b**, lalu tekan **"✨ Animasi Cari Garis Terbaik (OLS)"**!

---

## 3. Mengenal 5 Jenis Teknik Regresi (Sesuai Modul 3 PDF)

Tidak semua masalah bisnis cocok dengan garis lurus biasa. Berikut 5 teknik regresi populer dan panduan awam kapan harus memakainya:

<p align="center">
  <img src="./assets/03_lima_jenis_regresi.svg" alt="Animasi Peta 5 Jenis Teknik Regresi" width="100%"/>
</p>

| No | Jenis Regresi | Cara Kerja Sederhana (Bahasa Awam) | Kapan Harus Dipakai? |
| :-: | :--- | :--- | :--- |
| **1** | **Regresi Linier** *(Linear Regression)* | Menarik **garis lurus** (1 fitur) atau bidang datar (banyak fitur) menggunakan OLS. | Hubungan input & target cenderung lurus (*baseline* pertama yang wajib dicoba!). |
| **2** | **Regresi Ridge (L2) & Lasso (L1)** | Menambahkan **penalti (rem)** pada besarnya koefisien $w$ agar model tidak menghafal *noise* (*overfitting*). **Ridge** mengecilkan bobot fitur lemah mendekati nol; **Lasso** bisa memotong bobot fitur tak berguna menjadi **tepat 0** (sekaligus seleksi fitur!). | Saat fitur sangat banyak atau antar fitur saling berkorelasi kuat (*multikolinearitas*). |
| **3** | **Regresi Elastic Net** *(Regresi Elastis)* | Menggabungkan **penalti L1 (Lasso) + L2 (Ridge)** sekaligus dalam satu model. | Saat fitur banyak, sebagian tidak relevan (butuh seleksi Lasso), dan sebagian lagi saling berkorelasi (butuh stabilitas Ridge). |
| **4** | **Regresi Logistik** *(Logistic Regression)* | Menggunakan kurva berbentuk huruf **S (*Sigmoid*)** untuk memprediksi **probabilitas 0%–100%** alih-alih angka bebas. | Saat variabel target $Y$ bersifat **kategori/biner** (mis. `Ya/Tidak`, `Churn/Bertahan`, `Lunas/Macet`). |
| **5** | **Regresi Polinomial** *(Polynomial Regression)* | Menambahkan suku pangkat ($X^2, X^3, \dots$) agar garis bisa **melengkung** mengikuti data non-linear. | Saat pola data jelas melengkung (mis. efek iklan yang awalnya naik cepat lalu mengalami titik jenuh). *Hati-hati: pangkat terlalu tinggi bikin overfitting!* |

---

## 4. Bedah Rumus & Hitung Manual Langkah-demi-Langkah (Studi Kasus PDF)

Untuk benar-benar paham apa yang terjadi di balik layar Python, mari kita bedah tuntas **studi kasus resmi Modul 3 PDF**:

> **Soal:** Tabel berikut mencatat hubungan antara **Lama Penayangan Iklan ($X$)** dan **Penjualan Produk *Internet of Things (IoT)* ($Y$)** pada 10 observasi.  
> **Pertanyaan:** Berapa prediksi penjualan produk IoT jika iklan ditayangkan selama **$X = 25$**, berapa **Koefisien Korelasi ($r$)**, dan berapa **Koefisien Determinasi ($R^2$)**?

### Rumus Regresi Linier Sederhana (OLS)

$$Y = a + bX \qquad \text{dengan} \qquad b = \frac{S_{XY}}{S_{XX}}, \qquad a = \bar{Y} - b\bar{X}$$

$$S_{XX} = \sum_{i=1}^{n}(X_i - \bar{X})^2, \qquad S_{YY} = \sum_{i=1}^{n}(Y_i - \bar{Y})^2, \qquad S_{XY} = \sum_{i=1}^{n}(X_i - \bar{X})(Y_i - \bar{Y})$$

### Langkah 1 — Hitung Rata-Rata ($\bar{X}$ dan $\bar{Y}$)

$$\bar{X} = \frac{\sum X}{n} = \frac{20+40+20+30+10+10+20+20+20+30}{10} = \frac{220}{10} = \mathbf{22}$$

$$\bar{Y} = \frac{\sum Y}{n} = \frac{30+60+40+60+30+40+40+50+30+70}{10} = \frac{450}{10} = \mathbf{45}$$

### Langkah 2 — Tabel Pembantu Menghitung $S_{XX}$, $S_{YY}$, dan $S_{XY}$

Dengan tabel pembantu ini, setiap angka di rumus langsung kelihatan asal-usulnya (tidak ada yang "sulap"!):

| No | $X$ *(Lama Iklan)* | $Y$ *(Penjualan)* | $(X - \bar{X})$ | $(Y - \bar{Y})$ | $(X - \bar{X})^2$ | $(Y - \bar{Y})^2$ | $(X - \bar{X})(Y - \bar{Y})$ |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 01 | 20 | 30 | $-2$ | $-15$ | $4$ | $225$ | $+30$ |
| 02 | 40 | 60 | $+18$ | $+15$ | $324$ | $225$ | $+270$ |
| 03 | 20 | 40 | $-2$ | $-5$ | $4$ | $25$ | $+10$ |
| 04 | 30 | 60 | $+8$ | $+15$ | $64$ | $225$ | $+120$ |
| 05 | 10 | 30 | $-12$ | $-15$ | $144$ | $225$ | $+180$ |
| 06 | 10 | 40 | $-12$ | $-5$ | $144$ | $25$ | $+60$ |
| 07 | 20 | 40 | $-2$ | $-5$ | $4$ | $25$ | $+10$ |
| 08 | 20 | 50 | $-2$ | $+5$ | $4$ | $25$ | $-10$ |
| 09 | 20 | 30 | $-2$ | $-15$ | $4$ | $225$ | $+30$ |
| 10 | 30 | 70 | $+8$ | $+25$ | $64$ | $625$ | $+200$ |
| **Total ($\Sigma$)** | **220** | **450** | **0** | **0** | **$S_{XX} = 760$** | **$S_{YY} = 1.850$** | **$S_{XY} = 900$** |

> 💡 **Tips Anti-Salah Hitung:** Kolom $\sum(X - \bar{X})$ dan $\sum(Y - \bar{Y})$ **WAJIB berjumlah tepat `0`**! Kalau tidak `0`, berarti rata-rata atau pengurangan Anda masih keliru.

### Langkah 3 & 4 — Hitung Gradien ($b$), Intersep ($a$), dan Bentuk Persamaan

$$b = \frac{S_{XY}}{S_{XX}} = \frac{900}{760} = \mathbf{1{,}1842} \approx 1{,}18$$

$$a = \bar{Y} - b\bar{X} = 45 - (1{,}1842 \times 22) = 45 - 26{,}05 = \mathbf{18{,}95}$$

Maka **Model Regresi Linier Sederhana** yang terbentuk adalah:

$$\hat{Y} = 18{,}95 + 1{,}1842X \qquad (\text{dibulatkan: } \hat{Y} = 18{,}95 + 1{,}18X)$$

### Langkah 5 — Prediksi Penjualan Saat $X = 25$

$$\hat{Y} = 18{,}95 + (1{,}18 \times 25) = 18{,}95 + 29{,}50 = 48{,}45 \quad (\text{dengan } b=1{,}1842 \rightarrow \mathbf{48{,}55} \approx \mathbf{49\text{ buah}})$$

> ⚠️ **Catatan Konsistensi Satuan (*Business Analyst Tip*):** Pada soal PDF tertulis judul kolom *"dalam Minggu"* sedangkan kalimat soal menyebut *"25 hari"*, lalu angka `25` langsung disubstitusikan ke persamaan. Di proyek bisnis nyata, **pastikan satuan $X$ baru selalu sama dengan satuan $X$ data latih** sebelum dimasukkan ke rumus!

### Langkah 6 — Koefisien Korelasi ($r$) & Koefisien Determinasi ($R^2$)

$$r = \frac{S_{XY}}{\sqrt{S_{XX} \times S_{YY}}} = \frac{900}{\sqrt{760 \times 1.850}} = \frac{900}{\sqrt{1.406.000}} = \frac{900}{1.185{,}75} = \mathbf{0{,}759 \approx 0{,}76}$$

**Tabel Kriteria Koefisien Korelasi (Sesuai Modul 3 PDF):**

| Nilai $\|r\|$ | Kekuatan Korelasi | Interpretasi pada Studi Kasus Iklan IoT |
| :-: | :--- | :--- |
| `0,00 – 0,29` | Sangat Lemah | — |
| `0,30 – 0,49` | Lemah | — |
| `0,50 – 0,69` | Cukup | — |
| **`0,70 – 0,79`** | **Kuat** | ✅ **$r = +0{,}76$ (Kuat & Positif/Searah)**: makin lama iklan tayang, makin tinggi penjualan produk IoT! |
| `0,80 – 1,00` | Sangat Kuat | — |

**Koefisien Determinasi ($KD = R^2$):**

$$R^2 = r^2 = (0{,}76)^2 = \mathbf{0{,}5776} \quad (\mathbf{57{,}76\%})$$

**Makna Bisnis:** Sebesar **57,76%** naik-turunnya penjualan produk IoT dijelaskan oleh **lama penayangan iklan**. Sisanya sebesar **42,24%** dipengaruhi oleh faktor lain di luar model (misalnya harga, kualitas produk, kompetitor, promosi diskon, atau musim).

---

## 5. Cara Membaca "Rapor" Model Regresi di Python

Saat menjalankan OLS dan `scikit-learn` di Python, pemula sering kaget melihat banyak angka metrik. Gunakan panduan visual berikut untuk membacanya dalam 10 detik:

<p align="center">
  <img src="./assets/04_korelasi_r_dan_evaluasi.svg" alt="Animasi Membaca Rapor Model Regresi: r, R2, P-Value OLS, dan MAE/RMSE" width="100%"/>
</p>

| Metrik | Arti dalam Bahasa Sederhana | Kriteria Model yang Baik |
| :--- | :--- | :--- |
| **`P>\|t\|` (P-value OLS)** | Peluang bahwa pengaruh suatu fitur hanyalah kebetulan belaka. | **`< 0,05`** = Fitur signifikan ✅ (pertahankan). **`≥ 0,05`** = Tidak signifikan ❌ (buang agar model rapi). |
| **`R²` (*R-squared*)** | Persentase variasi target $Y$ yang berhasil dijelaskan oleh model (`0%–100%`). | Makin tinggi makin baik — dan **pastikan `R² Train ≈ R² Test`**! Jika `R² Train = 98%` tapi `R² Test = 30%`, itu tanda **Overfitting** (model cuma menghafal soal latihan!). |
| **`MAE`** *(Mean Absolute Error)* | Rata-rata melesetnya prediksi dalam **satuan asli** (misal Rupiah). | Makin kecil makin baik. Paling gampang dijelaskan ke atasan/klien! |
| **`MSE`** *(Mean Squared Error)* | Rata-rata kuadrat error (satuannya **Rupiah²**). | Makin kecil makin baik (sering dipakai algoritma saat optimasi). |
| **`RMSE`** *(Root MSE)* | Akar dari MSE — kembali ke **satuan asli** (Rupiah), tetapi menghukum berat jika ada prediksi yang meleset ekstrem. | Makin kecil makin baik. Jika `RMSE >> MAE`, berarti ada beberapa kasus *outlier* yang meleset jauh. |

---

## 6. Panduan Praktik Python & Google Colab (Lanjutan Dataset Bersih Modul 2)

Di Modul 2 kita sudah membersihkan `dataset_regresi_kotor.csv` menjadi **`dataset_regresi_bersih.csv`** (`121 karyawan × 7 kolom`: `Nama, Asal, Divisi, Usia, LamaKerja, Gaji, gender`). Sekarang kita bangun model **Multiple Linear Regression** untuk memprediksi **`Gaji`** sesuai alur Modul 3 PDF!

### Langkah 1 — Import Library & Muat Dataset Bersih
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

import statsmodels.formula.api as smf
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split
from sklearn import metrics
from sklearn.metrics import r2_score

df = pd.read_csv('dataset_regresi_bersih.csv')
df.head(5)
df.info()
df.describe()
```

### Langkah 2 — Pisahkan Kolom Teks vs Numerik & Audit Kesiapan
```python
obj = df.select_dtypes(include=['object'])   # Nama, Asal, gender
num = df.select_dtypes(exclude=['object'])   # Divisi, Usia, LamaKerja, Gaji

print(num.isna().sum())          # Wajib 0 semua!
print(num.duplicated().sum())    # Cek kombinasi angka sama (wajar jika 2 orang berbeda)
```

### Langkah 3 — OLS Regression (`statsmodels`) untuk Seleksi Fitur Signifikan
```python
statMDL = smf.ols('Gaji ~ Divisi + Usia + LamaKerja', data=num).fit()
print(statMDL.summary())
```
*Hasil kunci pada `dataset_regresi_bersih.csv` (121 baris):*
- `R-squared = 0.608`, `Adj. R-squared = 0.598`
- **`LamaKerja`**: koefisien `+Rp 216.259/thn`, **`P>|t| < 0.0001`** → ✅ **Sangat Signifikan!**
- **`Usia`**: koefisien `+Rp 56.358/thn`, **`P>|t| = 0.0009`** → ✅ **Signifikan!**
- **`Divisi`**: koefisien `+Rp 93.482`, **`P>|t| = 0.2055`** → ❌ **Tidak Signifikan (`≥ 0.05`) → Dibuang!**

### Langkah 4 — Train-Test Split & Latih Model `LinearRegression`
```python
X = df[['Usia', 'LamaKerja']]
y = df['Gaji']

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.20, random_state=42
)

model = LinearRegression()
model.fit(X_train, y_train)
```

### Langkah 5 — Prediksi, Evaluasi, Visualisasi, & Prediksi Karyawan Baru
```python
predictions = model.predict(X_test)

print('Coefficients:', model.coef_)
print('Intercept   :', model.intercept_)
print('MAE         :', metrics.mean_absolute_error(y_test, predictions))
print('MSE         :', metrics.mean_squared_error(y_test, predictions))
print('RMSE        :', np.sqrt(metrics.mean_squared_error(y_test, predictions)))
print('R² Train    :', r2_score(y_train, model.predict(X_train)))
print('R² Test     :', r2_score(y_test, predictions))

# Tabel perbandingan Actual vs Predicted vs Error
df2 = pd.DataFrame({'Actual': y_test, 'Predicted': predictions})
df2['Error'] = df2['Actual'] - df2['Predicted']

# Visualisasi Scatter Regplot
sns.regplot(x=y_test, y=predictions)

# Prediksi kandidat baru: Usia = 30 tahun, LamaKerja = 5 tahun
new_observation = pd.DataFrame({'Usia': [30], 'LamaKerja': [5]})
print('Prediksi Gaji Baru:', model.predict(new_observation))
# Hasil keseluruhan OLS: Rp 3.509.220 + 57.093(30) + 223.669(5) ≈ Rp 6.340.349
```

---

## 7. Diagram Alur Pipeline Modelling Regresi End-to-End

```mermaid
flowchart LR
    S1["1. Load Data Bersih<br/>(Hasil Modul 2)<br/>121 baris, 0 NaN"] --> S2["2. Cek Tipe & Korelasi<br/>select_dtypes()<br/>Heatmap Pearson"]
    S2 --> S3["3. Uji OLS (statsmodels)<br/>Cek P>|t| < 0,05<br/>Buang fitur tak signifikan"]
    S3 --> S4["4. Train / Test Split<br/>80% Latih : 20% Uji<br/>random_state=42"]
    S4 --> S5["5. Fit LinearRegression<br/>Pelajari Intercept (a)<br/>& Slope tiap fitur (bᵢ)"]
    S5 --> S6["6. Evaluasi & Plot<br/>MAE, RMSE, R² Train/Test<br/>regplot & Residual Plot"]
    S6 --> S7["7. Prediksi Data Baru<br/>model.predict([[30, 5]])<br/>→ Insight Bisnis HR"]

    style S1 fill:#1E293B,stroke:#94A3B8,color:#F8FAFC
    style S2 fill:#1E293B,stroke:#38BDF8,color:#F8FAFC
    style S3 fill:#451A03,stroke:#F59E0B,color:#FEF3C7
    style S4 fill:#3B0764,stroke:#C084FC,color:#F3E8FF
    style S5 fill:#0C4A6E,stroke:#38BDF8,color:#E0F2FE
    style S6 fill:#4C0519,stroke:#FB7185,color:#FFE4E6
    style S7 fill:#064E3B,stroke:#34D399,color:#ECFDF5
```

---

## 🛠️ File Praktikum Modul 3

| File | Deskripsi |
| :--- | :--- |
| [`Modul_03_Data_Modelling_Regresi.ipynb`](./Modul_03_Data_Modelling_Regresi.ipynb) | Notebook Google Colab lengkap (30 cell): verifikasi hitung manual studi kasus Iklan IoT + praktik lengkap *Multiple Linear Regression* (`statsmodels` OLS & `scikit-learn`) pada data karyawan + visualisasi + bonus komparasi Linear/Ridge/Lasso/Polynomial + template tugas. |
| [`dataset_regresi_bersih.csv`](./dataset_regresi_bersih.csv) | Dataset karyawan bersih (`121 baris × 7 kolom`) hasil langsung *cleaning* Modul 2 (`Nama, Asal, Divisi, Usia, LamaKerja, Gaji, gender`, 0 *missing values*, 0 duplikat). |
| [`data_iklan_iot.csv`](./data_iklan_iot.csv) | Dataset studi kasus hitung manual dari Modul 3 PDF (`10 baris × 3 kolom`: `No, Lama_Iklan, Penjualan_Produk`). |
| [`simulasi_interaktif.html`](./simulasi_interaktif.html) | **Interactive Regression & OLS Lab** di browser — 2 tab interaktif: (1) geser sendiri garis regresi & kotak kuadrat error OLS + animasi cari garis optimal + klik tambah titik/outlier, (2) simulator prediksi gaji karyawan *Multiple Linear Regression* dengan breakdown visual kontribusi tiap fitur! |

### 🚀 Cara Menjalankan Praktikum
1. **Google Colab (1 Klik):** Klik tombol **Open in Colab** di bagian paling atas halaman ini — notebook otomatis mengambil `data_iklan_iot.csv` dan `dataset_regresi_bersih.csv` dari repository GitHub jika file belum di-upload manual!
2. **Lokal (VS Code / Jupyter):** Jalankan dari folder `modul/modul-03/`.
3. **Interactive Regression Lab:** Buka [`simulasi_interaktif.html`](./simulasi_interaktif.html) langsung di browser tanpa instalasi Python!

---

## ⚠️ Kesalahan yang Sering Terjadi (Checklist Anti-Gagal Pemula)

- ❌ **Langsung `fit()` pada data yang masih kotor (ada `NaN` atau teks di kolom angka)** → `scikit-learn` akan langsung *crash* (`ValueError`). Selalu selesaikan *cleaning* (Modul 2) dulu!
- ❌ **Melatih dan menguji pada data yang sama tanpa `train_test_split`** → nilai $R^2$ terlihat bagus padahal model hanya "menghafal" (*overfitting*).
- ❌ **Mencetak `r2_score(...)` langsung dengan tanda `'%'` tanpa dikali `100`** → hati-hati, `0.60` artinya **60%**, bukan `0.60%`!
- ❌ **Salah menuliskan label `MAE` menjadi `MAS` atau lupa `plt.show()` (tanpa kurung `()`)** → periksa ejaan fungsi agar grafik muncul rapi.
- ❌ **Memasukkan semua kolom mentah-mentah tanpa cek OLS (`P>|t|`) atau korelasi** → fitur tak signifikan (seperti `Divisi`, `p = 0.206`) hanya menambah *noise*.
- ❌ **Ekstrapolasi terlalu jauh di luar jangkauan data** → data `LamaKerja` hanya 1–14 tahun, jangan langsung percaya 100% jika memprediksi `LamaKerja = 50` tahun!

---

## 📝 Tugas Praktikum (Sesuai Modul 3)

1. **Buatlah suatu model regresi tunggal (*Simple*) atau berganda (*Multiple*)** dan lakukan **prediksi pada contoh data baru** dari dataset yang kalian miliki (gunakan hasil *dataset cleaned* dari Modul 2 / tugas kelas teori Anda)!
2. **Analisis hasil yang kalian miliki**, wajib mencakup:
   - **Seleksi Fitur & Uji OLS:** Variabel apa yang Anda pilih sebagai $X$ dan $Y$, serta apakah nilai `P>|t|` masing-masing fitur signifikan (`< 0,05`)?
   - **Interpretasi Persamaan Bisnis:** Jelaskan arti angka *Intercept* ($a$) dan setiap *Koefisien/Slope* ($b_i$) dalam bahasa bisnis yang mudah dipahami awam.
   - **Evaluasi Performa Model:** Laporkan `MAE`, `MSE`, `RMSE`, serta perbandingan `R² Train` vs `R² Test` — apakah model Anda *good fit*, *underfit*, atau *overfit*?
   - **Visualisasi & Prediksi Data Baru:** Sertakan grafik *Actual vs Predicted* (`regplot` / Bar Chart) dan *Residual Plot*, lalu berikan **rekomendasi bisnis** berdasarkan hasil prediksi minimal 3 skenario data baru!

---

*Program Studi S1 Bisnis Digital — Fakultas Ekonomi dan Bisnis, Telkom University Surabaya*
