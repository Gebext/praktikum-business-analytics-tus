# Modul 1 — Data Exploration

![Modul](https://img.shields.io/badge/Modul-01-E11D48?style=flat-square)
![Topik](https://img.shields.io/badge/Topik-Data%20Exploration-2563EB?style=flat-square)
![Tools](https://img.shields.io/badge/Tools-Python%20%7C%20Google%20Colab%20%7C%20Pandas%20%7C%20Seaborn-10B981?style=flat-square)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gebext/praktikum-business-analytics-tus/blob/main/modul/modul-01/Modul_01_Data_Exploration.ipynb)

> **Program Studi S1 Bisnis Digital — Fakultas Ekonomi dan Bisnis, Telkom University Surabaya**  
> Mata Kuliah: **Praktikum Business Analysis / Business Analytics**  
> *Disusun berdasarkan Modul Praktikum Tim Asisten Bisnis Digital*

---

## 🎯 Tujuan Praktikum

Setelah menyelesaikan Modul 1 ini, mahasiswa mampu:
1. **Menyimpulkan konsep *Data Exploration*** beserta perannya sebelum melakukan pemodelan atau pengambilan keputusan bisnis.
2. **Mengimplementasikan *Data Exploration* menggunakan Python & Google Colaboratory** (*import* CSV, inspeksi struktur data, ukuran pemusatan data, statistika deskriptif, korelasi Kendall, dan visualisasi *scatterplot*).
3. **Menarik *business insight* awal** dari pola, outlier, dan hubungan antar variabel pada dataset transaksi bisnis nyata.

---

## 🧠 Peta Konsep Modul 1

Diagram alur berikut merangkum keseluruhan perjalanan **Modul 1 — Data Exploration**, mulai dari pengenalan Python & Google Colab hingga membaca pola bisnis melalui korelasi dan *scatterplot*:

```mermaid
flowchart TD
    ROOT["Modul 1: Data Exploration<br/>dengan Python & Google Colab"]

    %% Cabang 1: Fondasi Tools
    ROOT --> TOOLS["Fondasi Tools"]
    TOOLS --> PY["Python (Guido van Rossum, 1991)<br/>Kaya library, multiparadigma, modular"]
    TOOLS --> COLAB["Google Colaboratory<br/>Cloud Jupyter gratis tanpa instalasi"]

    %% Cabang 2: Import & Inspeksi
    ROOT --> LOAD["Import & Inspeksi Data (Pandas)"]
    LOAD --> IMP["pd.read_csv(..., sep=';')<br/>dari Google Drive atau Upload Colab"]
    IMP --> INSP["Medical Check-Up Data:<br/>.shape • .head() • .tail() • .info()"]

    %% Cabang 3: Analisis Statistik & Visual
    ROOT --> STAT["Eksplorasi Statistik & Visual"]
    STAT --> CT["Pemusatan Data & Deskriptif:<br/>Mean, Median, Mode & .describe()"]
    STAT --> CORR["Korelasi Data:<br/>.corr(method='kendall')"]
    STAT --> VIZ["Visualisasi Data:<br/>sns.scatterplot(x, y, data=df)"]

    %% Titik Temu: Business Insight
    INSP --> INSIGHT{"Business Insight Awal:<br/>Pola Order Grosir, Produk Terlaris,<br/>& Deteksi Outlier Harga"}
    CT --> INSIGHT
    CORR --> INSIGHT
    VIZ --> INSIGHT

    style ROOT fill:#0F172A,stroke:#38BDF8,stroke-width:2px,color:#F8FAFC
    style COLAB fill:#1E3A8A,stroke:#60A5FA,color:#EFF6FF
    style INSP fill:#451A03,stroke:#F59E0B,color:#FEF3C7
    style CORR fill:#4C0519,stroke:#FB7185,color:#FFE4E6
    style INSIGHT fill:#064E3B,stroke:#34D399,stroke-width:2px,color:#ECFDF5
```

---

## 1. Dasar Teori: Python & Google Colaboratory

### 🐍 Mengapa Python?
**Python** diciptakan pada tahun **1991** oleh **Guido van Rossum** di CWI Amsterdam (terinspirasi acara TV *Monty Python's Flying Circus*). Python menjadi bahasa utama dalam *data analytics*, *data science*, *big data*, dan *artificial intelligence* karena:
- **Sintaks jelas & mudah dibaca** — mirip bahasa manusia.
- **Kaya kepustakaan (*library*)** — seperti `pandas` (olah tabel), `numpy` (numerik), `matplotlib` & `seaborn` (visualisasi).
- **Multiparadigma & modular** — mendukung prosedural, berorientasi objek, dan fungsional, serta pengelolaan memori otomatis.

### ☁️ Mengapa Google Colaboratory?
> 💡 **Analogi "Dapur Cloud Siap Pakai":**  
> Menginstal Python, library, dan mengatur *environment* di laptop sendiri ibarat **membeli kompor, wajan, dan gas sendiri sebelum bisa memasak**.  
> **Google Colab** ([colab.research.google.com](https://colab.research.google.com/)) ibarat **dapur modern yang sudah siap pakai secara gratis di *browser*** — Anda cukup membawa bahan masakannya (*file CSV*) dan langsung mulai mengolah data tanpa instalasi rumit!

Editor lain yang umum dipakai selain Google Colab antara lain **VS Code**, **Jupyter Notebook**, **PyCharm**, dan **IDLE**.

---

## 2. Import Data ke Google Colab

Untuk mulai mengolah data tabel di Python, kita menggunakan library **Pandas** (`import pandas as pd`). Ada **2 cara** memasukkan file CSV ke Google Colab:

```mermaid
flowchart LR
    CSV(["File Dataset (.csv)<br/>Contoh: data_praktikum.csv"]) --> C1["Cara 1: Via Google Drive<br/>(Tersimpan permanen)"]
    CSV --> C2["Cara 2: Upload Langsung ke Colab<br/>(Cepat, hilang saat sesi tutup)"]

    C1 --> C1A["Klik ikon Folder → Mount Drive<br/>drive.mount('/content/drive')"] --> C1B["Copy path file →<br/>pd.read_csv('path', sep=';')"]
    C2 --> C2A["Klik ikon Folder → Upload File<br/>ke /content/"] --> C2B["Baca langsung →<br/>pd.read_csv('data_praktikum.csv', sep=';')"]

    style CSV fill:#0F172A,stroke:#38BDF8,color:#F8FAFC
    style C1B fill:#064E3B,stroke:#34D399,color:#ECFDF5
    style C2B fill:#1E3A8A,stroke:#60A5FA,color:#EFF6FF
```

> ⚠️ **Penting soal `sep` (Separator):**  
> Tidak semua file `.csv` dipisahkan dengan koma (`,`). Dataset praktikum kita [`data_praktikum.csv`](./data_praktikum.csv) menggunakan pemisah **titik koma (`;`)** — sedangkan beberapa file lain memakai pipe (`|`). Selalu cek isi awal file CSV agar tidak salah mengisi `sep=';'`!

```python
import pandas as pd

# Membaca dataset transaksi kemasan dengan separator titik koma (;)
df = pd.read_csv('data_praktikum.csv', sep=';')
```

---

## 3. Membaca & Inspeksi Data (*Medical Check-Up Data*)

> 💡 **Analogi "Medical Check-Up Pasien":**  
> Dokter yang baik tidak langsung memberi obat sebelum mengecek tinggi badan, tekanan darah, dan riwayat pasien. Begitu pula seorang *business analyst* melakukan **Data Exploration** dulu dengan 5 perintah inti Pandas sebelum menarik kesimpulan bisnis!

<p align="center">
  <img src="./assets/01_analogi_data_exploration.svg" alt="Animasi Analogi Medical Check-Up Data Exploration" width="100%"/>
</p>

| Perintah Pandas | Fungsi | Hasil pada `data_praktikum.csv` |
| :--- | :--- | :--- |
| `df.shape` | Melihat jumlah **(baris, kolom)** | `(1076, 5)` — 1.076 transaksi, 5 kolom |
| `df.head(10)` | Menampilkan **10 baris awal** data | Dimulai `05/08/2022` (`Foodpak260`, `FoodpakMatte245`, ...) |
| `df.tail(5)` | Menampilkan **5 baris akhir** data | Berakhir `15/11/2023` (`CraftLaminasi290`, `GreaseProof`) |
| `df.info()` | Tipe data tiap kolom, jumlah *non-null*, & memori | `Tanggal` & `Jenis Produk` (`object`); `Jumlah Order`, `Harga`, `Total` (`int64`); **0 missing values** |
| `df.describe()` | Ringkasan **statistika deskriptif** seluruh kolom angka | Menampilkan `count`, `mean`, `std`, `min`, `25%`, `50%`, `75%`, `max` |

---

## 4. Pemusatan Data (*Central Tendency*) & Statistika Deskriptif

**Statistika deskriptif** meringkas ribuan baris data menjadi angka-angka kunci yang mudah dibaca. Tiga ukuran pemusatan utama yang wajib dipahami:

- **Mean (`.mean()`):** Rata-rata hitung seluruh data — *mudah dipahami, tetapi sangat sensitif terhadap outlier (nilai ekstrem)*.
- **Median (`.median()`):** Nilai tepat di tengah setelah data diurutkan (persentil 50%) — *tahan terhadap outlier*.
- **Mode (`.mode()`):** Nilai yang paling sering muncul — *menunjukkan kebiasaan/pilihan paling populer*.

> 💡 **Analogi "Warung Kopi Kedatangan Sultan":**  
> Bayangkan 5 mahasiswa nongkrong di warung kopi membawa uang saku `[15rb, 20rb, 20rb, 25rb, 30rb]`. Rata-ratanya (**Mean**) `22rb` dan nilai tengah (**Median**) `20rb`. Tiba-tiba masuk 1 "Sultan" membawa uang `500rb`! Seketika **Mean melonjak jadi `101,7rb`** seolah semua orang di warung itu kaya, padahal **Median tetap tenang di `22,5rb`**!

<p align="center">
  <img src="./assets/02_pemusatan_data_outlier.svg" alt="Animasi Mean vs Median vs Mode dan Dampak Outlier" width="100%"/>
</p>

### Tabel Hasil Statistika Deskriptif Nyata (`data_praktikum.csv`, 1.076 Transaksi)

```python
df_num = df[['Jumlah Order', 'Harga', 'Total']]
df_num.mean()
df_num.median()
df_num.mode()
df_num.describe()
```

| Metrik | `Jumlah Order` (lembar) | `Harga` (Rp / unit) | `Total` (Rp) |
| :--- | :---: | :---: | :---: |
| **Count** | 1.076 | 1.076 | 1.076 |
| **Mean (Rata-rata)** | **1.904,93** | **Rp 1.703,78** | **Rp 2.345.827** |
| **Median (50% / Tengah)** | **1.000,00** | **Rp 1.500,00** | **Rp 1.800.000** |
| **Mode (Paling Sering)** | **1.000** *(596 kali / 55,4%)* | **Rp 1.700** *(81 kali)* | **Rp 1.700.000** *(61 kali)* |
| **Std (Simpangan Baku)** | 2.500,92 | Rp 3.355,88 | Rp 1.730.798 |
| **Min** | 5 | Rp 100 | Rp 15.376 |
| **Q1 (25%) – Q3 (75%)** | 1.000 – 2.000 | Rp 950 – Rp 1.850 | Rp 1.312.500 – Rp 3.000.000 |
| **Max (Outlier!)** | **40.000** *(HVS, 21/02/2023)* | **Rp 99.970** *(Kinstruk150gsm, 14/04/2023)* | **Rp 21.493.550** |

> 🔍 **Temuan Bisnis Penting:**
> - **Lebih dari setengah transaksi (55,4%)** memesan tepat **1.000 lembar** (`Mode = 1.000`, `Median = 1.000`), sehingga *minimum order quantity* 1.000 lembar merupakan paket paling laris!
> - Pada kolom `Harga`, nilai **Std (Rp 3.356) > Mean (Rp 1.704)** — sinyal klasik adanya **outlier ekstrem** (`Kinstruk150gsm` seharga `Rp 99.970` pada `14/04/2023` yang perlu dicek apakah salah input harga per rim/pack atau produk khusus!).
> - Produk paling sering dipesan dari 94 variasi nama adalah **`Dupleks310` (162×)**, **`Ivory230` (133×)**, dan **`CraftLaminasi290` (121×)** — sekaligus terlihat inkonsistensi penulisan seperti `Dupleks310`, `DUPLEKS310`, dan `Duplex310` (bahan bagus untuk tahap *Data Cleaning* di modul berikutnya!).

---

## 5. Korelasi Data (*Kendall's Tau*)

Untuk mengukur seberapa dekat hubungan antar kolom numerik, kita menggunakan `.corr(method='kendall', numeric_only=True)`:

```python
correlation_matrix = df.corr(method='kendall', numeric_only=True)
correlation_matrix
```

<p align="center">
  <img src="./assets/03_korelasi_kendall_visual.svg" alt="Animasi Korelasi Kendall dan Matriks Korelasi Nyata" width="100%"/>
</p>

### Matriks Korelasi Kendall Aktual (`data_praktikum.csv`)

| Variabel | `Jumlah Order` | `Harga` | `Total` |
| :--- | :---: | :---: | :---: |
| **`Jumlah Order`** | `1,0000` | **`-0,2900`** | **`+0,5417`** |
| **`Harga`** | **`-0,2900`** | `1,0000` | **`+0,3315`** |
| **`Total`** | **`+0,5417`** | **`+0,3315`** | `1,0000` |

**Cara Membaca Hasil Korelasi:**
1. **`Jumlah Order` vs `Harga` ($\tau = -0,29$ → Negatif):** Semakin besar jumlah lembar yang dipesan (mis. grosir 10.000–40.000 lembar), harga per lembar cenderung semakin murah (*economies of scale* / diskon kuantitas).
2. **`Jumlah Order` vs `Total` ($\tau = +0,54$ → Positif Sedang–Kuat):** Faktor paling dominan yang mendorong besarnya omzet per transaksi adalah volume order.
3. **`Harga` vs `Total` ($\tau = +0,33$ → Positif Lemah–Sedang):** Harga satuan lebih tinggi juga ikut menaikkan nilai transaksi, meski pengaruhnya lebih kecil dibanding jumlah order.

---

## 6. Visualisasi Data (*Scatterplot* dengan Seaborn)

Angka korelasi menjadi jauh lebih hidup ketika digambarkan dalam bentuk **Scatterplot** (`sns.scatterplot`):

```python
import seaborn as sns
import matplotlib.pyplot as plt

sns.scatterplot(x='Harga', y='Jumlah Order', data=df)
plt.title('Hubungan Harga Satuan vs Jumlah Order')
plt.show()
```

<p align="center">
  <img src="./assets/04_scatterplot_harga_vs_order.svg" alt="Animasi Scatterplot Nyata Harga vs Jumlah Order" width="100%"/>
</p>

> 💡 **Mengapa Scatterplot Penting?**  
> Tanpa *scatterplot*, kita hanya melihat angka `tau = -0,29`. Dengan *scatterplot*, kita langsung melihat **klaster pelanggan reguler** (order 1.000–2.000 dengan harga Rp 1.000–2.200), **segmen grosir masif** (`HVS` 20.000–40.000 lembar di Rp 250), serta **titik outlier** yang langsung mencolok di kanan grafik (`Rp 12.000–99.970`)!

---

## 7. Diagram Alur Praktikum (*End-to-End Workflow*)

```mermaid
flowchart LR
    S1["1. Setup Colab &<br/>Import pandas,<br/>seaborn, matplotlib"] --> S2["2. Load CSV<br/>pd.read_csv(..., sep=';')<br/>(GDrive / Upload)"]
    S2 --> S3["3. Inspeksi Data<br/>.shape, .head(10),<br/>.tail(5), .info()"]
    S3 --> S4["4. Pemusatan & Deskriptif<br/>.mean(), .median(),<br/>.mode(), .describe()"]
    S4 --> S5["5. Korelasi Kendall<br/>.corr(method='kendall',<br/>numeric_only=True)"]
    S5 --> S6["6. Visualisasi<br/>sns.scatterplot()<br/>+ Heatmap"]
    S6 --> S7["7. Interpretasi<br/>Temuan & Insight<br/>Bisnis"]

    style S1 fill:#1E293B,stroke:#94A3B8,color:#F8FAFC
    style S2 fill:#1E293B,stroke:#38BDF8,color:#F8FAFC
    style S3 fill:#451A03,stroke:#F59E0B,color:#FEF3C7
    style S4 fill:#1E293B,stroke:#A78BFA,color:#F8FAFC
    style S5 fill:#1E293B,stroke:#FB7185,color:#F8FAFC
    style S6 fill:#064E3B,stroke:#34D399,color:#ECFDF5
    style S7 fill:#1E3A8A,stroke:#60A5FA,color:#EFF6FF
```

---

## 🛠️ File Praktikum Modul 1

| File | Deskripsi |
| :--- | :--- |
| [`Modul_01_Data_Exploration.ipynb`](./Modul_01_Data_Exploration.ipynb) | Notebook praktikum lengkap siap jalan di Google Colab maupun lokal (otomatis memuat `data_praktikum.csv`, dilengkapi contoh GDrive/Upload, inspeksi, Mean/Median/Mode, `.describe()`, korelasi Kendall + heatmap, dan *scatterplot* penuh & *zoomed*). |
| [`data_praktikum.csv`](./data_praktikum.csv) | Dataset transaksi kemasan/percetakan (`1.076 baris × 5 kolom`, separator `;`). |
| [`simulasi_interaktif.html`](./simulasi_interaktif.html) | Simulator interaktif berbasis browser — coba analogi *"Warung Kopi Kedatangan Sultan"* (geser slider outlier untuk melihat efeknya ke Mean vs Median) & eksplorasi Scatterplot + Korelasi Kendall vs Pearson secara *real-time*! |

### 🚀 Cara Menjalankan Praktikum
1. **Google Colab (1 Klik):** Klik tombol **Open in Colab** di bagian atas halaman ini. Notebook sudah disiapkan agar otomatis mengunduh `data_praktikum.csv` dari repository ini (atau Anda tetap bisa mempraktikkan cara **Mount Google Drive** & **Upload Manual** sesuai instruksi di dalam notebook).
2. **Lokal (VS Code / Jupyter):**
   ```bash
   cd modul/modul-01
   jupyter notebook Modul_01_Data_Exploration.ipynb
   ```
3. **Simulator Interaktif:** Buka [`simulasi_interaktif.html`](./simulasi_interaktif.html) langsung di browser saat sesi kelas atau belajar mandiri.

---

## ⚠️ Kesalahan yang Sering Terjadi (Checklist Praktikum)

- ❌ **Lupa parameter `sep=';'`** saat membaca CSV bertitik koma → seluruh kolom menyatu menjadi 1 kolom tunggal!
- ❌ **Menjalankan `df.corr(method='kendall')` tanpa `numeric_only=True`** pada Pandas versi 2.x → muncul error `ValueError: could not convert string to float` karena ada kolom teks (`Tanggal`, `Jenis Produk`).
- ❌ **Salah menuliskan huruf besar/kecil nama kolom** (misal `'harga'` padahal di CSV tertulis `'Harga'`, atau `'Jumlah Terjual'` padahal di CSV `'Jumlah Order'`).
- ❌ **Hanya melihat `Mean` tanpa mengecek `Median` dan `Max`** → berisiko salah menyimpulkan harga rata-rata saat ada outlier ekstrem.
- ❌ **Menganggap korelasi = sebab-akibat** (*correlation does not imply causation*).

---

## 📝 Tugas Praktikum (Sesuai Modul 1)

1. Lakukan **eksplorasi data** secara menyeluruh (`.shape`, `.head()`, `.tail()`, `.info()`, `.mean()`, `.median()`, `.mode()`, `.describe()`, korelasi Kendall, dan *scatterplot*) menggunakan **dataset (`.csv`) yang sudah kalian tentukan pada sesi kelas teori**!
2. **Analisis hasil yang kalian miliki** — jangan hanya menampilkan angka dan grafik, tuliskan interpretasi bisnisnya:
   - Bagaimana perbandingan *Mean*, *Median*, dan *Mode* pada kolom numerik utama? Apakah ada indikasi *outlier*?
   - Variabel mana yang memiliki korelasi Kendall paling kuat (positif maupun negatif), dan apa maknanya bagi bisnis?
   - Rekomendasi awal apa yang dapat diberikan berdasarkan pola *scatterplot* yang terlihat?

### 📊 Rubrik Penilaian Singkat

| Komponen | Bobot | Indikator |
| :--- | :---: | :--- |
| Import & Inspeksi Data | 20% | CSV terbaca dengan separator benar, `.shape/.head/.tail/.info` lengkap |
| Pemusatan & Statistika Deskriptif | 25% | Perhitungan Mean, Median, Mode, `.describe()` benar + deteksi outlier |
| Korelasi Kendall & Scatterplot | 25% | Matriks korelasi (`numeric_only=True`) dan visualisasi rapi & terbaca |
| Analisis & Interpretasi Bisnis | 30% | Penjelasan kritis & rekomendasi bisnis yang selaras dengan temuan data |

---

*Program Studi S1 Bisnis Digital — Telkom University Surabaya*
