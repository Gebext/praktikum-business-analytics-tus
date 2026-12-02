# Panduan Kontribusi Modul Praktikum

Terima kasih telah berkontribusi pada repository modul **Praktikum Business Analytics — Prodi S1 Bisnis Digital, Telkom University Surabaya**.

## Konvensi Penamaan

- Folder modul: `modul/modul-XX-nama-topik/` (gunakan huruf kecil dan tanda hubung `-`).
- File notebook: `modul_XX_nama_topik.ipynb`.
- File dataset: simpan di folder `datasets/` dengan format `.csv` (UTF-8) atau `.xlsx`, lalu dokumentasikan kolomnya pada `datasets/README.md`.

## Langkah Menambahkan atau Memperbarui Modul

1. Buat branch baru dari `main`, misalnya:
   ```bash
   git checkout -b modul/04-kpi-bisnis
   ```
2. Gunakan [`templates/template_modul.md`](./templates/template_modul.md) sebagai acuan penulisan `README.md` modul.
3. Pastikan semua *cell* pada file `.ipynb` dapat berjalan lancar dari awal sampai akhir (*Restart & Run All*) menggunakan dataset yang ada di `datasets/`.
4. Hindari mengunggah data pribadi (*PII*) atau dataset berhak cipta tanpa izin — gunakan dataset publik atau sintetis.
5. Perbarui tabel **Daftar Modul Praktikum** di `README.md` utama jika ada modul baru.
6. Buat Pull Request dengan ringkasan perubahan yang jelas.
