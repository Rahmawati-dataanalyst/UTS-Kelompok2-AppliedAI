# 🤖 UTS Applied AI — Prediksi Pembatalan Booking Hotel & Konsumsi BBM Mobil

Repository ini merupakan dokumentasi dan implementasi proyek **Ujian Tengah Semester (UTS)** mata kuliah **Applied AI** yang mencakup dua studi kasus Machine Learning:
1. **Soal 1 (Kelompok 2):** Prediksi Pembatalan Booking Hotel & Segmentasi Tamu (`hotels.csv`)
2. **Soal 9 (Kelompok 2):** Prediksi Konsumsi BBM Mobil (`Auto MPG`)

---

## 👥 Identitas Kelompok

| Kelompok | Soal / Proyek | Anggota | Program Studi | Institusi |
| :--- | :--- | :--- | :--- | :--- |
| **Kelompok 2** | Soal 1 — Pembatalan Booking Hotel | • Rizka Sugiarto<br>• Nabila Nurul Hag | S1 Sistem Informasi | STMIK Tazkia |
| **Kelompok 2** | Soal 9 — Konsumsi BBM Mobil (Auto MPG) | • Rahmawati<br>• Amanda Wijayanti | S1 Sistem Informasi | STMIK Tazkia |

**Mata Kuliah:** Applied AI  
**Evaluasi:** Ujian Tengah Semester (UTS)

---

## 🏨 Proyek 1: Prediksi Pembatalan Booking Hotel (Soal 1)

### 📌 Latar Belakang & Kasus Bisnis
Sebuah grup hotel sering mengalami kerugian finansial karena kamar yang sudah dipesan ternyata dibatalkan mendekati hari kedatangan. Manajemen membutuhkan sistem berbasis data untuk mengetahui pemesanan (*booking*) mana yang berisiko batal, sehingga tim reservasi dapat mengambil langkah preventif seperti meminta deposit atau melakukan konfirmasi ulang lebih awal.

### 🎯 Tujuan Proyek
* Melakukan eksplorasi dan pembersihan data (`hotels.csv`) dari berbagai anomali dan *missing value*.
* Mengidentifikasi serta mencegah *data leakage* pada pemilihan fitur.
* Membangun model klasifikasi untuk memprediksi risiko pembatalan booking (`is_canceled`).
* Melakukan segmentasi tamu menggunakan algoritma **K-Means Clustering** berdasarkan perilaku pemesanan.

### 📂 Dataset
* **Nama Dataset:** Hotel Booking Demand (`hotels.csv`)
* **Sumber:** TidyTuesday (GitHub)
* **Target Prediksi:** `is_canceled` (`1` = batal, `0` = tidak batal), dengan proporsi sekitar **37%** booking dibatalkan.

### 🧹 Temuan & Penanganan Data Wajib
Dalam tahap *data preprocessing*, terdapat beberapa isu utama yang wajib ditemukan, diinvestigasi, dan ditangani:

1. **Missing Value:**  
   Terdapat nilai kosong pada kolom `children`, `country`, `agent`, dan `company`. Khusus kolom `company` yang hampir seluruhnya kosong, dilakukan keputusan apakah kolom tersebut dibuang (*drop*) atau diubah menjadi fitur biner/penanda (memiliki *company* atau tidak).
2. **Duplikasi Data:**  
   Ditemukan puluhan ribu baris yang identik. Dilakukan investigasi terlebih dahulu untuk memastikan apakah baris tersebut benar-benar data duplikat akibat kesalahan pencatatan atau transaksi serupa yang valid, lalu dijelaskan keputusan penanganannya.
3. **Pencegahan Data Leakage (`reservation_status` & `reservation_status_date`):**  
   Kedua kolom ini **tidak boleh digunakan sebagai fitur** karena nilainya baru diketahui setelah status akhir pemesanan terjadi (membocorkan informasi target `is_canceled`). Menggunakannya akan membuat performa model terlihat terlalu tinggi secara tidak realistis (*data leakage*) dan tidak dapat dipakai untuk memprediksi booking baru.
4. **Data Tidak Masuk Akal (Anomali):**  
   Menangani baris yang tidak logis secara bisnis, seperti total jumlah tamu **0** (`adults + children + babies = 0`) atau harga kamar harian (`adr` / *Average Daily Rate*) bernilai **negatif**.

### 🔍 Segmentasi Tamu (K-Means Clustering)
Selain prediksi klasifikasi, proyek ini juga menerapkan **K-Means** untuk mengelompokkan segmen tamu berdasarkan tiga fitur utama:
* `lead_time` (jarak waktu antara tanggal booking dan tanggal kedatangan)
* `adr` (rata-rata harga kamar per malam)
* `total_malam_menginap` (gabungan malam *weekend* dan *weekday*)

---

## 🚗 Proyek 2: Prediksi Konsumsi BBM Mobil — Auto MPG (Soal 9)

### 📌 Latar Belakang
Dalam bisnis dealer mobil bekas, informasi konsumsi bahan bakar menjadi salah satu pertimbangan penting bagi calon pembeli. Namun, tidak semua data kendaraan memiliki informasi konsumsi BBM yang lengkap. Oleh karena itu, proyek ini bertujuan membangun model Machine Learning yang dapat memperkirakan konsumsi bahan bakar mobil berdasarkan karakteristik kendaraan, sehingga dapat membantu dealer dan calon pembeli membandingkan efisiensi operasional kendaraan.

### 🎯 Tujuan Proyek
* Melakukan eksplorasi dan analisis dataset Auto MPG.
* Melakukan preprocessing terhadap data yang memiliki *missing values*.
* Menerapkan algoritma regresi untuk memprediksi konsumsi BBM.
* Membandingkan performa beberapa algoritma Machine Learning.
* Mengevaluasi model menggunakan **MAE** dan **RMSE**.
* Menguji pengaruh ekstraksi merek mobil (`brand`) terhadap performa prediksi.

### 📂 Dataset
* **Nama Dataset:** Auto MPG Dataset
* **Sumber:** Hugging Face
* **URL:** `https://huggingface.co/datasets/scikit-learn/auto-mpg/resolve/main/auto-mpg.csv`
* **Jumlah Data:** 398 baris | **Jumlah Kolom:** 9
* **Target Prediksi:** `mpg`

| Variabel | Keterangan |
| :--- | :--- |
| `mpg` | Konsumsi bahan bakar (*miles per gallon*) |
| `cylinders` | Jumlah silinder |
| `displacement` | Kapasitas mesin |
| `horsepower` | Tenaga mesin |
| `weight` | Berat kendaraan |
| `acceleration` | Akselerasi |
| `model year` | Tahun model kendaraan |
| `origin` | Kode asal kendaraan |
| `car name` | Nama kendaraan |

### ⚙️ Metodologi
1. **Data Loading:** Memuat dataset langsung dari sumber Hugging Face menggunakan Pandas.
2. **Exploratory Data Analysis (EDA):** Melakukan analisis statistik, distribusi data, korelasi, dan visualisasi hubungan antarvariabel.
3. **Data Preprocessing:**
   * Mengubah nilai `?` pada kolom `horsepower` menjadi *missing value* (`NaN`).
   * Menggunakan imputasi median untuk fitur numerik.
   * Memperlakukan `origin` sebagai variabel kategorikal dengan **One-Hot Encoding**.
   * Menerapkan `Pipeline` dan `ColumnTransformer` untuk menghindari *data leakage*.
4. **Feature Engineering:** Mengekstraksi merek kendaraan dari kolom `car name` sebagai kandidat fitur tambahan dan membandingkannya dengan pendekatan tanpa kolom nama kendaraan.
5. **Model Development & Evaluation:** Mengembangkan tiga algoritma regresi (**Decision Tree**, **Random Forest**, dan **XGBoost**) dan mengevaluasinya menggunakan *Train/Test Split*, **5-Fold Cross-Validation**, serta metrik **MAE** dan **RMSE**.

### 🤖 Algoritma Machine Learning (Auto MPG)

| Algoritma | Fungsi |
| :--- | :--- |
| **Decision Tree Regressor** | Mempelajari pola hubungan fitur melalui struktur pohon keputusan |
| **Random Forest Regressor** | Menggabungkan beberapa pohon keputusan untuk menghasilkan prediksi |
| **XGBoost Regressor** | Menggunakan pendekatan *gradient boosting* untuk meningkatkan performa prediksi |

### 📊 Evaluasi Model (Auto MPG)
* **Mean Absolute Error (MAE):** Mengukur rata-rata selisih absolut antara nilai aktual dan prediksi.
* **Root Mean Squared Error (RMSE):** Mengukur tingkat kesalahan prediksi dengan memberikan penalti lebih besar terhadap kesalahan yang besar.

Semakin kecil nilai **MAE** dan **RMSE**, semakin baik performa model. Hasil evaluasi aktual dapat dilihat pada tabel output notebook setelah seluruh proses dijalankan.

---

## 🛠️ Tools dan Teknologi
* Python
* Google Colab
* Pandas & NumPy
* Matplotlib & Seaborn
* Scikit-learn
* XGBoost

---

## ▶️ Cara Menjalankan Notebook
1. Buka file notebook yang ingin dijalankan di repository ini.
2. Pilih **Open in Colab** atau unggah/buka melalui Google Colab.
3. Pastikan koneksi internet aktif untuk mengakses dataset.
4. Jalankan seluruh kode melalui menu **Runtime → Run all**.
5. Tunggu hingga seluruh tahapan preprocessing, training, clustering/evaluasi selesai, lalu amati hasil serta visualisasi performa model.

---

## 📁 Struktur Repository

```text
uts-applied-ai-kelompok-1-dan-9/
│
├── README.md
├── UTS_Applied_AI_Kelompok_1_Hotel_Booking_Cancellation_Prediction.ipynb
└── UTS_Applied_AI_Kelompok_9_Auto_MPG.ipynb
```
