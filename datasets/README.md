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

## 2. `penjualan_bulanan_ecommerce.csv`

Dataset *time series* bulanan (36 bulan, Januari 2024 – Desember 2026) yang dirancang khusus untuk **Modul 10 — Time Series Forecasting (Exponential Smoothing)**. Dataset ini memiliki komponen **Level**, **Trend naik**, **Seasonality** (lonjakan periode Ramadan/Lebaran dan promo **tanggal kembar 11.11 & 12.12**), serta **Noise** realistis.

| Kolom | Tipe Data | Deskripsi |
| :--- | :--- | :--- |
| `tanggal` | `date` (`YYYY-MM-DD`) | Tanggal awal bulan (frekuensi bulanan `MS`) |
| `bulan` | `string` (`YYYY-MM`) | Label periode bulan |
| `penjualan_juta` | `float` | Total penjualan bulanan dalam satuan **Rp Juta** |
| `jumlah_transaksi` | `integer` | Estimasi jumlah transaksi/pesanan pada bulan tersebut |
| `promo_tanggal_kembar_besar` | `string` | Penanda bulan puncak promo tanggal kembar 11.11 / 12.12 (`Ya` / `Tidak`) |
