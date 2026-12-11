# Modul 2 — Data Preparation & Data Cleaning

![Modul](https://img.shields.io/badge/Modul-02-E11D48?style=flat-square)
![Topik](https://img.shields.io/badge/Topik-Data%20Preparation%20%26%20Cleaning-2563EB?style=flat-square)
![Tools](https://img.shields.io/badge/Tools-Python%20%7C%20Google%20Colab%20%7C%20Pandas-10B981?style=flat-square)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gebext/praktikum-business-analytics-tus/blob/main/modul/modul-02/Modul_2.ipynb)

> **Program Studi S1 Bisnis Digital — Fakultas Ekonomi dan Bisnis, Telkom University Surabaya**  
> Mata Kuliah: **Praktikum Business Analysis / Business Analytics**  
> *Disusun berdasarkan Modul 2 Tim Asisten Praktikum Bisnis Digital, diperdalam dengan panduan Data Cleaning menyeluruh*

---

## 🎯 Tujuan Praktikum

Setelah menyelesaikan Modul 2 ini, mahasiswa mampu:
1. **Menyimpulkan konsep *Data Preparation*** serta membedakan secara tegas ciri **data yang sudah *clean*** vs **data yang belum *clean* (*dirty data*)**.
2. **Menjelaskan dampak fatal *dirty data*** terhadap agregasi KPI bisnis, statistik deskriptif, visualisasi, maupun pemodelan *machine learning* (*Garbage In, Garbage Out*).
3. **Mengimplementasikan teknik *Data Cleaning* lengkap di Google Colab** menggunakan `pandas`: menangani duplikat, *missing values* (`dropna` & `fillna`), *whitespace* tersembunyi, kapitalisasi & kategori tidak konsisten, teks nyasar di kolom angka (`pd.to_numeric`), hingga koreksi nilai tidak masuk akal (*invalid values*).
4. **Mengekspor dataset yang telah bersih dan tervalidasi** (`.to_csv(..., index=False)`) agar siap digunakan untuk analisis dan pemodelan lanjutan.

---

## 🧠 Peta Konsep Modul 2

```mermaid
flowchart TD
    ROOT["Modul 2: Data Preparation & Data Cleaning<br/>dengan Python & Google Colab"]

    ROOT --> DEF["Definisi Kualitas Data"]
    DEF --> DIRTY["Dirty Data (Belum Clean):<br/>Duplikat, NaN, Whitespace, Typo/Case,<br/>Tipe Salah, Nilai Mustahil"]
    DEF --> CLEAN["Clean Data (Siap Analisis):<br/>6 Dimensi Kualitas Terpenuhi"]

    ROOT --> IMPACT["Dampak Dirty Data"]
    IMPACT --> IMP1["KPI & Agregasi Salah<br/>(17 kota palsu vs 6 kota asli)"]
    IMPACT --> IMP2["Bias Mean & Model ML Rusak<br/>(Usia 200/-5, Gaji bertipe teks)"]
    IMPACT --> IMP3["Double Counting & Biaya Boros<br/>(Baris duplikat)"]

    ROOT --> TECH["7 Teknik Data Cleaning (Pandas)"]
    TECH --> T1["1. drop_duplicates()"]
    TECH --> T2["2. str.strip() & str.title()"]
    TECH --> T3["3. replace() Nilai Mustahil & Kategori"]
    TECH --> T4["4. pd.to_numeric(errors='coerce')"]
    TECH --> T5["5. dropna() & fillna() sesuai konteks"]

    DIRTY --> TECH
    TECH --> VERIFY{"Audit Ulang & Export:<br/>info(), isnull().sum(), value_counts()<br/>→ to_csv('data_yang_bersih.csv')"}
    CLEAN --> VERIFY

    style ROOT fill:#0F172A,stroke:#38BDF8,stroke-width:2px,color:#F8FAFC
    style DIRTY fill:#4C0519,stroke:#FB7185,color:#FFE4E6
    style CLEAN fill:#064E3B,stroke:#34D399,color:#ECFDF5
    style IMPACT fill:#451A03,stroke:#F59E0B,color:#FEF3C7
    style VERIFY fill:#1E3A8A,stroke:#60A5FA,stroke-width:2px,color:#EFF6FF
```

---

## 1. Apa itu Data Preparation? (*Analogi Dapur Restoran*)

**Data Preparation** adalah proses mengumpulkan, memeriksa, membersihkan (*data cleaning*), mentransformasi, dan mengorganisasikan data mentah sebelum dianalisis lebih lanjut.

> 💡 **Analogi "Dapur Restoran & Prinsip *Garbage In, Garbage Out* (GIGO)":**  
> Bayangkan Anda koki di restoran bintang 5 yang akan memasak sup spesial. Bahan mentah dari pasar (*raw data*) pasti masih berlumpur, ada daun busuk (*outlier/invalid*), ada bahan yang tidak lengkap (*missing value*), label bumbu campur aduk (*inkonsistensi kategori*), atau terbeli dobel (*duplikat*).  
> Jika Anda **langsung memasak tanpa mencuci & menyortir**, sebagus apa pun resep dan wajan Anda (*dashboard BI / Machine Learning*), rasa masakannya pasti gagal! Di industri data, **60%–80% waktu analis** justru dihabiskan di tahap *Data Preparation & Cleaning* ini.

<p align="center">
  <img src="./assets/01_garbage_in_garbage_out.svg" alt="Animasi Analogi Garbage In Garbage Out Data Cleaning" width="100%"/>
</p>

---

## 2. Definisi Data yang Clean vs Belum Clean (*Dirty Data*)

Bagaimana seorang *business analyst* tahu kapan data masih **kotor (*dirty*)** dan kapan sudah **bersih (*clean*)**? Gunakan **6 Dimensi Kualitas Data** berikut sebagai standar audit:

| No | Dimensi Kualitas | ❌ Ciri Data Belum Clean (*Dirty Data*) | ✅ Ciri Data Sudah Clean (*Clean Data*) | Contoh Nyata di `dataset_regresi_kotor.csv` |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Uniqueness** *(Keunikan)* | Ada baris transaksi/orang tercatat ganda (*duplikat*). | Setiap entitas/transaksi hanya tercatat 1 kali. | `df.duplicated(keep=False).sum()` = **6** (3 duplikat identik). |
| **2** | **Completeness** *(Kelengkapan)* | Banyak sel kosong (`NaN` / `null`) tanpa penanganan. | Tidak ada `NaN` tak terkendali; sudah di-*drop* atau diimputasi sesuai aturan bisnis. | `Nama` (3), `Asal` (6), `Divisi` (7), `Usia` (9), `LamaKerja` (9), `Gaji` (7), `gender` (33). |
| **3** | **Uniformity** *(Kerapian Teks)* | Ada spasi tersembunyi di awal/akhir teks (*whitespace*). | Semua string rapi tanpa spasi ekstra. | `"  Jack Allen  "`, `"  Surabaya"`, `"  Mojokerto"`. |
| **4** | **Consistency** *(Konsistensi)* | Satu kategori ditulis dengan banyak variasi huruf/kode. | Satu kategori memiliki 1 penulisan baku yang seragam. | `Asal` pecah jadi **17 variasi** (`surabaya`, `Surabaya`, `  Surabaya`); `gender` pecah jadi **15 variasi** (`f`, `F`, `female`, `FEMALE`, `M`, `male`, `unknown`, dll.). |
| **5** | **Correct Data Type** *(Tipe Data Tepat)* | Kolom angka berubah jadi teks (`object`) karena ada kata nyasar. | Kolom angka bertipe `int`/`float`, tanggal `datetime`, teks `object`/`category`. | `LamaKerja` berisi `"sepuluh"`, `Gaji` berisi `"delapan juta"` → tipe kolom jadi `object`! |
| **6** | **Accuracy & Validity** *(Validitas)* | Terdapat nilai yang mustahil secara logika bisnis (*impossible values*). | Semua nilai berada pada rentang bisnis yang masuk akal. | `Usia = 200` tahun dan `Usia = -5` tahun! |

### X-Ray Tabel: Sebelum vs Sesudah Cleaning

<p align="center">
  <img src="./assets/02_anatomi_dirty_vs_clean.svg" alt="Animasi Anatomi Data Kotor vs Data Bersih" width="100%"/>
</p>

---

## 3. Apa Dampaknya Jika Data Tidak Dibersihkan?

Banyak pemula menganggap *data cleaning* hanyalah pekerjaan "kosmetik". Faktanya, membiarkan *dirty data* masuk ke analisis menimbulkan **4 kerugian bisnis yang fatal**:

<p align="center">
  <img src="./assets/03_dampak_dirty_data_asal.svg" alt="Animasi Dampak Nyata Data Kotor pada KPI dan Statistik" width="100%"/>
</p>

| Dampak | Ilustrasi Nyata pada `dataset_regresi_kotor.csv` | Konsekuensi bagi Keputusan Bisnis |
| :--- | :--- | :--- |
| **1. Salah Hitung KPI & Agregasi** | Kolom `Asal` terpecah jadi **17 kategori palsu**. Surabaya terbaca hanya **15 orang** (padahal aslinya **20 orang** karena `"  Surabaya"` dan `"surabaya"` terpisah!). | Laporan cabang/wilayah meleset hingga **33%**, alokasi anggaran pemasaran per kota jadi salah sasaran. |
| **2. Bias Statistik & Model Regresi Rusak** | Dua nilai mustahil (`Usia = 200` dan `Usia = -5`) menarik rata-rata usia dari **35,09 tahun** menjadi **36,39 tahun**. | Garis regresi / prediksi gaji tertarik ke arah yang salah sehingga akurasi prediksi anjlok. |
| **3. Kode Error / Gagal Diproses** | Satu sel `"delapan juta"` pada kolom `Gaji` mengubah seluruh kolom menjadi `object` (teks). | Perhitungan `.mean()`, `.sum()`, grafik distribusi, dan `scikit-learn` langsung **error / crash**. |
| **4. Double Counting & Pemborosan** | 3 baris karyawan/pelanggan tercatat ganda. | Total beban gaji atau omzet terhitung dobel; kampanye promosi terkirim 2× ke orang yang sama. |

---

## 4. Panduan Lengkap 7 Langkah Data Cleaning di Pandas

Berikut adalah bedah lengkap teknik *cleaning* berdasarkan studi kasus [`Modul_2.ipynb`](./Modul_2.ipynb) pada dataset [`dataset_regresi_kotor.csv`](./dataset_regresi_kotor.csv) (`sep=';'`):

### Langkah 1 — Import & Audit Kesehatan Data (Diagnosa Penyakit)
Jangan pernah langsung menghapus data sebelum mendiagnosa kerusakannya!
```python
import pandas as pd

df = pd.read_csv('dataset_regresi_kotor.csv', sep=';')

df.head()                       # Intip 5 baris awal
df.info()                       # Cek tipe data (perhatikan Gaji & LamaKerja jadi object!)
df.duplicated(keep=False).sum() # Cek jumlah baris duplikat identik
df.isnull().sum()               # Cek jumlah nilai kosong (NaN) di tiap kolom
df['Asal'].value_counts()       # Cek inkonsistensi teks di kolom kategori
df['gender'].unique()           # Cek semua variasi nilai unik di kolom gender
```

### Langkah 2 — Menghapus Data Duplikat (`drop_duplicates`)
```python
# Hapus baris yang seluruh isi kolomnya 100% sama persis
df = df.drop_duplicates()
```
> ⚠️ **Hati-hati Perbedaan Penting:**
> - `df.duplicated().sum()` → mengecek **baris duplikat utuh** (orang & seluruh atributnya persis sama). **Ini yang benar untuk hapus duplikat!**
> - `df['gender'].duplicated().sum()` → mengecek nilai yang berulang dalam **1 kolom kategori saja** (tentu banyak yang sama karena banyak orang bergender `Male`/`Female` — **jangan** di-`drop_duplicates()` per kolom kategori!).

### Langkah 3 — Membersihkan *Whitespace* & Menyeragamkan Kapitalisasi
Spasi tersembunyi di depan/belakang teks (`"  Surabaya"`, `" Jack Allen "`) sering tidak terlihat mata, tetapi dianggap berbeda oleh komputer!
```python
# 1. Hapus baris yang kolom kuncinya ('Nama') kosong
df = df.dropna(subset=['Nama'])

# 2. Hapus spasi berlebih di awal & akhir teks (.str.strip())
df['Nama'] = df['Nama'].str.strip()
df['Asal'] = df['Asal'].str.strip()

# 3. Seragamkan huruf kapital awal tiap kata (.str.title())
#    "surabaya", "SURABAYA", "Surabaya" -> semua jadi "Surabaya"
df['Asal'] = df['Asal'].str.title()
```
*Hasil:* `Asal` yang tadinya terpecah menjadi **17 kategori palsu** langsung menyatu rapi menjadi **6 kota Jawa Timur** (`Malang`, `Gresik`, `Kediri`, `Surabaya`, `Sidoarjo`, `Mojokerto`)!

### Langkah 4 — Koreksi Nilai Tidak Masuk Akal (*Invalid Values*)
Sebelum menghitung `mean` atau `median`, perbaiki dulu nilai yang melanggar aturan bisnis/logika!
```python
# Koreksi typo/nilai mustahil pada Usia (200 tahun -> 20, -5 tahun -> 25)
df['Usia'] = df['Usia'].replace({200: 20, -5: 25})
```
> 💡 **Urutan Emas:** Selalu perbaiki nilai *invalid* (`200`, `-5`) **SEBELUM** menghitung `.mean()` untuk imputasi `NaN`! Jika terbalik, rata-rata yang dipakai untuk menambal `NaN` ikut tercemar!

### Langkah 5 — Mengubah Teks Nyasar Menjadi Angka (`replace` + `pd.to_numeric`)
Saat kolom numerik kemasukan teks seperti `"sepuluh"` atau `"delapan juta"`, seluruh kolom berubah menjadi `object`.
```python
# Kolom LamaKerja: perbaiki teks yang jelas maknanya, lalu paksa konversi numerik
df['LamaKerja'] = df['LamaKerja'].replace('sepuluh', 10)
df['LamaKerja'] = pd.to_numeric(df['LamaKerja'], errors='coerce')
# errors='coerce' mengubah teks tak dikenal (mis. "lima tahun") menjadi NaN agar bisa diimputasi

# Kolom Gaji: perbaiki "delapan juta" -> 8000000, lalu konversi numerik
df['Gaji'] = df['Gaji'].replace('delapan juta', 8000000)
df['Gaji'] = pd.to_numeric(df['Gaji'], errors='coerce')
```

### Langkah 6 — Standarisasi Kategori Tak Konsisten (`replace` Dictionary)
Untuk kolom kategori yang punya singkatan/variasi acak seperti `gender`:
```python
df['gender'] = df['gender'].str.strip()
df['gender'] = df['gender'].replace({
    'female': 'Female', 'FEMALE': 'Female', 'f': 'Female', 'F': 'Female',
    'male': 'Male',     'MALE': 'Male',     'm': 'Male',   'M': 'Male',
    'unknown': 'Unknown', '': 'Unknown', ' ': 'Unknown', 'nan': 'Unknown'
})
```

### Langkah 7 — Menangani *Missing Values* (`dropna` vs `fillna`) Secara Tepat

Tidak semua `NaN` boleh langsung dihapus atau diisi `0`! Pilih strategi sesuai **jenis kolom & aturan bisnis**:

<p align="center">
  <img src="./assets/04_strategi_missing_values.svg" alt="Animasi 4 Strategi Penanganan Missing Values" width="100%"/>
</p>

#### Diagram Alur Keputusan Penanganan *Missing Values* (`NaN`)

```mermaid
flowchart TD
    START(["Ditemukan Missing Values (NaN)<br/>via df.isnull().sum()"]) --> Q1{"Apakah ini kolom kunci/ID<br/>(mis. Nama / Order ID)<br/>& persentase kosong < 5%?"}

    Q1 -->|"Ya"| DROP["dropna(subset=['Nama'])<br/>Hapus baris yang tak bisa diidentifikasi"]
    Q1 -->|"Tidak"| Q2{"Apa tipe data kolom tersebut?"}

    Q2 -->|"Kategori / Teks<br/>(Asal, gender)"| Q3{"Apakah missing sangat sedikit<br/>& ada nilai dominan jelas?"}
    Q3 -->|"Ya (< 5%)"| MODE["fillna(mode) — Nilai paling sering"]
    Q3 -->|"Tidak / Sensitif<br/>(mis. gender 33 kosong)"| UNK["fillna('Tidak Diketahui' / 'Unknown')<br/>Jujur tanpa menebak!"]

    Q2 -->|"Numerik<br/>(Usia, LamaKerja, Gaji, Divisi)"| Q4{"Apakah distribusi normal<br/>atau ada outlier / aturan batas bawah?"}
    Q4 -->|"Normal & bersih dari invalid"| MEAN["fillna(mean)<br/>Contoh: int(df['Usia'].mean())"]
    Q4 -->|"Ada outlier ekstrem"| MED["fillna(median)<br/>Tahan terhadap outlier!"]
    Q4 -->|"Aturan bisnis konservatif / kode"| ZERO["fillna(0) atau fillna(min)<br/>Contoh: Divisi=0, LamaKerja/Gaji=min"]

    style START fill:#0F172A,stroke:#38BDF8,color:#F8FAFC
    style DROP fill:#881337,stroke:#FB7185,color:#FFE4E6
    style UNK fill:#064E3B,stroke:#34D399,color:#ECFDF5
    style MEAN fill:#1E3A8A,stroke:#60A5FA,color:#EFF6FF
    style MED fill:#064E3B,stroke:#34D399,color:#ECFDF5
    style ZERO fill:#78350F,stroke:#F59E0B,color:#FEF3C7
```

```python
# Imputasi sesuai konteks masing-masing kolom di Modul_2.ipynb
df['Asal']      = df['Asal'].fillna('Tidak Diketahui')
df['Divisi']    = df['Divisi'].fillna(0)
df['Usia']      = df['Usia'].fillna(int(df['Usia'].mean()))
df['LamaKerja'] = df['LamaKerja'].fillna(df['LamaKerja'].min())
df['Gaji']      = df['Gaji'].fillna(df['Gaji'].min())
df['gender']    = df['gender'].fillna('Unknown')
```

### Langkah 8 — Audit Akhir & Export ke CSV Bersih
**Wajib** lakukan verifikasi ulang sebelum menyimpan file hasil cleaning!
```python
# Audit akhir: pastikan 0 missing value, 0 duplikat, tipe data sesuai!
print(df.info())
print(df.isnull().sum())
print('Duplikat tersisa:', df.duplicated().sum())

# Simpan dataset bersih (index=False agar tidak muncul kolom 'Unnamed: 0')
df.to_csv('data_yang_bersih.csv', index=False)
```

---

## 5. Diagram Alur Pipeline Cleaning End-to-End

```mermaid
flowchart LR
    S1["1. Load CSV<br/>sep=';'<br/>(127 baris)"] --> S2["2. Audit Awal<br/>info(), duplicated(),<br/>isnull(), value_counts()"]
    S2 --> S3["3. Dedup & Key<br/>drop_duplicates()<br/>dropna(Nama) → 121 baris"]
    S3 --> S4["4. Teks & Kategori<br/>strip(), title(),<br/>replace() gender"]
    S4 --> S5["5. Angka & Invalid<br/>replace(200→20, -5→25)<br/>to_numeric(coerce)"]
    S5 --> S6["6. Imputasi NaN<br/>fillna() sesuai<br/>konteks tiap kolom"]
    S6 --> S7["7. Audit & Export<br/>0 null, 0 duplikat<br/>to_csv(index=False)"]

    style S1 fill:#1E293B,stroke:#94A3B8,color:#F8FAFC
    style S2 fill:#1E293B,stroke:#38BDF8,color:#F8FAFC
    style S3 fill:#4C0519,stroke:#FB7185,color:#FFE4E6
    style S4 fill:#451A03,stroke:#F59E0B,color:#FEF3C7
    style S5 fill:#3B0764,stroke:#C084FC,color:#F3E8FF
    style S6 fill:#0C4A6E,stroke:#38BDF8,color:#E0F2FE
    style S7 fill:#064E3B,stroke:#34D399,color:#ECFDF5
```

---

## 🛠️ File Praktikum Modul 2

| File | Deskripsi |
| :--- | :--- |
| [`Modul_2.ipynb`](./Modul_2.ipynb) | Notebook Colab contoh praktikum lengkap (23 cell: load `dataset_regresi_kotor.csv`, cek duplikat & null, cleaning tiap kolom `Nama`, `Asal`, `Divisi`, `Usia`, `LamaKerja`, `Gaji`, `gender`, serta export `data_yang_bersih.csv`). |
| [`dataset_regresi_kotor.csv`](./dataset_regresi_kotor.csv) | Dataset kotor siap praktik (`127 baris × 7 kolom`, `sep=';'`) berisi seluruh 7 jenis penyakit data (duplikat, *missing values*, *whitespace*, huruf tak konsisten, teks nyasar, nilai mustahil, dan variasi kode gender). |
| [`simulasi_interaktif.html`](./simulasi_interaktif.html) | **Interactive Data Cleaning Lab** berbasis browser — aktifkan/matikan tiap langkah cleaning dengan tombol saklar atau jalankan **▶ Animasi Auto-Clean**, lalu lihat skor kebersihan (`0% → 100%`), tabel sel *before/after*, dan grafik kota `Asal` (`17 → 6`) berubah secara *real-time*! |

### 🚀 Cara Menjalankan Praktikum
1. **Google Colab (1 Klik):** Klik tombol **Open in Colab** di atas, unduh [`dataset_regresi_kotor.csv`](./dataset_regresi_kotor.csv), lalu upload ke folder `/content/` pada panel *Files* Colab sebelum menjalankan Cell 1 (`pd.read_csv("/content/dataset_regresi_kotor.csv", sep=";")`).
2. **Lokal (VS Code / Jupyter):** Ubah path Cell 1 menjadi `'dataset_regresi_kotor.csv'` lalu jalankan dari folder `modul/modul-02/`.
3. **Interactive Data Cleaning Lab:** Buka [`simulasi_interaktif.html`](./simulasi_interaktif.html) langsung di browser tanpa instalasi Python!

---

## ⚠️ Kesalahan yang Sering Terjadi (Checklist Praktikum)

- ❌ **Menyimpan `to_csv()` sebelum semua kolom selesai dibersihkan!** (Pastikan `df.to_csv('data_yang_bersih.csv', index=False)` selalu dijalankan di **cell paling akhir**, termasuk setelah cleaning kolom `gender`!).
- ❌ **Lupa `index=False`** saat `to_csv()` → memunculkan kolom sampah `Unnamed: 0` saat file dibaca ulang.
- ❌ **Menghitung `mean()` untuk `fillna()` SEBELUM mengoreksi nilai mustahil** (`200`, `-5`) → nilai tambalan ikut bias.
- ❌ **Langsung `fillna(0)` untuk semua kolom angka** (misal mengisi `Gaji` atau `Usia` dengan `0`!) → merusak distribusi dan menurunkan rata-rata secara ekstrem.
- ❌ **Salah menggunakan `df['kolom'].duplicated()` alih-alih `df.duplicated()`** saat menghitung baris duplikat.
- ❌ **Menimpa file asli (*raw data*)** → selalu simpan hasil cleaning ke file baru (`*_cleaned.csv` atau `data_yang_bersih.csv`) agar data mentah tetap aman untuk audit.

---

## 📝 Tugas Praktikum (Sesuai Modul 2)

1. Lakukan **Data Preparation & Data Cleaning** secara menyeluruh pada **dataset yang telah kalian eksplorasi pada Modul 1** (atau dataset tugas kelas teori Anda)!
2. **Dokumentasikan dan analisis hasilnya**, mencakup:
   - **Audit Awal (*Dirty Data Report*):** Penyakit data apa saja yang ditemukan? (jumlah duplikat, *missing values* per kolom, inkonsistensi nama produk seperti `Dupleks310` vs `DUPLEKS310` vs `Duplex310`, *whitespace*, tipe data, dan *outlier/invalid values*).
   - **Justifikasi Keputusan Cleaning:** Mengapa Anda memilih `dropna` vs `fillna(mean/median/mode/"Unknown")` pada tiap kolom?
   - **Perbandingan *Before vs After Cleaning*:** Tampilkan perbandingan jumlah baris, jumlah kategori unik, serta *Mean/Median* sebelum dan sesudah cleaning, lalu simpan hasil akhirnya ke file `nama_file_cleaned.csv` (`index=False`)!

### 📊 Rubrik Penilaian Singkat

| Komponen | Bobot | Indikator |
| :--- | :---: | :--- |
| Audit Awal Kualitas Data | 20% | Identifikasi lengkap duplikat, `NaN`, tipe data, inkonsistensi teks & *invalid values* |
| Implementasi Teknik Cleaning | 35% | Seluruh langkah cleaning tepat, urutan benar, tanpa error, dan di-export (`index=False`) |
| Justifikasi & Analisis *Before–After* | 30% | Alasan pemilihan strategi imputasi/koreksi logis + perbandingan dampak angka sebelum vs sesudah |
| Kerapian Notebook & Verifikasi Akhir | 15% | Audit ulang menunjukkan `0` duplikat, `0` null tak tertangani, dan kode mudah dibaca |

---

*Program Studi S1 Bisnis Digital — Telkom University Surabaya*
