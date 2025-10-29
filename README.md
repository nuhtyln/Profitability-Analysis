# Analisis Data Mengoptimalkan Profitabilitas Transaksi Ritel (Superstore)

Dokumen analisis ini berisi kajian komprehensif terhadap dataset Superstore. Yang bertujuan untuk:
1.  Mengidentifikasi variabel-variabel kunci yang paling berpengaruh terhadap profitabilitas transaksi.
2.  Menyediakan wawasan berbasis data untuk mengoptimalkan margin keuntungan di berbagai segmen bisnis dan wilayah.

---

## Isi Utama dan Metodologi

File **`Analisis Data Mengoptimalkan Profitabilitas Transaksi Ritel (Superstore).ipynb)`** memuat seluruh alur kerja analisis (pipeline) yang terstruktur:

### 1. Data Loading & Persiapan Awal
* **Library:** Menggunakan `pandas`, `numpy`, `statsmodels`, `matplotlib`, dan `seaborn`.
* **Inspeksi:** Data dimuat (`Superstore.csv`) dan diperiksa untuk memastikan kualitas data (tidak ada *missing values*). Dataset terdiri dari **51.290 baris** dan **26 kolom**.

### 2. Analisis Korelasi (Pearson)
Bagian ini menguji hubungan linear antar variabel kuantitatif utama: `Profit`, `Sales`, `Quantity`, dan `Discount`.

| Hubungan | Koefisien Korelasi | Implikasi Analisis |
| :--- | :--- | :--- |
| **Profit vs. Sales** | Positif Kuat ($\approx 0.485$) | Menunjukkan bahwa peningkatan penjualan adalah pendorong keuntungan utama. |
| **Profit vs. Discount** | **Negatif** ($\approx -0.316$) | Menyoroti potensi erosi profit. Semakin tinggi diskon, semakin besar tekanan pada margin keuntungan. |

### 3. Metrik Kinerja (KPI)
Sebuah metrik kunci baru, **`Profit_Margin`**, dibuat untuk mengukur efisiensi keuntungan per penjualan:
```python
Profit_Margin = (Profit / Sales) * 100