# Perhitungan SVR untuk Prediksi Occupancy Rate

Proyek ini berisi notebook Python untuk melakukan prediksi `occupancy_rate` menggunakan Support Vector Regression (SVR). Notebook mendukung penggantian dataset secara fleksibel melalui blok konfigurasi sederhana.

## Ringkasan Fungsi
- Memuat dataset Excel dari folder `dataset/`.
- Melakukan pra‑proses data: konversi tanggal, pengurutan, one‑hot encoding kategori, imputasi missing value, dan scaling fitur.
- Membagi data menjadi train dan test berdasarkan tahun atau proporsi index.
- Melatih model SVR dan menghitung metrik akurasi (MAPE).
- Menampilkan grafik perbandingan aktual vs prediksi.
- Menyimpan hasil prediksi ke folder `output/`.

Notebook utama: [perhitungan-svr.ipynb]

## Dependensi
- Python 3.11+
- pandas
- numpy
- scikit-learn
- matplotlib
- openpyxl

Instalasi cepat:

```bash
pip install pandas numpy scikit-learn matplotlib openpyxl
```

## Struktur Folder
- `dataset/` berisi file Excel sumber data
- `output/` berisi file hasil prediksi yang diekspor
- `perhitungan-svr.ipynb` notebook utama

## Konfigurasi Penggunaan
Di awal proses pembacaan data, notebook menyediakan variabel konfigurasi berikut:

```python
DATA_FILE = "dataset/dataset_bali_2017_2025.xlsx"
SHEET_NAME = "Sheet1"
DATE_COL = "date_time"
TARGET_COL = "occupancy_rate"
CATEGORY_COLS = ["season"]
DROP_EXTRA_COLS = ["nama_hotel", "prediksi_svr"]
SPLIT_BY_YEAR = True
TRAIN_YEAR_MAX = 2024
TEST_YEAR_MIN = 2025 
TRAIN_RATIO = 0.8
```

- DATA_FILE: path file Excel di folder `dataset/`
- SHEET_NAME: nama sheet yang dibaca
- DATE_COL: nama kolom tanggal
- TARGET_COL: nama kolom target yang diprediksi
- CATEGORY_COLS: daftar kolom kategori untuk one‑hot encoding (boleh kosong)
- DROP_EXTRA_COLS: kolom non‑fitur yang dihapus dari fitur X
- SPLIT_BY_YEAR: `True` untuk split berdasarkan tahun, `False` untuk split berdasarkan proporsi index
- TRAIN_YEAR_MAX / TEST_YEAR_MIN: batas pemisahan tahun jika `SPLIT_BY_YEAR=True`
- TRAIN_RATIO: rasio train jika `SPLIT_BY_YEAR=False`

## Format Dataset yang Disarankan
Minimal memiliki kolom:
- Tanggal: sesuai `DATE_COL` (format yang dapat dibaca `pd.to_datetime`)
- Target: sesuai `TARGET_COL` (tipe numerik)
- Satu atau lebih kolom fitur numerik lain (misal `lead_time`, `rooms_available`, dsb.)
- Kolom kategori (opsional) yang akan di‑one‑hot sesuai `CATEGORY_COLS`

Jika nama kolom berbeda dari default, sesuaikan variabel konfigurasi di atas. Notebook akan secara otomatis:
- Mengurutkan data berdasarkan `DATE_COL`
- Melakukan one‑hot hanya pada kolom yang benar‑benar ada
- Mengabaikan kolom yang tidak ditemukan saat drop (`errors="ignore"`)

## Alur Eksekusi Utama
1. Memuat data Excel dan menyiapkan kolom `year` dari `DATE_COL`
2. Mengurutkan data, melakukan one‑hot kategori
3. Membagi data menjadi train/test (berdasarkan tahun atau rasio)
4. Imputasi missing value dengan mean dan scaling fitur menggunakan MinMaxScaler
5. Melatih model SVR (kernel RBF, `C=1000`, `epsilon=0.001`)
6. Menghitung MAPE dan menampilkan grafik aktual vs prediksi
7. Mengekspor hasil ke `output/hasil_prediksi_svr.xlsx`

## Menjalankan Notebook
- Lokal: buka `perhitungan-svr.ipynb` di Jupyter Lab/Notebook, jalankan cell berurutan
- Google Colab: unggah folder proyek, jalankan dari atas ke bawah, pastikan `DATA_FILE` menunjuk ke file di `/content/dataset/...`

## Output
- File Excel hasil: `output/hasil_prediksi_svr.xlsx`
  - Berisi seluruh kolom test ditambah kolom `prediksi_svr`
- Grafik perbandingan aktual vs prediksi pada data test
- Log MAPE di output sel

## Catatan
- Pastikan paket `openpyxl` terpasang untuk membaca/menulis Excel `.xlsx`
- Jika dataset tidak memiliki kolom tahun atau Anda tidak ingin split berdasarkan tahun, set `SPLIT_BY_YEAR=False` dan atur `TRAIN_RATIO`

