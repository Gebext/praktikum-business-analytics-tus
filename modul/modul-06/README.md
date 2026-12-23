# Modul 6 — Asistensi Project 1 (Tahap 2: Implementasi Model, Evaluasi, Interpretasi Bisnis, & Kesimpulan)

![Modul](https://img.shields.io/badge/Modul-06-10B981?style=flat-square)
![Topik](https://img.shields.io/badge/Topik-Asistensi%20Project%201%20(Modelling%20%26%20Finalisasi)-2563EB?style=flat-square)
![Tools](https://img.shields.io/badge/Tools-Google%20Colab%20%7C%20Regresi%20%7C%20Klasifikasi%20%7C%20Laporan-8B5CF6?style=flat-square)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gebext/praktikum-business-analytics-tus/blob/main/modul/modul-06/Modul_06_Template_EndToEnd_Project1.ipynb)

> **Program Studi S1 Bisnis Digital — Fakultas Ekonomi dan Bisnis, Telkom University Surabaya**  
> Mata Kuliah: **Praktikum Business Analysis / Business Analytics**  
> *Panduan tuntas Asistensi Project 1 (Pertemuan 6) — dari penguasaan konsep & eksekusi kode hingga interpretasi bisnis, Q&A sidang, dan finalisasi Laporan Akhir*

---

## 🎯 Tujuan Asistensi Modul 6 (Sesuai PDF)

Pada pertemuan Asistensi Project 1 tahap kedua ini, seluruh anggota kelompok diharapkan mampu:
1. **Menyampaikan konsep dasar** regresi atau klasifikasi dengan bahasa sendiri.
2. **Menguasai metode** regresi atau klasifikasi yang dipilih pada Modul 5.
3. **Mengaplikasikan metode** regresi atau klasifikasi pada dataset permasalahan bisnis kelompok di Python/Colab.
4. **Menganalisis dan menginterpretasikan hasil** model (persamaan, metrik evaluasi, grafik, & prediksi data baru) ke dalam bahasa bisnis.
5. **Menyimpulkan hasil** akhir dari Project 1 secara utuh di dalam dokumen laporan.

### 📋 Metode Pelaksanaan Asistensi
1. Dilakukan oleh **seluruh anggota kelompok** sesuai studi kasus kelas.
2. Dilaksanakan secara ***offline* di ruang laboratorium** bersama asisten praktikum.
3. Progres asistensi didokumentasikan lengkap pada **Dokumen Laporan Project 1** (Bab A s.d. Bab E + bukti validasi).

---

## 1. Blueprint Eksekusi Modul 6 (*Jalur Regresi* vs *Jalur Klasifikasi*)

Pastikan alur kode di Google Colab kelompok Anda tidak ada langkah yang terlewat. Ikuti jalur sesuai metode yang sudah di-ACC pada Modul 5:

<p align="center">
  <img src="./assets/01_jalur_eksekusi_regresi_vs_klasifikasi.svg" alt="Animasi Blueprint Eksekusi Project 1 Jalur Regresi vs Jalur Klasifikasi" width="100%"/>
</p>

### Cheat Sheet 1-Halaman: Penguasaan Konsep (*Siap Jawab Asisten!*)

| Aspek | Jalur A — **Regresi Linier** *(Modul 3)* | Jalur B — **Klasifikasi** *(Modul 4)* |
| :--- | :--- | :--- |
| **Target Output ($Y$)** | Angka kontinu (*Gaji, Omzet, Harga, Unit*) | Kategori / Label (*Churn 0/1, Macet/Lancar*) |
| **Preprocessing Wajib** | Bersih 0 `NaN`/duplikat, semua fitur numerik, cek outlier | Imputasi median, drop kolom ID, `OneHotEncoder(sparse_output=False)` |
| **Model Utama** | `smf.ols()` (cek `P>\|t\| < 0,05`) + `LinearRegression()` | `DecisionTreeClassifier(min_impurity_decrease=0.01)` vs `GaussianNB()` |
| **Cara Kerja Singkat** | **OLS** mencari 1 garis/bidang dengan jumlah kuadrat error ($\sum e_i^2$) terkecil | **Decision Tree:** pecah berdasarkan *Information Gain/Gini* tertinggi; **Naive Bayes:** kalikan *Prior × Likelihood* (Teorema Bayes) |
| **Metrik Evaluasi Wajib** | `R² Train vs Test`, `Adj. R²`, `MAE`, `MSE`, `RMSE` | `Confusion Matrix (TN/FP/FN/TP)`, `Accuracy`, `Precision`, `Recall`, `F1`, `Kappa`, `ROC-AUC` |
| **Visualisasi Wajib** | Heatmap Korelasi, `sns.regplot` (Actual vs Predicted), Residual Plot | `tree.plot_tree()`, Heatmap Confusion Matrix, Kurva ROC-AUC Gabungan |

---

## 2. Rumus Emas Bab C: Ubah Angka Python → Insight → Aksi Bisnis!

Kesalahan terbesar laporan praktikum mahasiswa adalah **menempelkan screenshot output Python lalu selesai begitu saja**. Ingat: di Prodi **Bisnis Digital**, tugas Anda adalah menjadi jembatan antara *data* dan *keputusan bisnis*!

<p align="center">
  <img src="./assets/02_translasi_angka_ke_insight_bisnis.svg" alt="Animasi Jembatan Translasi Angka Teknis ke Insight dan Rekomendasi Bisnis" width="100%"/>
</p>

---

## 3. Dokter Kesehatan Model: *Underfitting* vs *Good Fit* vs *Overfitting*

Salah satu pertanyaan yang **pasti** muncul saat asistensi Modul 6 adalah: *"Apakah model kalian overfitting? Dari mana kalian tahu?"*  
Jawab dengan mantap menggunakan perbandingan **Skor Training vs Testing**:

<p align="center">
  <img src="./assets/03_diagnosa_model_overfit_underfit.svg" alt="Animasi Diagnosa Model Underfitting vs Good Fit vs Overfitting" width="100%"/>
</p>

> 🎮 **Ingin langsung menguji angka skor model kelompok Anda?** Buka [`simulasi_interaktif.html`](./simulasi_interaktif.html) (Tab 2: **Dokter Kesehatan Model**) — geser slider `R² Train/Test` atau `Accuracy/Precision/Recall/AUC` kelompok Anda untuk mendapat diagnosa otomatis + draf kalimat analisis untuk Bab C & E!

---

## 4. Anatomi Lengkap Laporan Akhir Project 1 (Sesuai Template PDF Hal. 72–77)

<p align="center">
  <img src="./assets/04_anatomi_laporan_akhir_dan_validasi.svg" alt="Animasi Anatomi 5 Bab Wajib Laporan Akhir Project 1" width="100%"/>
</p>

### Template Cepat Tabel Validasi Dosen / Asisten (Bab D) & Lembar Kontribusi

**Lembar Kontribusi Kelompok:**
| No | NIM | Nama Lengkap | Kontribusi Spesifik |
| :-: | :--- | :--- | :--- |
| 1 | `120123xxxx` | Anggota 1 | Perumusan masalah, EDA, & penyusunan Bab A |
| 2 | `120123xxxx` | Anggota 2 | Data Cleaning, Preprocessing, & Bab B |
| 3 | `120123xxxx` | Anggota 3 | Implementasi model, evaluasi, & visualisasi Bab C |
| 4 | `120123xxxx` | Anggota 4 | Interpretasi bisnis, prediksi data baru, & Bab E |

**Bab D — Log Validasi Asistensi (Modul 5 → Modul 6):**
| No | Masukan Dosen / Asisten | Yang Sudah Dilakukan Kelompok |
| :-: | :--- | :--- |
| 1 | *(Contoh)* Latar belakang belum mencantumkan angka masalah | Ditambahkan fakta churn rate 26,5% & 42,7% per kontrak bulanan di Bab A |
| 2 | *(Contoh)* Tambahkan perbandingan kurva ROC-AUC & prediksi data baru | Ditambahkan plot ROC gabungan & simulasi 3 profil pelanggan baru di Bab C |

---

## 5. Checklist Final Sebelum Mengumpulkan Project 1

- [ ] Seluruh cell di file Google Colab (`.ipynb`) sudah di-**Run All** dari atas sampai bawah dengan **0 error**.
- [ ] Hasil evaluasi menampilkan **perbandingan skor** (Train vs Test untuk Regresi; atau Decision Tree vs Naive Bayes untuk Klasifikasi).
- [ ] Ada minimal **3 skenario prediksi data baru** beserta terjemahan maknanya untuk keputusan manajemen.
- [ ] **Bab E (Kesimpulan)** menjawab satu per satu seluruh poin **Tujuan** yang ditulis di Bab A.
- [ ] **Bab D (Validasi)** sudah mencatat seluruh masukan asisten dari Modul 5 & Modul 6 beserta tindak lanjutnya.
- [ ] Seluruh anggota kelompok sudah berlatih 10 pertanyaan Q&A di [`simulasi_interaktif.html`](./simulasi_interaktif.html)!

---

## 🛠️ File Pendukung Modul 6

| File | Deskripsi |
| :--- | :--- |
| [`Modul_06_Template_EndToEnd_Project1.ipynb`](./Modul_06_Template_EndToEnd_Project1.ipynb) | Notebook Colab **Template End-to-End Project 1** siap pakai — berisi **Jalur A (Regresi + OLS + Diagnosa Overfit + Prediksi Skenario)** dan **Jalur B (Klasifikasi Decision Tree vs Naive Bayes + CM + ROC-AUC)** yang tinggal disesuaikan dengan dataset kelompok Anda! |
| [`simulasi_interaktif.html`](./simulasi_interaktif.html) | **Project 1 Defense Q&A & Model Doctor Lab** (berbasis browser) — berisi **10 Flashcard Pertanyaan Asisten/Dosen + Model Jawaban Profesional** serta **Dokter Kesehatan Model & Generator Draf Analisis Bab C/E**! |

---

*Program Studi S1 Bisnis Digital — Fakultas Ekonomi dan Bisnis, Telkom University Surabaya*
