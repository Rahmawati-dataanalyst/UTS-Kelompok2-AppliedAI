\# Hotel Booking Cancellation Prediction



\## UTS Applied Artificial Intelligence – Kelompok 1



\### 1. Deskripsi Proyek



Proyek ini bertujuan untuk menganalisis data pemesanan hotel dan memprediksi kemungkinan pembatalan reservasi (\*booking cancellation\*) menggunakan Machine Learning.



Dataset yang digunakan adalah Hotel Booking Demand Dataset yang mencakup informasi pemesanan pada City Hotel dan Resort Hotel.



\### 2. Tujuan Proyek



\- Melakukan eksplorasi dan analisis data pemesanan hotel.

\- Melakukan preprocessing dan pembersihan data.

\- Membangun model untuk memprediksi pembatalan reservasi.

\- Membandingkan performa beberapa algoritma klasifikasi.

\- Melakukan segmentasi pemesanan hotel menggunakan K-Means Clustering.



\### 3. Dataset



\*\*Hotel Booking Demand Dataset\*\*



Sumber dataset:  

https://github.com/rfordatascience/tidytuesday/blob/master/data/2020/2020-02-11/hotels.csv



Dataset awal terdiri dari \*\*119.390 baris dan 32 kolom\*\* dengan informasi mengenai jenis hotel, waktu tunggu pemesanan, jumlah tamu, lama menginap, harga kamar, dan status pembatalan.



\### 4. Tahapan Analisis



\*\*A. Data Preprocessing\*\*



Tahapan pembersihan data meliputi:

\- Menghapus data duplikat sebanyak 31.994 baris.

\- Menangani missing values pada kolom children, country, agent, dan company.

\- Membuat fitur tambahan `has\_company`.

\- Menghapus data dengan jumlah tamu tidak valid dan ADR negatif.

\- Menghapus kolom yang berpotensi menyebabkan data leakage.

\- Membuat fitur `total\_nights`.



Hasil preprocessing:

\- Jumlah data akhir: \*\*87.229 baris\*\*

\- Jumlah kolom: \*\*31\*\*

\- Missing values: \*\*0\*\*



\*\*B. Exploratory Data Analysis (EDA)\*\*



Analisis eksplorasi dilakukan untuk mengetahui pola pembatalan pemesanan hotel, meliputi:

\- Distribusi status pembatalan.

\- Persentase pembatalan berdasarkan jenis hotel.

\- Hubungan lead time dengan status pembatalan.

\- Persentase pembatalan berdasarkan jenis deposit.



\*\*Hasil EDA:\*\*

\- Pemesanan tidak dibatalkan: 75.166.

\- Pemesanan dibatalkan: 44.224.

\- Cancellation rate City Hotel: \*\*30,10%\*\*.

\- Cancellation rate Resort Hotel: \*\*23,48%\*\*.

\- Pemesanan yang dibatalkan cenderung memiliki lead time lebih tinggi.

\- Deposit Non Refund memiliki tingkat pembatalan paling tinggi dibandingkan jenis deposit lainnya.



\*\*C. Classification\*\*



Dua algoritma Machine Learning yang digunakan:

\- Logistic Regression

\- Random Forest Classifier



Evaluasi model menggunakan Accuracy, Precision, Recall, F1-Score, dan ROC-AUC.



\*\*D. Clustering\*\*



Menggunakan algoritma K-Means Clustering dengan fitur:

\- Lead Time

\- ADR

\- Total Nights



Penentuan jumlah cluster menggunakan Elbow Method, sedangkan evaluasi hasil clustering menggunakan Silhouette Score.



\### 5. Hasil dan Evaluasi



\*\*A. Perbandingan Hasil Klasifikasi\*\*



| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |

|---|---:|---:|---:|---:|---:|

| Logistic Regression | 0.7782 | 0.5655 | 0.8392 | 0.6757 | 0.8696 |

| Random Forest | 0.7804 | 0.5670 | 0.8553 | 0.6819 | 0.8882 |



Berdasarkan hasil evaluasi, Random Forest menjadi model terbaik dengan:

\- Accuracy: 0.7804

\- Precision: 0.5670

\- Recall: 0.8553

\- F1-Score: 0.6819

\- ROC-AUC: 0.8882



Random Forest memiliki performa lebih baik dibandingkan Logistic Regression berdasarkan seluruh metrik evaluasi yang digunakan.



\*\*B. Confusion Matrix Random Forest\*\*



| | Prediksi Tidak Batal | Prediksi Batal |

|---|---:|---:|

| Aktual Tidak Batal | 9.507 | 3.137 |

| Aktual Batal | 695 | 4.107 |



Model berhasil mengidentifikasi 4.107 pemesanan yang benar-benar dibatalkan dan 9.507 pemesanan yang tidak dibatalkan.



\*\*C. Hasil K-Means Clustering\*\*



Hasil clustering menghasilkan 3 kelompok dengan Silhouette Score sebesar \*\*0.3113\*\*.



| Cluster | Jumlah Pemesanan | Rata-rata Lead Time | Rata-rata ADR | Rata-rata Malam | Tingkat Pembatalan |

|---|---:|---:|---:|---:|---:|

| 0 | 22.033 | 55.71 | 171.19 | 3.38 | 33.11% |

| 1 | 43.547 | 35.60 | 77.99 | 2.59 | 20.42% |

| 2 | 21.649 | 193.91 | 98.09 | 5.96 | 36.13% |



\*\*Interpretasi Cluster:\*\*



\- \*\*Cluster 0:\*\* Pemesanan dengan rata-rata harga kamar tertinggi dan tingkat pembatalan sebesar 33,11%.

\- \*\*Cluster 1:\*\* Pemesanan dengan lead time dan harga kamar relatif rendah, serta memiliki tingkat pembatalan paling rendah sebesar 20,42%.

\- \*\*Cluster 2:\*\* Pemesanan dengan lead time dan lama menginap paling tinggi, serta memiliki tingkat pembatalan tertinggi sebesar 36,13%.



\### 6. Kesimpulan



Berdasarkan hasil analisis, Random Forest memperoleh performa terbaik dibandingkan Logistic Regression dengan nilai Accuracy sebesar 78,04% dan ROC-AUC sebesar 0,8882.



Hasil K-Means Clustering membagi data pemesanan menjadi 3 kelompok dengan karakteristik berbeda. Cluster 2 memiliki tingkat pembatalan tertinggi, sedangkan Cluster 1 memiliki tingkat pembatalan terendah.



Hasil analisis ini dapat memberikan gambaran mengenai pola pemesanan dan karakteristik reservasi yang berkaitan dengan pembatalan hotel.



7\. Tools dan Libraries



\- Python

\- Google Colab

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Scikit-learn



\# 8. Cara Menjalankan



1\. Buka file notebook menggunakan Google Colab.

2\. Jalankan setiap cell secara berurutan.

3\. Dataset dimuat langsung melalui URL GitHub.

4\. Jalankan seluruh tahapan preprocessing, EDA, klasifikasi, evaluasi model, dan clustering.



\---



\*\*Kelompok 1 – UTS Applied Artificial Intelligence\*\*

