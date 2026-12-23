# Modul 4 — Data Modelling: Classification (*Decision Tree* & *Naive Bayes*)

![Modul](https://img.shields.io/badge/Modul-04-0EA5E9?style=flat-square)
![Topik](https://img.shields.io/badge/Topik-Data%20Modelling%20%E2%80%94%20Classification-2563EB?style=flat-square)
![Tools](https://img.shields.io/badge/Tools-Python%20%7C%20Colab%20%7C%20Scikit--Learn-10B981?style=flat-square)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gebext/praktikum-business-analytics-tus/blob/main/modul/modul-04/Modul_04_Data_Modelling_Classification.ipynb)

> **Program Studi S1 Bisnis Digital — Fakultas Ekonomi dan Bisnis, Telkom University Surabaya**  
> Mata Kuliah: **Praktikum Business Analysis / Business Analytics**  
> *Disusun berdasarkan Modul 4 Tim Asisten Praktikum Bisnis Digital, dilengkapi analogi pemula, pohon keputusan nyata `customer_churn.csv`, 4 animasi SVG, serta Lab Klasifikasi Interaktif*

---

## 🎯 Tujuan Praktikum

Setelah menyelesaikan Modul 4 ini, mahasiswa mampu:
1. **Menyimpulkan konsep Klasifikasi** (*Kelas*, *Prediktor*, *Training Set*, *Testing Set*, serta membedakannya dengan Regresi pada Modul 3).
2. **Menyimpulkan konsep *Decision Tree*** (*Root Node*, *Branches*, *Leaf Node*, *Entropy*, *Information Gain*, & *Gini Impurity*) dan ***Naive Bayes*** (*Teorema Bayes* & asumsi independensi fitur).
3. **Mengimplementasikan model Klasifikasi (*Decision Tree* & *Gaussian Naive Bayes*) menggunakan Python** di Google Colab pada studi kasus nyata **Prediksi *Customer Churn* Telko** (`7.043` pelanggan).
4. **Mengevaluasi dan membandingkan performa kedua model** menggunakan **Confusion Matrix, Accuracy, Precision, Recall, F1-Score, Cohen's Kappa, dan Kurva ROC-AUC**, serta memilih model terbaik berdasarkan **dampak bisnis**!

---

## 🧠 Peta Konsep Modul 4

```mermaid
flowchart TD
    ROOT["Modul 4: Data Modelling — Classification<br/>(Memprediksi Label / Kategori dengan Python)"]

    ROOT --> BASIC["1. Konsep Dasar Klasifikasi"]
    BASIC --> B1["Kelas (Target Y): Churn (1) vs Stay (0)<br/>Prediktor (Fitur X): Kontrak, Fiber, tenure, dll."]
    BASIC --> B2["Train Set (70% / 4.930)<br/>Test Set (30% / 2.113)"]

    ROOT --> PREP["2. Data Preprocessing"]
    PREP --> PR1["Missing Values: TotalCharges (11 NaN)<br/>→ fillna(median)"]
    PREP --> PR2["Teks → Angka: OneHotEncoder<br/>(gender, Internet, Contract, Payment)"]

    ROOT --> ALG["3. Dua Algoritma Utama"]
    ALG --> DT["Decision Tree<br/>Root → Branch → Leaf<br/>Entropy / Gini & Information Gain"]
    ALG --> NB["Naive Bayes (GaussianNB)<br/>Teorema Bayes: P(A|B) = P(B|A)·P(A)/P(B)<br/>Asumsi fitur independen ('Naive')"]

    ROOT --> EVAL["4. Evaluasi & Duel Model"]
    EVAL --> E1["Confusion Matrix (TN, FP, FN, TP)<br/>Accuracy, Precision, Recall, F1, Kappa"]
    EVAL --> E2["Kurva ROC-AUC:<br/>Naive Bayes (0,846) vs Decision Tree (0,811)"]
    EVAL --> E3["Prediksi Data Baru & Strategi Retensi"]

    style ROOT fill:#0F172A,stroke:#38BDF8,stroke-width:2px,color:#F8FAFC
    style BASIC fill:#1E3A8A,stroke:#60A5FA,color:#EFF6FF
    style PREP fill:#451A03,stroke:#F59E0B,color:#FEF3C7
    style DT fill:#064E3B,stroke:#34D399,color:#ECFDF5
    style NB fill:#3B0764,stroke:#C084FC,color:#F3E8FF
    style EVAL fill:#4C0519,stroke:#FB7185,color:#FFE4E6
```

---

## 1. Apa itu Klasifikasi? (*Kamus Cepat untuk Orang Awam*)

Jika di **Modul 3 (Regresi)** kita memprediksi **angka bebas** (misalnya gaji `Rp 6.340.349` atau penjualan `49 unit`), maka di **Modul 4 (Klasifikasi)** kita memprediksi **label / kategori kelompok** — misalnya:
- Apakah pelanggan telekomunikasi ini akan **Berhenti Berlangganan (`Churn = 1`)** atau **Tetap Bertahan (`No Churn = 0`)**?
- Apakah email ini **Spam** atau **Bukan Spam**?
- Apakah pengajuan pinjaman ini **Lancar** atau **Berisiko Macet**?

<p align="center">
  <img src="./assets/01_konsep_klasifikasi_vs_regresi.svg" alt="Animasi Konsep Klasifikasi vs Regresi dan Alur Supervised Classification" width="100%"/>
</p>

### 4 Istilah Wajib dalam Klasifikasi (Sesuai Modul 4 PDF)
1. **Kelas (*Class* / Target $Y$):** Label hasil akhir yang ingin ditebak (pada studi kasus kita: `Churn` bernilai `0` atau `1`).
2. **Prediktor (*Features* / $X$):** Ciri-ciri input yang menjadi petunjuk (mis. `Contract`, `InternetService`, `tenure`, `PaymentMethod`, `MonthlyCharges`).
3. **Set Data Pelatihan (*Training Set* — 70%):** Kumpulan data lengkap beserta kunci jawabannya (`4.930` pelanggan) untuk melatih model mengenali pola.
4. **Set Data Uji (*Testing Set* — 30%):** Soal ujian baru (`2.113` pelanggan) yang disembunyikan saat latihan untuk mengukur akurasi model secara objektif.

**4 Algoritma Klasifikasi Populer:** *Decision Tree* (fokus 1), *Naive Bayes* (fokus 2), *Support Vector Machine (SVM)*, dan *k-Nearest Neighbor (k-NN)*.

---

## 2. Memahami *Decision Tree* (Pohon Keputusan)

> 💡 **Analogi "Permainan Tebak-Tebakan 20 Pertanyaan / Flowchart Dokter":**  
> Saat dokter mendiagnosis pasien, dokter tidak langsung menebak — melainkan bertanya berurutan mulai dari gejala yang **paling menentukan**: *"Apakah demam > 38°C?" → Ya → "Apakah ada ruam merah?" → Ya → Kesimpulan!*  
> **Decision Tree** bekerja persis seperti itu! Komputer otomatis memilih pertanyaan paling ampuh di puncak pohon, lalu memecah data menjadi cabang-cabang lebih kecil sampai terbentuk kesimpulan akhir.

<p align="center">
  <img src="./assets/02_anatomi_decision_tree_churn.svg" alt="Animasi Anatomi Decision Tree Nyata pada Dataset Customer Churn" width="100%"/>
</p>

### 5 Bagian Penting *Decision Tree*
- ***Root Node* (Akar):** Pertanyaan pertama di puncak pohon — dipilih dari fitur dengan daya pisah terkuat (`Contract == Month-to-month?`).
- ***Branches* (Ranting / Cabang):** Jalur jawaban (`Ya` / `Tidak` atau `≤ batas` / `> batas`).
- ***Leaf Node* (Daun):** Kotak paling bawah yang berisi **keputusan kelas akhir** (`CHURN` atau `BERTAHAN`).
- ***Entropy* / *Gini Impurity*:** Ukuran seberapa "campur aduk" data di dalam sebuah kotak.
  - Nilai **`0`** = **murni 100%** satu kelas (mis. semua pelanggan bertahan → sangat mudah ditebak!).
  - Nilai maksimal (**Entropy `1,0` bit** / **Gini `0,5`**) = campur **50:50** (paling membingungkan!).
- ***Information Gain*:** Seberapa besar penurunan kebingungan (*Entropy*) setelah data dipecah oleh suatu fitur. Makin tinggi *Information Gain*, makin layak fitur itu jadi pertanyaan teratas!
  - Pada `customer_churn.csv`: **`Contract` (`IG = 0,1420 bit`)** paling tinggi → otomatis jadi *Root Node*, diikuti `InternetService` (`0,0802`), `PaymentMethod` (`0,0642`), sedangkan `gender` (`0,0001`) hampir tidak berguna sama sekali!

### Kelebihan & Kekurangan *Decision Tree*
- ✅ **Kelebihan:** Sangat mudah dibaca manusia (*white-box*), otomatis mengeliminasi fitur yang tak penting (`gender` tak pernah dipakai!).
- ⚠️ **Kekurangan:** Jika pohon dibiarkan tumbuh terlalu dalam tanpa batas (*pruning*), pohon bisa menghafal data latih (*overfitting*). Karena itu di praktikum kita pasang `min_impurity_decrease=0.01`!

---

## 3. Memahami *Naive Bayes* ("Detektif Probabilitas")

**Naive Bayes** adalah algoritma klasifikasi berbasis peluang yang menggunakan **Teorema Bayes**:

$$P(A \mid B) = \frac{P(B \mid A) \cdot P(A)}{P(B)}$$

| Simbol | Nama | Arti dalam Kasus *Customer Churn* |
| :-: | :--- | :--- |
| **$P(A \mid B)$** | **Posterior** | Peluang pelanggan **Churn** *setelah* kita melihat seluruh ciri-cirinya ($B$). **Ini yang kita cari!** |
| **$P(B \mid A)$** | **Likelihood** | Seberapa sering ciri-ciri $B$ (mis. kontrak bulanan, Fiber optic, *electronic check*) muncul di kalangan pelanggan yang memang Churn. |
| **$P(A)$** | **Prior** | Peluang dasar pelanggan Churn sebelum tahu ciri apa pun (**26,5%** = 1.869 dari 7.043 pelanggan). |
| **$P(B)$** | **Evidence** | Proporsi kemunculan ciri-ciri $B$ pada keseluruhan dataset (sebagai penyeimbang agar total peluang = 100%). |

<p align="center">
  <img src="./assets/03_teorema_naive_bayes_visual.svg" alt="Animasi Cara Kerja Teorema Naive Bayes" width="100%"/>
</p>

> 💡 **Kenapa Disebut "Naive" (Polos)?**  
> Karena algoritma ini dengan "polos" mengasumsikan **setiap fitur saling independen (tidak saling memengaruhi)** — misalnya kehadiran layanan *Fiber optic* dianggap tidak berhubungan dengan besarnya *MonthlyCharges*. Di dunia nyata asumsi ini jarang 100% benar, **tetapi** penyederhanaan ini membuat Naive Bayes bekerja **sangat cepat, hemat memori, dan sering menghasilkan *Recall* serta *ROC-AUC* yang luar biasa tinggi!**

---

## 4. Cara Membaca Rapor Evaluasi Klasifikasi (*Confusion Matrix* & *ROC-AUC*)

Kesalahan paling fatal pemula di klasifikasi adalah **hanya melihat *Accuracy***!  
Bayangkan 95% pelanggan Anda tidak pernah churn. Model "malas" yang menebak *semua orang pasti Bertahan* akan mendapat **Accuracy 95%**, padahal gagal total mendeteksi 100% pelanggan yang kabur!

Karena itu kita wajib membaca **Confusion Matrix (2×2)** dan **Kurva ROC-AUC**:

<p align="center">
  <img src="./assets/04_confusion_matrix_dan_roc_auc.svg" alt="Animasi Confusion Matrix dan Perbandingan ROC-AUC Decision Tree vs Naive Bayes" width="100%"/>
</p>

### Arti 4 Kotak *Confusion Matrix* & 5 Metrik Utama
- **TN (*True Negative*):** Pelanggan asli *Stay*, ditebak *Stay* → ✅ Benar.
- **TP (*True Positive*):** Pelanggan asli *Churn*, ditebak *Churn* → ✅ Benar (berhasil dicegah!).
- **FP (*False Positive* / *False Alarm*):** Pelanggan asli *Stay*, tapi dicurigai *Churn* → biaya keluar untuk promo retensi yang sebenarnya tidak perlu.
- **FN (*False Negative* / Lolos Kabur!):** Pelanggan asli *Churn*, tapi ditebak *Stay* → **bahaya terbesar!** Pelanggan hilang tanpa sempat kita hubungi!

| Metrik | Rumus | Makna Sederhana | Decision Tree | Naive Bayes |
| :--- | :--- | :--- | :-: | :-: |
| **Accuracy** | $\frac{TP+TN}{\text{Total}}$ | Persentase seluruh tebakan yang benar | **80,22%** 🏆 | 75,44% |
| **Precision** | $\frac{TP}{TP+FP}$ | Dari semua yang dicap *Churn*, berapa % yang benar-benar *Churn*? | **68,84%** 🏆 | 50,53% |
| **Recall** | $\frac{TP}{TP+FN}$ | Dari semua pelanggan yang benar-benar kabur, berapa % yang berhasil kita tangkap? | 38,07% | **81,63%** 🏆 |
| **F1-Score** | $2 \cdot \frac{\text{Prec}\cdot\text{Rec}}{\text{Prec}+\text{Rec}}$ | Rata-rata harmonis Precision & Recall (wajib saat data tak seimbang!) | 49,02% | **62,42%** 🏆 |
| **ROC-AUC** | Luas di bawah kurva ROC | Kemampuan model memisahkan kelas Churn vs Stay di semua *threshold* (`0,5` = acak, `1,0` = sempurna) | 0,8108 | **0,8460** 🏆 |

> 🏆 **Pelajaran Bisnis Emas:**  
> - Pilih **Decision Tree** jika **budget promo retensi sangat terbatas** (butuh *Precision* tinggi agar tak salah sasaran) dan manajemen butuh aturan *flowchart* yang mudah dijelaskan.  
> - Pilih **Naive Bayes** jika **biaya kehilangan pelanggan (FN) jauh lebih mahal daripada biaya mengirim promo retensi (FP)** — dengan *Recall* **81,6%**, Naive Bayes menangkap **2× lebih banyak calon pelanggan kabur** (431 vs 201 orang)!

---

## 5. Panduan Praktik Python & Google Colab (Langkah-demi-Langkah)

Seluruh kode di bawah ini mengacu pada Modul 4 PDF dengan **perbaikan kompatibilitas modern (`scikit-learn >= 1.4` / Google Colab 2026)**:

### Langkah 1 — Load Dataset (`sep=';'`) & Tangani Missing Values
```python
import pandas as pd
df_churn = pd.read_csv('customer_churn.csv', sep=';')

# Isi 11 nilai kosong pada TotalCharges menggunakan Median
median = df_churn['TotalCharges'].median()
df_churn['TotalCharges'] = df_churn['TotalCharges'].fillna(median)
```

### Langkah 2 — *One-Hot Encoding* untuk 4 Kolom Kategori
> ⚠️ **Fix Penting untuk Google Colab Modern:** Di PDF tertulis `OneHotEncoder(sparse=False)`, namun pada `scikit-learn >= 1.4` argumen tersebut wajib ditulis **`sparse_output=False`** agar tidak memunculkan `TypeError`!
```python
from sklearn.preprocessing import OneHotEncoder

cat_cols = ['gender', 'InternetService', 'Contract', 'PaymentMethod']
encoder = OneHotEncoder(sparse_output=False)

df_ohe = pd.DataFrame(
    encoder.fit_transform(df_churn[cat_cols]),
    columns=encoder.get_feature_names_out(cat_cols)
)
df_encoded = pd.concat([df_churn.drop(columns=cat_cols), df_ohe], axis=1)
```

### Langkah 3 — Pisah Fitur, Target, & Train-Test Split (70:30)
```python
from sklearn.model_selection import train_test_split

feature = df_encoded.drop(['customerID', 'TotalCharges', 'Churn'], axis=1)
target  = df_encoded['Churn']

X_train, X_test, y_train, y_test = train_test_split(
    feature, target, shuffle=True, test_size=0.3, random_state=1
)
```

### Langkah 4 — Latih & Evaluasi *Decision Tree* vs *Gaussian Naive Bayes*
```python
from sklearn import tree, metrics
from sklearn.naive_bayes import GaussianNB
import matplotlib.pyplot as plt

# 1. Decision Tree (dengan pruning min_impurity_decrease=0.01)
dtc = tree.DecisionTreeClassifier(min_impurity_decrease=0.01, random_state=1)
dtc.fit(X_train, y_train)
y_pred_dtc = dtc.predict(X_test)

# Visualisasi pohon langsung tanpa perlu pydotplus/graphviz!
plt.figure(figsize=(16, 8))
tree.plot_tree(dtc, feature_names=list(feature.columns),
               class_names=['notchurn', 'churn'], filled=True, rounded=True)
plt.show()

# 2. Gaussian Naive Bayes
gnb = GaussianNB()
gnb.fit(X_train, y_train)
y_pred_gnb = gnb.predict(X_test)

# 3. Bandingkan metrik + ROC AUC
for nama, y_p, y_prob in [
    ('Decision Tree', y_pred_dtc, dtc.predict_proba(X_test)[:, 1]),
    ('Naive Bayes',   y_pred_gnb, gnb.predict_proba(X_test)[:, 1]),
]:
    print(f"=== {nama} ===")
    print("Accuracy :", round(metrics.accuracy_score(y_test, y_p), 4))
    print("Precision:", round(metrics.precision_score(y_test, y_p), 4))
    print("Recall   :", round(metrics.recall_score(y_test, y_p), 4))
    print("F1-Score :", round(metrics.f1_score(y_test, y_p), 4))
    print("Kappa    :", round(metrics.cohen_kappa_score(y_test, y_p), 4))
    print("ROC AUC  :", round(metrics.roc_auc_score(y_test, y_prob), 4))
```

---

## 6. Diagram Alur Pipeline Klasifikasi End-to-End

```mermaid
flowchart LR
    S1["1. Load CSV<br/>customer_churn.csv<br/>7.043 baris, sep=';'"] --> S2["2. Imputasi NaN<br/>TotalCharges (11)<br/>→ fillna(median)"]
    S2 --> S3["3. One-Hot Encode<br/>4 kolom teks →<br/>25 fitur numerik"]
    S3 --> S4["4. Split 70 : 30<br/>4.930 Train<br/>2.113 Test"]
    S4 --> S5A["5a. Decision Tree<br/>plot_tree() + CM"]
    S4 --> S5B["5b. Naive Bayes<br/>GaussianNB() + CM"]
    S5A --> S6["6. Komparasi ROC-AUC<br/>& Prediksi Data Baru<br/>→ Aksi Retensi!"]
    S5B --> S6

    style S1 fill:#1E293B,stroke:#94A3B8,color:#F8FAFC
    style S2 fill:#451A03,stroke:#F59E0B,color:#FEF3C7
    style S3 fill:#3B0764,stroke:#C084FC,color:#F3E8FF
    style S4 fill:#0C4A6E,stroke:#38BDF8,color:#E0F2FE
    style S5A fill:#064E3B,stroke:#34D399,color:#ECFDF5
    style S5B fill:#78350F,stroke:#FBBF24,color:#FEF3C7
    style S6 fill:#4C0519,stroke:#FB7185,color:#FFE4E6
```

---

## 🛠️ File Praktikum Modul 4

| File | Deskripsi |
| :--- | :--- |
| [`Modul_04_Data_Modelling_Classification.ipynb`](./Modul_04_Data_Modelling_Classification.ipynb) | Notebook Google Colab lengkap (25 cell): EDA churn rate, imputasi median, One-Hot Encoding modern (`sparse_output=False`), Decision Tree (`plot_tree` + Confusion Matrix + ROC), Gaussian Naive Bayes, Duel Komparasi + `df_compare`, Prediksi 3 Profil Pelanggan Baru, & Template Tugas. |
| [`customer_churn.csv`](./customer_churn.csv) | Dataset resmi Modul 4 (`7.043 baris × 20 kolom`, pemisah `sep=';'`) berisi atribut demografi, layanan, kontrak, tagihan, dan label `Churn (0/1)`. |
| [`simulasi_interaktif.html`](./simulasi_interaktif.html) | **Interactive Classification Lab** di browser (3 tab): (1) Ubah profil pelanggan dan lihat jalur Decision Tree menyala *real-time* vs probabilitas Naive Bayes, (2) Geser slider **Threshold** untuk melihat perubahan Confusion Matrix & titik kurva ROC-AUC, (3) **Kalkulator Biaya Bisnis** FP vs FN! |

### 🚀 Cara Menjalankan Praktikum
1. **Google Colab (1 Klik):** Klik tombol **Open in Colab** di atas — notebook otomatis mengambil `customer_churn.csv` dari repository GitHub jika file belum di-upload manual!
2. **Lokal (VS Code / Jupyter):** Jalankan dari folder `modul/modul-04/`.
3. **Interactive Classification Lab:** Buka [`simulasi_interaktif.html`](./simulasi_interaktif.html) langsung di browser!

---

## ⚠️ Kesalahan yang Sering Terjadi (Checklist Anti-Gagal Pemula)

- ❌ **Memakai `OneHotEncoder(sparse=False)` di Google Colab baru** → akan error! Ganti menjadi **`OneHotEncoder(sparse_output=False)`**.
- ❌ **Lupa `sep=';'`** saat membaca `customer_churn.csv` → seluruh 20 kolom menyatu jadi 1 kolom dan kode gagal total.
- ❌ **Memasukkan `customerID` ke dalam `feature`** → ID pelanggan bersifat unik dan bikin model *error* atau *overfitting*.
- ❌ **Hanya melihat `Accuracy` lalu langsung menyimpulkan Decision Tree lebih baik** → pada data tidak seimbang (*73,5% vs 26,5%*), selalu cek **Recall, F1-Score, dan ROC-AUC**!
- ❌ **Salah urutan kolom saat memprediksi data baru** → pastikan DataFrame data baru memiliki nama & urutan 25 kolom yang **persis sama** dengan `X_train`.

---

## 📝 Tugas Praktikum (Sesuai Modul 4)

1. **Lakukan komparasi model *classification* Decision Tree dan Naive Bayes untuk memprediksi data baru** (minimal 3–5 profil pelanggan/data baru)!
2. **Analisis hasil yang kalian miliki**, meliputi:
   - Penjelasan jalur keputusan pohon (*Root → Branch → Leaf*) yang paling memengaruhi prediksi kelas.
   - Tabel perbandingan lengkap **Confusion Matrix, Accuracy, Precision, Recall, F1-Score, Cohen's Kappa, dan ROC-AUC** kedua model.
   - **Analisis & Rekomendasi Bisnis:** Jelaskan mengapa kedua model bisa memberi prediksi berbeda pada kasus tertentu, lalu tentukan model mana yang Anda pilih untuk diterapkan di perusahaan beserta alasan risiko *False Positive* vs *False Negative*!

---

*Program Studi S1 Bisnis Digital — Fakultas Ekonomi dan Bisnis, Telkom University Surabaya*
