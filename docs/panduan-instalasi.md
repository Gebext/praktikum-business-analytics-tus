# Panduan Instalasi Lingkungan Praktikum

Panduan ini membantu mahasiswa menyiapkan Python dan Jupyter Notebook untuk mengikuti **Praktikum Business Analytics**.

---

## Opsi A: Google Colab (Paling Praktis, Tanpa Instalasi)

Jika spesifikasi laptop terbatas atau ingin langsung mencoba modul:
1. Pastikan Anda memiliki akun Google (disarankan akun kampus Telkom University).
2. Buka [https://colab.research.google.com](https://colab.research.google.com).
3. Klik **File → Open notebook → GitHub**, lalu tempelkan URL repository ini.
4. Untuk membaca dataset dari repository saat di Colab, Anda dapat memuat URL *raw* GitHub dari file CSV di folder `datasets/`.

---

## Opsi B: Instalasi Lokal (Python + VS Code)

### 1. Install Python 3.10+
- Unduh installer dari [https://www.python.org/downloads/](https://www.python.org/downloads/).
- Saat instalasi di Windows, **centang opsi `Add python.exe to PATH`**.
- Cek instalasi di terminal / PowerShell:
  ```bash
  python --version
  ```

### 2. Install VS Code & Ekstensi
- Unduh [Visual Studio Code](https://code.visualstudio.com/).
- Pasang ekstensi berikut dari Marketplace VS Code:
  - **Python** (Microsoft)
  - **Jupyter** (Microsoft)

### 3. Siapkan Repository & Virtual Environment
```bash
git clone https://github.com/Gebext/praktikum-business-analytics-tus.git
cd praktikum-business-analytics-tus

# Buat virtual environment
python -m venv .venv

# Aktifkan virtual environment (Windows PowerShell)
.venv\Scripts\Activate.ps1

# Aktifkan virtual environment (macOS / Linux)
source .venv/bin/activate

# Install seluruh library praktikum
pip install -r requirements.txt
```

### 4. Membuka Notebook
- Buka folder proyek di VS Code (`code .`), buka file `.ipynb` pada folder `modul/`, lalu pilih kernel Python dari `.venv` di pojok kanan atas.
- Atau jalankan langsung lewat browser dengan:
  ```bash
  jupyter notebook
  ```

---

## Troubleshooting Umum

| Masalah | Solusi |
| :--- | :--- |
| `ExecutionPolicy` error saat menjalankan `Activate.ps1` di Windows | Jalankan `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser` di PowerShell |
| `ModuleNotFoundError: No module named 'pandas'` | Pastikan virtual environment `.venv` sudah aktif / dipilih sebagai kernel Jupyter |
| `FileNotFoundError` saat membaca CSV | Pastikan *working directory* sesuai lokasi notebook, atau gunakan path relatif `../../datasets/sample_ecommerce_sales.csv` |
