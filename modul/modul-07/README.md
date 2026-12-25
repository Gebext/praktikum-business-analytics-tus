# Modul 7 — Data Modelling: Clustering (*K-Means*)

![Modul](https://img.shields.io/badge/Modul-07-10B981?style=flat-square)
![Topik](https://img.shields.io/badge/Topik-Data%20Modelling%20%E2%80%94%20K--Means%20Clustering-2563EB?style=flat-square)
![Tools](https://img.shields.io/badge/Tools-Python%20%7C%20Colab%20%7C%20Scikit--Learn-0EA5E9?style=flat-square)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gebext/praktikum-business-analytics-tus/blob/main/modul/modul-07/Modul_07_Data_Modelling_Clustering_KMeans.ipynb)

> **Program Studi S1 Bisnis Digital — Fakultas Ekonomi dan Bisnis, Telkom University Surabaya**  
> Mata Kuliah: **Praktikum Business Analysis / Business Analytics**  
> *Disusun mengacu pada Modul 7 PDF (hal. 43–49), dilengkapi analogi pemula, contoh hitung manual 2 iterasi hingga konvergen, studi kasus nyata `clustering.csv` (`303` pelanggan), 4 animasi SVG, serta Lab Sandbox K-Means Interaktif*

---

## 🎯 Tujuan Praktikum

Setelah menyelesaikan Modul 7 ini, mahasiswa mampu:
1. **Menyimpulkan konsep *Unsupervised Learning* dan algoritma *K-Means Clustering*** (membedakannya secara jelas dengan Regresi & Klasifikasi pada Modul 3–4).
2. **Mengimplementasikan langkah algoritmik *K-Means*** secara konsep (*centroid*, jarak *Euclidean*, *update mean*, hingga konvergensi) maupun secara komputasional.
3. **Menerapkan *StandardScaler*, *Elbow Method (WCSS)*, *Silhouette Coefficient*, dan model *K-Means* menggunakan Python (`scikit-learn`)** di Google Colab pada dataset pelanggan `clustering.csv`.
4. **Menerjemahkan hasil cluster angka menjadi Persona Pelanggan & Rekomendasi Strategi Bisnis** yang konkret dan berdampak!

---

## 🧠 Peta Konsep Modul 7

```mermaid
flowchart TD
    ROOT["Modul 7: Data Modelling — Clustering (K-Means)<br/>(Mengelompokkan Data Tanpa Label / Unsupervised Learning)"]

    ROOT --> CON["1. Konsep Dasar Clustering"]
    CON --> C1["Tanpa Kolom Target Y (Unsupervised)<br/>Mirip DI DALAM cluster, beda ANTAR cluster"]
    CON --> C2["Aplikasi Bisnis: Segmentasi Pelanggan,<br/>Pengelompokan Produk, Analisis Pasar"]

    ROOT --> PREP["2. Preprocessing Wajib"]
    PREP --> P1["StandardScaler(): z = (x - mean) / std<br/>Agar jarak Euclidean tidak dibajak skala besar!"]

    ROOT --> ALG["3. Cara Kerja K-Means (Iteratif)"]
    ALG --> A1["1. Pilih K Centroid Awal (k-means++)<br/>2. Hitung Jarak Euclidean ke tiap Centroid"]
    ALG --> A2["3. Kelompokkan ke Centroid Terdekat<br/>4. Geser Centroid ke Rata-rata → Ulangi hingga Stabil"]

    ROOT --> OPT["4. Menentukan K Optimal"]
    OPT --> O1["Elbow Method (WCSS / Inertia)<br/>Cari titik siku penurunan melandai → K = 3"]
    OPT --> O2["Silhouette Coefficient (-1 s/d +1)<br/>Skor tertinggi pada clustering.csv → K = 3 (0,3674)"]

    ROOT --> BIZ["5. Profiling Persona & Strategi Bisnis"]
    BIZ --> B1["Segmen 1: Royal Spender (44,2%) → Loyalty & Retensi"]
    BIZ --> B2["Segmen 2: Hemat / Diskon (30,7%) → Flash Sale & Cashback"]
    BIZ --> B3["Segmen 3: Sultan Potensial (25,1%) → Upselling VIP"]

    style ROOT fill:#0F172A,stroke:#34D399,stroke-width:2px,color:#F8FAFC
    style CON fill:#1E3A8A,stroke:#60A5FA,color:#EFF6FF
    style PREP fill:#4C0519,stroke:#FB7185,color:#FFE4E6
    style ALG fill:#064E3B,stroke:#34D399,color:#ECFDF5
    style OPT fill:#451A03,stroke:#F59E0B,color:#FEF3C7
    style BIZ fill:#3B0764,stroke:#C084FC,color:#F3E8FF
```

---

## 1. Apa itu *Clustering*? (*Supervised vs Unsupervised untuk Orang Awam*)

Pada **Modul 3 (Regresi)** dan **Modul 4 (Klasifikasi)**, kita selalu punya kolom **"Kunci Jawaban" (Target $Y$)** — misalnya `Gaji` atau `Churn (0/1)`. Itu disebut ***Supervised Learning*** (belajar dengan guru).

Sekarang di **Modul 7 (*Clustering*)**, kita masuk ke dunia ***Unsupervised Learning*** (belajar tanpa guru):
- Dataset **TIDAK punya kolom label/target $Y$** sebelumnya.
- Komputer diminta memeriksa ciri-ciri data (misalnya `INCOME` dan `SPEND`), lalu **otomatis menemukan kelompok (*cluster*) alami** yang tersembunyi!

> 💡 **Analogi Supermarket (Sesuai Modul 7 PDF):**  
> Bayangkan Anda manajer sebuah supermarket besar dengan ribuan pelanggan. Anda punya riwayat penghasilan dan total belanja mereka, **tetapi belum ada papan nama di dahi tiap pelanggan**. Dengan *clustering*, komputer otomatis memisahkan mereka ke beberapa segmen seperti **"Pelanggan Royal"**, **"Pemburu Diskon / Hemat"**, dan **"Sultan Berpotensi"** sehingga tim marketing tidak lagi menembak promo secara asal (*one-size-fits-all*)!

<p align="center">
  <img src="./assets/01_supervised_vs_unsupervised_clustering.svg" alt="Animasi Perbandingan Supervised Learning vs Unsupervised Learning K-Means Clustering" width="100%"/>
</p>

### Prinsip Emas *Clustering* yang Baik
1. **Kohesi Tinggi (*Intra-cluster similarity* tinggi):** Anggota di dalam **satu cluster yang sama** harus sangat mirip satu sama lain (jaraknya rapat).
2. **Separasi Jauh (*Inter-cluster similarity* rendah):** Anggota dari **cluster yang berbeda** harus sangat berbeda (jaraknya berjauhan).

---

## 2. Cara Kerja Algoritma *K-Means* (Analogi & Hitung Manual 6 Pelanggan!)

> 💡 **Analogi "Menentukan Lokasi $K$ Cabang Minimarket":**  
> Misalkan Anda ingin membangun **$K = 3$ cabang minimarket** di sebuah kota agar seluruh warga bisa berbelanja dengan jarak tempuh sedekat mungkin.
> 1. **Langkah 1:** Taruh dulu 3 titik lokasi cabang (*centroid*) awal.
> 2. **Langkah 2:** Ukur jarak lurus (*Euclidean*) setiap rumah warga ke ke-3 cabang itu.
> 3. **Langkah 3:** Setiap warga otomatis menjadi pelanggan cabang yang **paling dekat** dari rumahnya.
> 4. **Langkah 4:** Pindahkan setiap cabang ke **titik tengah rata-rata (*mean*)** dari seluruh rumah pelanggannya saat ini.
> 5. **Langkah 5:** Ulangi Langkah 2–4 sampai **tidak ada lagi warga yang berpindah cabang** (*konvergen*)!

<p align="center">
  <img src="./assets/02_cara_kerja_iterasi_kmeans.svg" alt="Animasi 4 Langkah Iteratif Algoritma K-Means dan Rumus Jarak Euclidean" width="100%"/>
</p>

### 2 Rumus Inti K-Means (Sesuai Modul 7 PDF)

1. **Rumus Jarak *Euclidean*** (jarak titik data ke-$i$ terhadap pusat cluster ke-$k$):
   $$d_{ik} = \sqrt{\sum_{j=1}^{m}(x_{ij} - c_{kj})^2}$$
   Untuk 2 variabel (`INCOME` dan `SPEND`), ini sama persis dengan **Teorema Pythagoras**:
   $$d(X_i, C_k) = \sqrt{(X_{\text{inc}} - C_{\text{inc}})^2 + (X_{\text{spd}} - C_{\text{spd}})^2}$$

2. **Rumus Pembaruan *Centroid*** (rata-rata seluruh anggota di cluster $C_k$):
   $$c_{kj} = \frac{1}{N_k} \sum_{x_i \in C_k} x_{ij}$$

---

### ✍️ Contoh Hitung Manual Lengkap (6 Pelanggan Mini, $K = 2$)

Misal kita punya 6 pelanggan dengan data `(Pendapatan, Belanja)` dalam juta/bulan:  
`A(2,2)`, `B(3,3)`, `C(5,5)`, `D(8,9)`, `E(10,8)`, `F(12,10)`.  
Kita pilih $K = 2$ dengan centroid awal bebas: **`C1 = (2, 2)`** dan **`C2 = (5, 5)`**.

#### 🔁 Iterasi 1 — Centroid Awal: `C1 = (2, 2)` dan `C2 = (5, 5)`

| Pelanggan | Koordinat $(x, y)$ | Jarak ke `C1(2, 2)` | Jarak ke `C2(5, 5)` | Masuk Cluster |
| :--- | :-: | :-: | :-: | :-: |
| **A** | `(2, 2)` | $\sqrt{(2-2)^2+(2-2)^2} = \mathbf{0{,}00}$ | $\sqrt{(2-5)^2+(2-5)^2} = 4{,}24$ | **Cluster 1** |
| **B** | `(3, 3)` | $\sqrt{1^2+1^2} = \mathbf{1{,}41}$ | $\sqrt{(-2)^2+(-2)^2} = 2{,}83$ | **Cluster 1** |
| **C** | `(5, 5)` | $\sqrt{3^2+3^2} = 4{,}24$ | $\sqrt{0^2+0^2} = \mathbf{0{,}00}$ | **Cluster 2** |
| **D** | `(8, 9)` | $\sqrt{6^2+7^2} = 9{,}22$ | $\sqrt{3^2+4^2} = \mathbf{5{,}00}$ | **Cluster 2** |
| **E** | `(10, 8)` | $\sqrt{8^2+6^2} = 10{,}00$ | $\sqrt{5^2+3^2} = \mathbf{5{,}83}$ | **Cluster 2** |
| **F** | `(12, 10)` | $\sqrt{10^2+8^2} = 12{,}81$ | $\sqrt{7^2+5^2} = \mathbf{8{,}60}$ | **Cluster 2** |

**Update Centroid (Rata-rata anggota baru):**
- `C1_baru` (rata-rata A, B) = $\left(\frac{2+3}{2},\; \frac{2+3}{2}\right) = \mathbf{(2{,}50;\; 2{,}50)}$
- `C2_baru` (rata-rata C, D, E, F) = $\left(\frac{5+8+10+12}{4},\; \frac{5+9+8+10}{4}\right) = \mathbf{(8{,}75;\; 8{,}00)}$

#### 🔁 Iterasi 2 — Centroid Geser ke `C1 = (2,50; 2,50)` dan `C2 = (8,75; 8,00)`

| Pelanggan | Koordinat | Jarak ke `C1(2,50; 2,50)` | Jarak ke `C2(8,75; 8,00)` | Masuk Cluster | Status |
| :--- | :-: | :-: | :-: | :-: | :--- |
| **A** | `(2, 2)` | **0,71** | 9,03 | Cluster 1 | Tetap |
| **B** | `(3, 3)` | **0,71** | 7,62 | Cluster 1 | Tetap |
| **C** | `(5, 5)` | **3,54** | 4,80 | **Cluster 1** | 🔄 **PINDAH dari C2 → C1!** |
| **D** | `(8, 9)` | 8,51 | **1,25** | Cluster 2 | Tetap |
| **E** | `(10, 8)` | 9,30 | **1,25** | Cluster 2 | Tetap |
| **F** | `(12, 10)` | 12,10 | **3,82** | Cluster 2 | Tetap |

**Update Centroid Lagi:**
- `C1_baru` (rata-rata A, B, C) = $\left(\frac{2+3+5}{3},\; \frac{2+3+5}{3}\right) = \mathbf{(3{,}33;\; 3{,}33)}$
- `C2_baru` (rata-rata D, E, F) = $\left(\frac{8+10+12}{3},\; \frac{9+8+10}{3}\right) = \mathbf{(10{,}00;\; 9{,}00)}$

#### ✅ Iterasi 3 — Cek Konvergensi
Jika kita hitung ulang jarak terhadap `C1(3,33; 3,33)` dan `C2(10,00; 9,00)`:
- A, B, C tetap di **Cluster 1** (jarak ke C1: `1,88`, `0,47`, `2,36` jauh lebih dekat daripada ke C2).
- D, E, F tetap di **Cluster 2** (jarak ke C2: `2,00`, `1,00`, `2,24`).
- **0 pelanggan berpindah cluster & centroid tidak berubah lagi → ALGORITMA BERHENTI (KONVERGEN)!**

---

## 3. Wajib Tahu: `StandardScaler`, *Elbow Method*, & *Silhouette Score*

### A. Mengapa `StandardScaler()` WAJIB Sebelum K-Means?
Karena K-Means memakai **jarak Euclidean**. Bayangkan dataset memiliki dua kolom:
- `Gaji`: berkisar `4.500.000` – `10.000.000` (selisih bisa `5.500.000`)
- `Usia`: berkisar `20` – `50` (selisih maksimal `30`)

Jika langsung dihitung tanpa scaling, kuadrat selisih `Gaji` (`30 triliun`) akan **menghancurkan** kuadrat selisih `Usia` (`900`) — sehingga K-Means seolah-olah hanya melihat `Gaji` dan menutup mata terhadap `Usia`!  
Dengan **`StandardScaler()`** ($z = \frac{x - \mu}{\sigma}$), semua fitur diubah ke skala setara (**rata-rata `0`, standar deviasi `1`**).

### B. Memilih Jumlah Cluster ($K$) Terbaik Secara Ilmiah

<p align="center">
  <img src="./assets/03_elbow_dan_silhouette_method.svg" alt="Animasi Elbow Method (WCSS), Silhouette Score pada clustering.csv, dan Pentingnya StandardScaler" width="100%"/>
</p>

| Metode | Cara Membaca | Hasil Nyata pada `clustering.csv` (303 Pelanggan) |
| :--- | :--- | :--- |
| **1. Elbow Method (WCSS)** | WCSS (*Within-Cluster Sum of Squares* / `kmeans.inertia_`) selalu turun saat $K$ bertambah. Cari titik **"siku" (*elbow*)** saat penurunan tajam berubah menjadi landai! | $K=1$: `606,00` → $K=2$: `401,21` (`-204,8`) → **$K=3$: `253,56` (`-147,7`)** → $K=4$: `199,19` (`-54,4`, mulai landai!) |
| **2. Silhouette Score** | Rentang **`-1` s.d. `+1`** ($s(i) = \frac{b-a}{\max(a,b)}$). Makin dekat **`+1`** berarti anggota rapat di clusternya & jauh dari cluster lain. | $K=2$: `0,3410` · **$K=3$: `0,3674` (TERTINGGI! ★)** · $K=4$: `0,3614` · $K=5$: `0,3474` |

> ✅ **Keputusan Ilmiah:** Baik **Elbow Method** maupun **Silhouette Score** sama-sama menunjuk **$K = 3$** sebagai jumlah cluster paling optimal — persis seperti yang dipraktikkan pada Modul 7 PDF!

---

## 4. Ringkasan Alur Kode Python di Google Colab (`clustering.csv`)

Seluruh 5 langkah di Modul 7 PDF telah disusun siap jalan pada [`Modul_07_Data_Modelling_Clustering_KMeans.ipynb`](./Modul_07_Data_Modelling_Clustering_KMeans.ipynb):

```python
# 1. Standarisasi fitur numerik (WAJIB sebelum K-Means!)
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
column_names = df_income.columns.tolist()
df_income[column_names] = scaler.fit_transform(df_income[column_names])

# 2. Konversi ke Numpy Array & cari K optimal (Elbow + Silhouette)
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score
income = df_income.to_numpy()

wcss = []
for i in range(1, 11):
    km = KMeans(n_clusters=i, init='k-means++', max_iter=300, n_init=10, random_state=0)
    km.fit(income)
    wcss.append(km.inertia_)

# 3. Latih model final K = 3 & simpan hasil
kmeans = KMeans(n_clusters=3, init='k-means++', max_iter=300, n_init=10, random_state=0)
cluster = kmeans.fit_predict(income)
df_income['cluster'] = cluster
df_income.to_csv('income_clusters.csv', index=False)
```

> ⚠️ **Catatan Penting `scaler.inverse_transform()`:**  
> Saat melatih model kita memakai data Z-score (`-1,5` s.d. `+3,5`), **tetapi** saat mempresentasikan profil segmen kepada dosen atau tim manajemen, **kembalikan ke skala aslinya** (`INCOME` & `SPEND` asli) agar orang bisnis langsung paham!

---

## 5. Interpretasi Bisnis: 3 Persona Pelanggan Nyata (`clustering.csv`)

<p align="center">
  <img src="./assets/04_segmentasi_pelanggan_k3_strategi.svg" alt="Animasi Hasil Segmentasi 3 Cluster Pelanggan Nyata clustering.csv dan Rekomendasi Strategi Bisnis" width="100%"/>
</p>

| Persona Segmen | Jumlah Pelanggan | Rata-rata `INCOME` | Rata-rata `SPEND` | Karakteristik Utama | Rekomendasi Strategi Bisnis |
| :--- | :-: | :-: | :-: | :--- | :--- |
| **1. Royal Spender** *(Loyalis Konsumtif)* | **134 org** (`44,2%`) | `223,0` *(Menengah)* | **`166,0`** *(Tertinggi!)* | Pendapatan menengah, tapi sangat loyal & aktif berbelanja. Tulang punggung omzet harian! | Program *loyalty points*, *early access* produk baru, *subscription/bundling* berkala, & jaga kualitas layanan agar tidak churn. |
| **2. Hemat / Sensitif Harga** *(Pemburu Diskon)* | **93 org** (`30,7%`) | `226,2` *(Menengah)* | **`124,4`** *(Terendah!)* | Daya beli setara Segmen 1, namun sangat berhati-hati mengeluarkan uang. | *Flash sale*, voucher *cashback* dengan syarat minimal belanja (untuk menaikkan AOV), paket ekonomis/starter. |
| **3. Sultan Potensial** *(High-Income Moderate)* | **76 org** (`25,1%`) | **`307,9`** *(Tertinggi!)* | `151,8` *(Menengah)* | Penghasilan paling tinggi (hingga `417`), namun pengeluarannya belum maksimal — **tambang emas utama!** | **Upselling & Cross-selling!** Tawarkan lini produk premium/*flagship*, keanggotaan VIP, layanan personal (*concierge*). |

---

## 6. Lab Interaktif (*Sandbox K-Means & Simulator Pelanggan*)

Buka file **[`simulasi_interaktif.html`](./simulasi_interaktif.html)** langsung di browser (Chrome / Firefox / Edge, **100% bisa jalan offline**!) untuk mencoba sendiri:
1. **Sandbox K-Means Step-by-Step Interaktif** pada seluruh **303 titik nyata `clustering.csv`** (bahkan Anda bisa **klik kanvas untuk menambahkan pelanggan baru!**):
   - Pilih jumlah cluster **`K = 2` s.d. `6`**, nyalakan/matikan **Simulasi Tanpa StandardScaler** (lihat sendiri bagaimana skala jomplang merusak cluster!), lalu klik langkah demi langkah (**Init Centroid → Assign Jarak → Update Centroid → Auto-Konvergen**) dengan pantauan WCSS & Silhouette *real-time*!
2. **Grafik Elbow & Silhouette Interaktif (`clustering.csv`)** — klik nilai $K$ untuk membandingkan kurva WCSS, skor Silhouette, dan komposisi anggota.
3. **Simulator Prediksi Segmen Pelanggan Baru** — geser slider `Annual Income` dan `Annual Spend` untuk melihat perhitungan jarak *Euclidean* (Z-Score) ke ketiga centroid secara langsung beserta **rekomendasi aksi marketing otomatis**!

---

## 7. Tugas Praktikum (Sesuai Modul 7 PDF Hal. 49)

1. **Terapkan metode *K-Means Clustering*** terhadap dataset pilihan kelompok/individu Anda untuk melakukan pengelompokan (misalnya segmentasi pelanggan, produk, kota, atau perilaku transaksi).
2. **Analisis hasilnya secara lengkap**, mencakup:
   - Deskripsi fitur numerik yang dipilih & bukti penerapan **`StandardScaler()`**.
   - Penentuan jumlah cluster optimal ($K$) menggunakan **Elbow Method (WCSS)** dan **Silhouette Coefficient**.
   - Visualisasi **scatter plot hasil cluster beserta posisi centroid**.
   - Tabel **profil rata-rata skala asli** per cluster, **penamaan persona**, dan **rekomendasi strategi bisnis** yang aplikatif untuk masing-masing cluster!

### ✅ Checklist Pengumpulan Modul 7
- [ ] Format nama file: `NIM_NamaLengkap_Modul07.ipynb`
- [ ] Seluruh sel dijalankan (*Run All*) tanpa *error*
- [ ] Ada grafik **Elbow Method**, output **Silhouette Score**, dan **Visualisasi Cluster + Centroids**
- [ ] Ada **tabel profil rata-rata skala asli** + **interpretasi & rekomendasi bisnis** di setiap segmen

---

## 📂 Isi Folder Modul 7

| File | Deskripsi |
| :--- | :--- |
| [`README.md`](./README.md) | Materi lengkap Modul 7: konsep, analogi supermarket, hitung manual 6 pelanggan, Elbow/Silhouette, & interpretasi 3 persona bisnis |
| [`Modul_07_Data_Modelling_Clustering_KMeans.ipynb`](./Modul_07_Data_Modelling_Clustering_KMeans.ipynb) | Notebook Colab siap jalan lengkap (18 sel: teori, hitung manual, StandardScaler, Elbow, Silhouette, K=3, Profiling Asli, Prediksi Baru, & K=3 vs K=4) |
| [`clustering.csv`](./clustering.csv) | Dataset asli praktikum Modul 7 (`303` baris pelanggan: `INCOME`, `SPEND`) |
| [`simulasi_interaktif.html`](./simulasi_interaktif.html) | **Interactive K-Means Clustering & Segmentation Lab** (Sandbox Step-by-Step 303 titik nyata + Elbow/Silhouette + Prediksi Pelanggan Baru) |
| [`assets/`](./assets/) | 4 visualisasi animasi vektor (SVG) untuk presentasi & pembelajaran |

---

*Program Studi S1 Bisnis Digital — Fakultas Ekonomi dan Bisnis, Telkom University Surabaya*
