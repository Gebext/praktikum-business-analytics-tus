# Modul 5 — Asistensi Project 1 (Tahap 1: Perumusan Masalah, Solusi, Tujuan, & Pemilihan Metode)

![Modul](https://img.shields.io/badge/Modul-05-0284C7?style=flat-square)
![Topik](https://img.shields.io/badge/Topik-Asistensi%20Project%201%20(Proposal%20%26%20Metode)-2563EB?style=flat-square)
![Tools](https://img.shields.io/badge/Tools-Laporan%20Project%20%7C%20Google%20Colab%20%7C%20CRISP--DM-10B981?style=flat-square)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gebext/praktikum-business-analytics-tus/blob/main/modul/modul-05/Modul_05_Template_Proposal_dan_Audit_Dataset.ipynb)

> **Program Studi S1 Bisnis Digital — Fakultas Ekonomi dan Bisnis, Telkom University Surabaya**  
> Mata Kuliah: **Praktikum Business Analysis / Business Analytics**  
> *Panduan lengkap Asistensi Project 1 (Pertemuan 5) sesuai Modul Praktikum & Template Laporan Akhir*

---

## 🎯 Tujuan Asistensi Modul 5 (Sesuai PDF)

Pada pertemuan Asistensi Project 1 tahap pertama ini, mahasiswa (secara berkelompok) diharapkan mampu:
1. **Menyampaikan latar belakang dan urgensi** dari studi kasus bisnis yang diambil.
2. **Menyampaikan solusi analitik** yang diberikan terhadap permasalahan yang diangkat.
3. **Menentukan tujuan** dari *project* yang dikerjakan secara spesifik dan terukur.
4. **Menyampaikan pemilihan metode** (*Regresi* atau *Klasifikasi*) yang paling tepat untuk solusi tersebut.

### 📋 Metode Pelaksanaan Asistensi
1. Dilakukan oleh **seluruh anggota kelompok** sesuai pembagian studi kasus di kelas teori.
2. Dilaksanakan secara ***offline* di ruang laboratorium** bersama asisten praktikum.
3. Progres asistensi didokumentasikan secara tertulis di **Dokumen Laporan Project 1** (mengacu struktur *Template Laporan Akhir*).

---

## 1. Peta Besar Project 1 (*Analogi Arsitek Membangun Rumah*)

Mengapa sebelum langsung *coding* model di Modul 6 kita wajib melewati **Asistensi Modul 5** dulu?

> 💡 **Analogi "Arsitek Membangun Rumah":**  
> Anda tidak mungkin langsung menumpuk batu bata (menulis kode Machine Learning) tanpa tahu mau membangun rumah jenis apa, berapa lantainya, dan di tanah seperti apa!  
> Di industri data (*kerangka kerja CRISP-DM*), tahap paling krusial adalah **Business Understanding** (**Modul 5**: masalah, urgensi, tujuan, pemilihan metode, & audit data awal). Baru setelah pondasinya di-ACC asisten, kita masuk ke tahap **Modelling, Evaluasi, & Interpretasi** di **Modul 6**!

<p align="center">
  <img src="./assets/01_alur_project1_crispdm.svg" alt="Animasi Alur Project 1 CRISP-DM Modul 1 sampai Modul 6" width="100%"/>
</p>

---

## 2. Cara Menyusun Latar Belakang, Urgensi, Solusi, & Tujuan yang Kuat

Salah satu alasan paling sering kelompok diminta **revisi** saat asistensi adalah latar belakang yang terlalu umum (*"Di era digital data sangat penting..."*) tanpa angka masalah dan urgensi yang jelas. Gunakan **Rumus Corong 4 Lapisan** berikut:

<p align="center">
  <img src="./assets/02_piramida_latar_belakang_urgensi.svg" alt="Animasi 4 Lapisan Piramida Latar Belakang dan Urgensi Masalah Bisnis" width="100%"/>
</p>

### Rumus Tujuan Project **SMART**
Pastikan tujuan Anda memenuhi 5 huruf ini:
- **S (*Specific*):** Jelas siapa objeknya & variabel apa yang diprediksi (mis. *gaji karyawan* atau *churn pelanggan telko*).
- **M (*Measurable*):** Ada ukuran keberhasilan (mis. *mencapai $R^2 \ge 60\%$* atau *Recall $\ge 75\%$ & ROC-AUC $\ge 0{,}80$*).
- **A (*Achievable*):** Realistis dikerjakan dengan dataset & waktu Project 1.
- **R (*Relevant*):** Langsung menjawab urgensi bisnis yang ditulis di latar belakang.
- **T (*Time-bound*):** Selesai & tervalidasi dalam rentang Project 1 (Modul 5–6).

---

## 3. Panduan Memilih Metode Project 1 dalam 30 Detik!

Project 1 mengintegrasikan seluruh materi **Modul 1–4** (*Exploration → Preparation → Regresi / Klasifikasi*). Cara paling anti-salah untuk memilih metode adalah melihat **tipe kolom Target ($Y$)** pada dataset kelompok Anda:

<p align="center">
  <img src="./assets/03_pohon_pilih_metode_regresi_vs_klasifikasi.svg" alt="Animasi Pohon Keputusan Memilih Metode Project 1 Regresi vs Klasifikasi" width="100%"/>
</p>

### 6 Contoh Studi Kasus Bisnis Digital & Metode Tepatnya

| No | Studi Kasus Bisnis | Kolom Target ($Y$) | Tipe $Y$ | Metode Project 1 yang Tepat |
| :-: | :--- | :--- | :-: | :--- |
| 1 | Estimasi Gaji Karyawan HR | `Gaji` (Rp) | Angka Kontinu | **Regresi Linier Berganda** + OLS *(Modul 3)* |
| 2 | Prediksi Penjualan Produk dari Budget Iklan | `Penjualan` (Unit / Rp) | Angka Kontinu | **Simple / Multiple Linear Regression** *(Modul 3)* |
| 3 | Estimasi Harga Sewa / Properti | `Harga_Properti` (Rp) | Angka Kontinu | **Regresi Linier Berganda** *(Modul 3)* |
| 4 | Deteksi Pelanggan Berhenti (*Customer Churn*) | `Churn` (`0`/`1`) | Kategori Biner | **Klasifikasi: Decision Tree vs Naive Bayes** *(Modul 4)* |
| 5 | Prediksi Risiko Kredit Macet / *Default* | `Status_Kredit` (`Lancar`/`Macet`) | Kategori Biner | **Klasifikasi: Decision Tree vs Naive Bayes** *(Modul 4)* |
| 6 | Prediksi Pengunjung E-Commerce Jadi Beli | `Converted` (`Ya`/`Tidak`) | Kategori Biner | **Klasifikasi: Decision Tree vs Naive Bayes** *(Modul 4)* |

---

## 4. Checklist 4 Pilar Lolos Asistensi Offline Modul 5

<p align="center">
  <img src="./assets/04_checklist_asistensi_dan_rubrik.svg" alt="Animasi Checklist 4 Pilar Lolos Asistensi Project 1 Modul 5" width="100%"/>
</p>

### Struktur Draf Dokumen Laporan yang Dibawa saat Asistensi Modul 5
Mengacu langsung pada **Template Laporan Akhir (PDF halaman 72–77)**:
1. **Halaman Cover:** Judul Project 1, Nomor Kelompok, Nama & NIM seluruh anggota, Nama Dosen Pengampu, Program Studi S1 Bisnis Digital — Telkom University Surabaya.
2. **Lembar Kontribusi Kelompok:** Tabel `No | NIM | Nama | Kontribusi Spesifik` (pastikan adil & setiap anggota benar-benar paham bagiannya!).
3. **Bab A — Pendahuluan:** Latar Belakang & Fakta Data, Urgensi Masalah, Solusi yang Diusulkan, dan Tujuan Project (*SMART*).
4. **Bab B — Prosedur Kerja (Draf):** Sumber & Kamus Data (*Data Dictionary*), rencana *Data Cleaning* (Modul 2), serta **justifikasi pemilihan metode** (*Regresi* vs *Klasifikasi*) beserta metrik evaluasi yang akan dipakai.
5. **Bab D — Validasi Dosen / Asisten:** Siapkan tabel kosong `No | Masukan Asisten/Dosen | Yang Sudah Dilakukan Kelompok` untuk diisi langsung saat asistensi!

### 🎤 5 Pertanyaan Wajib Asisten saat Asistensi Modul 5 (Latih Sebelum Masuk Lab!)
1. *"Kenapa masalah bisnis ini penting/urgen diselesaikan? Apa dampaknya kalau perusahaan diam saja?"*
2. *"Dataset kalian dari mana, ada berapa baris & kolom, dan apakah masih ada data kotor (`NaN`/duplikat)?"*
3. *"Mana yang jadi variabel fitur ($X$) dan mana target ($Y$)?"*
4. *"Kenapa kalian memilih Regresi (atau Klasifikasi), bukan metode sebaliknya?"*
5. *"Nanti di Modul 6, metrik apa yang kalian pakai untuk membuktikan modelnya bagus?"*

---

## 🛠️ File Pendukung Modul 5

| File | Deskripsi |
| :--- | :--- |
| [`Modul_05_Template_Proposal_dan_Audit_Dataset.ipynb`](./Modul_05_Template_Proposal_dan_Audit_Dataset.ipynb) | Notebook Colab **Audit Kesiapan Dataset Project 1** — cukup masukkan CSV & nama kolom target kelompok Anda, otomatis memeriksa `shape`, `info`, `duplicated`, `isnull`, grafik distribusi target, dan **merekomendasikan jalur Regresi vs Klasifikasi** beserta alasan ilmiahnya! |
| [`simulasi_interaktif.html`](./simulasi_interaktif.html) | **Project 1 Method Advisor & Proposal Readiness Lab** (berbasis browser) — berisi **Wizard Pemilih Metode** + **Checklist Skor Kesiapan 0–100%** + **Generator Draf Bab A (Pendahuluan)** yang bisa langsung disalin! |

---

*Program Studi S1 Bisnis Digital — Fakultas Ekonomi dan Bisnis, Telkom University Surabaya*
