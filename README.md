# 🚗 UTS Applied AI — Prediksi Konsumsi BBM Mobil (Auto MPG)

Repository ini merupakan dokumentasi dan implementasi proyek Ujian Tengah Semester (UTS) mata kuliah **Applied AI**, Soal 9: Konsumsi BBM Mobil menggunakan dataset Auto MPG.

Proyek ini menerapkan pendekatan Machine Learning untuk memprediksi konsumsi bahan bakar mobil berdasarkan karakteristik kendaraan.

## 👥 Identitas Kelompok

| Keterangan | Informasi |
|---|---|
| Kelompok | 9 |
| Anggota 1 | Rahmawati |
| Anggota 2 | Amanda Wijayanti |
| Program Studi | S1 Sistem Informasi |
| Institusi | STMIK Tazkia |
| Mata Kuliah | Applied AI |
| Evaluasi | Ujian Tengah Semester (UTS) |

## 📌 Latar Belakang

Dalam bisnis dealer mobil bekas, informasi konsumsi bahan bakar menjadi salah satu pertimbangan penting bagi calon pembeli.

Namun, tidak semua data kendaraan memiliki informasi konsumsi BBM yang lengkap.

Oleh karena itu, proyek ini bertujuan membangun model Machine Learning yang dapat memperkirakan konsumsi bahan bakar mobil berdasarkan karakteristik kendaraan, sehingga dapat membantu dealer dan calon pembeli membandingkan efisiensi operasional kendaraan.

## 🎯 Tujuan Proyek

1. Melakukan eksplorasi dan analisis dataset Auto MPG.
2. Melakukan preprocessing terhadap data yang memiliki missing values.
3. Menerapkan algoritma regresi untuk memprediksi konsumsi BBM.
4. Membandingkan performa beberapa algoritma Machine Learning.
5. Mengevaluasi model menggunakan MAE dan RMSE.
6. Menguji pengaruh ekstraksi merek mobil (*brand*) terhadap performa prediksi.

## 📂 Dataset

Dataset yang digunakan adalah **Auto MPG Dataset**.

- Sumber: Hugging Face
- URL: https://huggingface.co/datasets/scikit-learn/auto-mpg/resolve/main/auto-mpg.csv
- Jumlah data: 398 baris
- Jumlah kolom: 9
- Target prediksi: `mpg`

### Deskripsi Variabel

| Variabel | Keterangan |
|---|---|
| mpg | Konsumsi bahan bakar (miles per gallon) |
| cylinders | Jumlah silinder |
| displacement | Kapasitas mesin |
| horsepower | Tenaga mesin |
| weight | Berat kendaraan |
| acceleration | Akselerasi |
| model year | Tahun model kendaraan |
| origin | Kode asal kendaraan |
| car name | Nama kendaraan |

## ⚙️ Metodologi

Proyek ini menggunakan beberapa tahapan:

1. **Data Loading**  
   Memuat dataset langsung dari sumber Hugging Face menggunakan Pandas.

2. **Exploratory Data Analysis (EDA)**  
   Melakukan analisis statistik, distribusi data, korelasi, dan visualisasi hubungan antarvariabel.

3. **Data Preprocessing**
   - Mengubah nilai `?` pada kolom `horsepower` menjadi missing value (`NaN`).
   - Menggunakan imputasi median untuk fitur numerik.
   - Memperlakukan `origin` sebagai variabel kategorikal.
   - Menggunakan One-Hot Encoding.
   - Menerapkan Pipeline dan ColumnTransformer untuk menghindari data leakage.

4. **Feature Engineering**  
   Mengekstraksi merek kendaraan dari kolom `car name` sebagai kandidat fitur tambahan. Hasilnya dibandingkan dengan pendekatan tanpa kolom nama kendaraan.

5. **Model Development**  
   Mengembangkan tiga algoritma regresi:
   - Decision Tree Regressor
   - Random Forest Regressor
   - XGBoost Regressor

6. **Model Evaluation**  
   Membandingkan performa model menggunakan:
   - Train/Test Split
   - 5-Fold Cross-Validation
   - Mean Absolute Error (MAE)
   - Root Mean Squared Error (RMSE)

## 🤖 Algoritma Machine Learning

| Algoritma | Fungsi |
|---|---|
| Decision Tree | Mempelajari pola hubungan fitur melalui struktur pohon keputusan |
| Random Forest | Menggabungkan beberapa pohon keputusan untuk menghasilkan prediksi |
| XGBoost | Menggunakan pendekatan gradient boosting untuk meningkatkan performa prediksi |

## 📊 Evaluasi Model

Evaluasi dilakukan menggunakan dua metrik utama:

**1. Mean Absolute Error (MAE)**

Mengukur rata-rata selisih absolut antara nilai aktual dan prediksi.

**2. Root Mean Squared Error (RMSE)**

Mengukur tingkat kesalahan prediksi dengan memberikan penalti lebih besar terhadap kesalahan yang besar.

Semakin kecil nilai MAE dan RMSE, semakin baik performa model dalam melakukan prediksi.

Hasil evaluasi aktual dapat dilihat pada tabel output notebook setelah seluruh proses dijalankan.

## 🛠️ Tools dan Teknologi

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

## ▶️ Cara Menjalankan Notebook

1. Buka file notebook yang tersedia di repository.
2. Pilih **Open in Colab** atau buka melalui Google Colab.
3. Pastikan koneksi internet aktif untuk mengakses dataset.
4. Jalankan seluruh kode menggunakan menu **Runtime → Run all**.
5. Tunggu hingga seluruh tahapan preprocessing, training, dan evaluasi selesai.
6. Amati hasil evaluasi serta visualisasi performa model.

## 📁 Struktur Repository

```text
kelompok9-auto-mpg-applied-ai/
│
├── README.md
│
└── UTS_Applied_AI_Kelompok_9_Auto_MPG.ipynb
```

## 📌 Kesimpulan

Melalui proyek ini, Machine Learning diterapkan untuk memperkirakan konsumsi bahan bakar kendaraan berdasarkan karakteristik mobil.

Perbandingan Decision Tree, Random Forest, dan XGBoost dilakukan untuk mengetahui algoritma yang memberikan performa prediksi terbaik berdasarkan hasil evaluasi.

Proyek ini diharapkan dapat menjadi salah satu pendekatan berbasis data dalam membantu dealer mobil bekas menyediakan informasi estimasi efisiensi bahan bakar bagi calon pembeli.

---

**UTS Applied AI — Kelompok 9**  
Rahmawati & Amanda Wijayanti  
S1 Sistem Informasi — STMIK Tazkia
