🌸 Level 2 (Intermediate)
📌 Deskripsi Proyek
Proyek ini merupakan bagian dari tugas Level 2 dalam program internship Data Analytics di Codveda Technology. 

# Task 1: Regression Analysis (House Price Prediction)
**Tujuan:** Menerapkan Simple Linear Regression untuk memprediksi nilai numerik.
**Dataset:** `4) house Prediction Data Set.csv` (Boston Housing Data)
## Analisis & Hasil
Model Regresi Linier Sederhana dibangun untuk memprediksi **Median House Price (MEDV)** berdasarkan **Average Number of Rooms (RM)**.
1.  **Preprocessing Khusus:** Dataset dimuat menggunakan `sep='\s+'` dan nama kolom manual (`RM`, `MEDV`) karena format file yang tidak standar.
2.  **Model Fitted:** * $Y = (\text{Slope}) \times X + (\text{Intercept})$
    * $Y = (9.35) * X + (-36.25)
3.  **Metrik Evaluasi:**
    * R-squared:0.3708
    * MSE: 46.16

# Task 2: Time Series Analysis (Stock Price)
**Tujuan:** Menganalisis data deret waktu menggunakan dekomposisi dan moving average.
**Dataset:** `2) Stock Prices Data Set.csv`
## Analisis & Hasil
Analisis dilakukan pada harga penutupan (**Close Price**) saham **AAPL**.
1.  **Time Series Decomposition:** Harga penutupan didekomposisi menjadi **Trend**, **Seasonal**, dan **Residual** untuk mengidentifikasi pola jangka panjang dan fluktuasi periodik. 
2.  **Moving Average:** **90-Day Moving Average** digunakan untuk menghaluskan noise harian, secara jelas menyoroti tren kenaikan/penurunan harga saham dalam jangka menengah.

# Task 3: Clustering Analysis (K-Means)
**Tujuan:** Mengimplementasikan algoritma K-Means dan menentukan jumlah cluster optimal.
**Dataset:** `1) iris.csv`
## Metodologi & Hasil
1.  **Preprocessing:** Semua fitur bunga (sepal length/width, petal length/width) distandarisasi menggunakan `StandardScaler`.
2.  **Optimal K:** **Elbow Method** diterapkan pada inersia untuk menentukan jumlah cluster. Titik siku (elbow) yang jelas terlihat pada **K=3**. 
3.  **Clustering:** K-Means dijalankan dengan $K=3$ untuk mengelompokkan bunga berdasarkan kemiripan fitur. Hasil cluster sangat selaras dengan spesies asli dalam dataset Iris.

🛠️ Tools & Library
Python
Jupyter Notebook
pandas, matplotlib, seaborn
🧑‍💻 Kontributor
Ferdianty M. Panjaitan
Intern – Data Analytics @ Codveda Technology
