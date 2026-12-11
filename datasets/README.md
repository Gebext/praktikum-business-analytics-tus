# Katalog Dataset Praktikum

Folder ini berisi dataset sintetis dan/atau dataset terbuka yang digunakan di seluruh modul **Praktikum Business Analytics**.

## 1. `sample_ecommerce_sales.csv`

Dataset transaksi penjualan sintetis sebuah toko ritel *e-commerce* digital di Indonesia (periode Januari–Juni 2026) yang dirancang khusus untuk latihan **Data Wrangling**, **EDA**, **Visualisasi**, dan **KPI Bisnis**.

> **Catatan:** Dataset ini sengaja mengandung beberapa nilai kosong (*missing values*) pada kolom `kota` dan `rating_pelanggan` untuk melatih teknik *data cleaning* pada Modul 02.

### Kamus Data (*Data Dictionary*)

| Kolom | Tipe Data | Deskripsi |
| :--- | :--- | :--- |
| `order_id` | `string` | ID unik setiap transaksi (contoh: `ORD-2026-0001`) |
| `tanggal` | `date` (`YYYY-MM-DD`) | Tanggal terjadinya transaksi |
| `customer_id` | `string` | ID unik pelanggan (`CUST-001` s.d. `CUST-020`) |
| `kota` | `string` | Kota asal pelanggan (Surabaya, Sidoarjo, Malang, Jakarta, Bandung, Semarang) |
| `kategori` | `string` | Kategori produk (`Elektronik`, `Fashion`, `Skincare`, `F&B`, `Aksesoris`) |
| `produk` | `string` | Nama produk yang dibeli |
| `jumlah` | `integer` | Jumlah unit barang yang dibeli |
| `harga_satuan` | `integer` | Harga per unit dalam Rupiah (IDR) |
| `diskon_persen` | `integer` | Persentase diskon transaksi (0–25%) |
| `metode_bayar` | `string` | Metode pembayaran (`QRIS`, `E-Wallet`, `Virtual Account`, `COD`) |
| `kanal_penjualan` | `string` | Kanal transaksi (`Aplikasi`, `Website`, `Marketplace`) |
| `rating_pelanggan` | `float` | Rating kepuasan pelanggan (skala 1.0–5.0; bisa kosong) |

---

## 2. `data_penjualan.csv`

Dataset *time series* bulanan (72 bulan, Januari 2018 – Desember 2023) yang digunakan pada **Modul 10 — Time Series Forecasting: Exponential Smoothing** (tersedia juga langsung di [`modul/modul-10/data_penjualan.csv`](../modul/modul-10/data_penjualan.csv)). Dataset ini memiliki pola **Trend naik** dan **Seasonality Multiplicative** dengan siklus tahunan (`period = 12`).

| Kolom | Tipe Data | Deskripsi |
| :--- | :--- | :--- |
| `Date` | `date` (`YYYY-MM-DD`) | Tanggal awal bulan (frekuensi bulanan `MS`) |
| `Penjualan` | `float` | Nilai penjualan bulanan (`85.16` s.d. `281.37`) |

---

## 3. `data_praktikum_modul1.csv`

Dataset transaksi penjualan bahan kemasan & percetakan (1.076 baris, periode `05/08/2022` – `15/11/2023`, pemisah titik koma `sep=';'`) yang digunakan pada **Modul 1 — Data Exploration** (tersedia juga langsung di [`modul/modul-01/data_praktikum.csv`](../modul/modul-01/data_praktikum.csv)).

| Kolom | Tipe Data | Deskripsi |
| :--- | :--- | :--- |
| `Tanggal` | `string` (`DD/MM/YYYY`) | Tanggal transaksi penjualan |
| `Jenis Produk` | `string` | Nama/kode jenis kertas kemasan (94 variasi, mis. `Dupleks310`, `Ivory230`, `CraftLaminasi290`) |
| `Jumlah Order` | `integer` | Jumlah unit/lembar yang dipesan (`5` s.d. `40.000`) |
| `Harga` | `integer` | Harga satuan per unit dalam Rupiah (`Rp 100` s.d. `Rp 99.970`) |
| `Total` | `integer` | Total nilai transaksi dalam Rupiah (`Jumlah Order × Harga`) |

---

## 4. `dataset_regresi_kotor.csv`

Dataset kotor karyawan/regresi (127 baris mentah, 7 kolom, pemisah titik koma `sep=';'`) yang digunakan pada **Modul 2 — Data Preparation & Data Cleaning** (tersedia juga langsung di [`modul/modul-02/dataset_regresi_kotor.csv`](../modul/modul-02/dataset_regresi_kotor.csv)). Sengaja dirancang mengandung 7 jenis *dirty data* (duplikat, `NaN`, *whitespace*, inkonsistensi kapitalisasi & kode gender, teks nyasar `"sepuluh"`/`"delapan juta"`, serta nilai mustahil `Usia = 200` dan `-5`).

| Kolom | Kondisi Kotor Awal | Target Setelah Cleaning |
| :--- | :--- | :--- |
| `Nama` | 3 kosong + spasi ekstra | `dropna(subset=['Nama'])` + `.str.strip()` |
| `Asal` | 17 variasi spasi/kapital + 6 kosong | 6 kota Jawa Timur baku + `"Tidak Diketahui"` |
| `Divisi` | 7 kosong (`NaN`) | Diisi `0` (`fillna(0)`) |
| `Usia` | Nilai mustahil (`200`, `-5`) + 9 kosong | Dikoreksi (`20`, `25`) + imputasi *mean* dibulatkan |
| `LamaKerja` | Teks `"sepuluh"`, `"lima tahun"` + 9 kosong | Konversi `to_numeric(errors='coerce')` + imputasi `min` |
| `Gaji` | Teks `"delapan juta"`, `"tidak tahu"` + 7 kosong | Konversi `to_numeric(errors='coerce')` + imputasi `min` |
| `gender` | 15 variasi (`f`/`F`/`FEMALE`/`m`/`unknown`, dll.) + 33 kosong | 3 kategori baku: `Female`, `Male`, `Unknown` |
