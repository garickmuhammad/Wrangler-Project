# Wrangler-Project
Exploratory data analysis, salary inflation adjustment to 2023 values, and regional salary comparison on global data/tech roles using Python and Pandas.

# Data & Tech Salary Analysis (Python & Pandas)

Proyek analisis data eksploratori (EDA) pada dataset gaji global di bidang data dan teknologi menggunakan **Python** dan **Pandas**, mencakup pembersihan data, standarisasi kategori peran dan tingkat pengalaman, penyesuaian nilai gaji terhadap inflasi hingga tahun 2023, serta evaluasi keterbatasan representativitas sampel.

## Isi Proyek
- `data/ds_salaries.csv`: Dataset gaji peran data dan teknologi dari tahun 2019 hingga 2023.
- `notebooks/`: Notebook analisis eksploratori, penyesuaian gaji berdasarkan inflasi, dan analisis kasus.

## Ringkasan Pengerjaan
- **Data Cleaning & Preparation:** Pemeriksaan nilai kosong dan data duplikat, pemetaan singkatan (`experience_level`, `employment_type`, `remote_ratio`), serta pengelompokan `job_title` ke kategori yang lebih terstruktur.
- **Salary Adjustment:** Penyesuaian gaji (`salary_in_usd`) ke nilai ekuivalen 2023 menggunakan skema tingkat inflasi tahunan berdasarkan mata uang/cakupan acuan.
- **Analytical Questions:** Perhitungan median gaji yang disesuaikan per tingkat pengalaman, distribusi jumlah catatan per `company_location`, serta evaluasi kritis terhadap median gaji lokasi Indonesia (`ID`) dan batas keterwakilannya terhadap kondisi pasar kerja aktual.

## Tools & Libraries
- Python
- Pandas, NumPy
- Google Colab

## Cara Menjalankan
1. Buka file notebook di dalam folder `notebooks/` menggunakan **Google Colab** atau Jupyter.
2. Pastikan jalur pembacaan dataset (`data/ds_salaries.csv` atau URL Raw repositori) sesuai dengan lingkungan eksekusi.
3. Jalankan *cell* secara berurutan dari awal hingga akhir.
