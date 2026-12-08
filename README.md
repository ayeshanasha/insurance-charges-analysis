Insurance Medical Cost Analysis

Analisis biaya medis nasabah asuransi kesehatan menggunakan Python, SQL (DuckDB), dan Power BI untuk mengidentifikasi karakteristik nasabah yang berhubungan dengan biaya medis tinggi.

Dashboard Overview

Business Problem
Karakteristik nasabah apa saja yang berhubungan dengan biaya medis yang tinggi, dan segmen mana yang menyumbang porsi biaya terbesar?

Dataset
Sumber: Medical Cost Personal Datasets – Kaggle
1.338 baris, 7 kolom: age, sex, bmi, children, smoker, region, charges
charges = biaya medis individu yang ditagihkan ke asuransi (USD), bukan premi


Tahap	dan Tools
Data cleaning & EDA	Python (Pandas, Matplotlib, Seaborn), Google Colab
Analisis SQL	DuckDB
Dashboard	Power BI (Power Query, DAX)
Workflow
Data Cleaning – 0 missing value, 1 baris duplikat dihapus (1.338 → 1.337). 139 outlier biaya (metode IQR) dipertahankan karena 136 di antaranya perokok, sehingga mencerminkan pola nyata, bukan kesalahan data.
EDA – distribusi, korelasi Spearman, dan perbandingan antar segmen.
SQL Analysis – validasi data, profiling, konsentrasi biaya (CTE + window function), segmentasi usia dan BMI (CASE WHEN).
Dashboard – 3 halaman: Overview, Risk Segments, Insights.

Key Findings
Perokok hanya 20,5% nasabah, tetapi menyumbang 49,5% total biaya. Median biaya perokok (34.456) sekitar 4,7× non-perokok (7.346).
Biaya sangat terkonsentrasi: 10% nasabah termahal menyumbang 32,0% total biaya, dan 97,8% di antaranya perokok.
Interaksi BMI × merokok: rata-rata biaya perokok Obese (41.558) sekitar 2,1× perokok BMI Normal (19.942), sedangkan pada non-perokok hanya sekitar 1,15×.
Usia: median biaya naik dari 3.220 (18–29) menjadi 12.630 (50–64).
Region dan jenis kelamin: perbedaannya kecil dan berkaitan dengan proporsi perokok.


Business Recommendations
Program berhenti merokok dan wellness dengan prioritas perokok ber-BMI ≥ 30.
Status merokok dan BMI sebagai variabel segmentasi risiko untuk masukan tim underwriting.
Pemantauan 10% nasabah dengan biaya tertinggi, misalnya melalui program manajemen penyakit kronis.

Limitations
Analisis menunjukkan hubungan, bukan sebab-akibat.
Dataset tidak memuat data premi, klaim, maupun waktu.
Data berasal dari konteks Amerika Serikat.
Beberapa segmen berukuran kecil (misalnya perokok Underweight: 5 orang).

Repository Structure
notebooks/   → notebook cleaning, EDA, dan SQL
dashboard/   → file Power BI (.pbix)
images/      → screenshot dashboard

How to Reproduce
Unduh insurance.csv dari link Kaggle di atas.
Buka notebooks/insurance_data_analysis.ipynb di Google Colab, upload insurance.csv, lalu jalankan Runtime → Run all.
Buka dashboard/insurance_dashboard.pbix di Power BI Desktop.

Author
Ayesha Nasha
