# Klasifikasi Buah Jeruk dan Anggur (Oranges vs Grapefruit)

Repositori ini berisi implementasi perbandingan tiga algoritma Machine Learning (Decision Tree, Naive Bayes, dan Support Vector Machine) untuk mengklasifikasikan jenis buah berdasarkan fitur fisiknya. Metodologi yang digunakan mengacu pada kerangka kerja CRISP-DM (Cross-Industry Standard Process for Data Mining).

## 1. Data Understanding

Dataset yang digunakan berasal dari Kaggle: [Oranges vs. Grapefruit](https://www.kaggle.com/datasets/joshmcadams/oranges-vs-grapefruit).
Dataset ini berisi 10.000 data buah (5.000 jeruk dan 5.000 anggur) dengan fitur-fitur numerik yang mencakup:

- `diameter`: Diameter buah.
- `weight`: Berat buah.
- `red`, `green`, `blue`: Nilai intensitas warna RGB dari buah tersebut.
- `name`: Kelas target yang menunjukkan jenis buah (`orange` atau `grapefruit`).

## 2. Pengumpulan dan Persiapan Data (Data Preparation)

Tahapan persiapan data dilakukan agar data mentah siap diproses oleh model algoritma:

- **Label Encoding:** Target variabel `name` berupa teks (`orange` / `grapefruit`) dikonversi menjadi nilai biner (numerik) menggunakan `LabelEncoder`.
- **Pemisahan Fitur dan Target:** Memisahkan variabel prediktor (X) dan variabel target (y).
- **Data Splitting:** Dataset dibagi menjadi _Training set_ dan _Testing set_ dengan proporsi 75:25 menggunakan `train_test_split`.
- **Scaling Data:** Karena rentang nilai antar fitur (seperti berat dan metrik warna) berbeda, dilakukan standardisasi menggunakan `StandardScaler` agar performa model seperti SVM dan Naive Bayes lebih optimal.

## 3. Membuat Model Klasifikasi (Modeling)

Pembuatan model klasifikasi dilakukan dengan melatih data menggunakan tiga algoritma _Supervised Learning_ yang berbeda untuk membandingkan performanya. Berikut adalah penjelasan singkat mengenai ketiga model yang digunakan:

1.  **Decision Tree Classifier:** Algoritma ini bekerja dengan memecah dataset menjadi himpunan bagian yang lebih kecil secara rekursif berdasarkan aturan keputusan (seperti struktur _IF-THEN_). Setiap _node_ internal mewakili pengujian pada atribut (misal: apakah diameter > 10?), setiap cabang mewakili hasil pengujian, dan _leaf node_ (daun) mewakili label kelas (jeruk atau anggur). Model ini sangat intuitif dan mudah diinterpretasikan.

2.  **Gaussian Naive Bayes:** Algoritma klasifikasi probabilistik yang didasarkan pada Teorema Bayes. Kata "Naive" (naif) merujuk pada asumsi kuat bahwa setiap fitur (diameter, berat, warna) saling independen satu sama lain. Karena atribut pada dataset ini berupa nilai kontinu numerik, varian _Gaussian_ digunakan dengan asumsi bahwa fitur-fitur tersebut terdistribusi secara normal (distribusi Gaussian). Model ini komputasinya sangat cepat dan efisien.

3.  **Support Vector Machine (SVM):** Algoritma yang mencari _hyperplane_ (bidang batas) paling optimal di dalam ruang N-dimensi (di mana N adalah jumlah fitur) yang secara jelas mengklasifikasikan titik data. SVM berusaha memaksimalkan _margin_ (jarak antara garis pemisah dengan titik data terdekat dari masing-masing kelas yang disebut _support vectors_). Pada eksperimen ini, digunakan _kernel linear_ untuk mencari batas linear antara kelas jeruk dan anggur.

## 4. Melakukan Evaluasi (Evaluation)

Setiap model dievaluasi kinerjanya menggunakan metrik pengujian statistik terhadap _Testing set_. Metrik yang dikomparasikan meliputi:

- **Accuracy Score:** Persentase tebakan klasifikasi yang benar secara keseluruhan.
- **Classification Report:** Menampilkan nilai _Precision_, _Recall_, dan _F1-Score_ untuk menganalisis akurasi per kelas.
- **Confusion Matrix:** Memvisualisasikan _True Positives_, _True Negatives_, _False Positives_, dan _False Negatives_ menggunakan _heatmap_ untuk melihat di mana model sering melakukan kesalahan prediksi.

**Decision Tree**
<img width="558" height="295" alt="image" src="https://github.com/user-attachments/assets/04758b5a-6fe8-44f5-991f-27eaec60b3c9" />
<img width="450" height="393" alt="image" src="https://github.com/user-attachments/assets/02e37e57-ed4f-41f5-b4e8-9923c55eaa02" />

**Naive Bayes**
<img width="571" height="289" alt="image" src="https://github.com/user-attachments/assets/c2a7e0c4-a050-4469-888e-51c60f474d2f" />
<img width="450" height="393" alt="image" src="https://github.com/user-attachments/assets/418466a3-f78c-443f-8ac0-c507ec600f8a" />

**Support Vector Machine (SVM)**
<img width="563" height="289" alt="image" src="https://github.com/user-attachments/assets/c31c03dd-246f-42c8-8c1f-eed0cd4482a5" />
<img width="450" height="393" alt="image" src="https://github.com/user-attachments/assets/1d486e2c-bf2e-4b6a-8f2e-1b31c9ce71c8" />

Berdasarkan hasil pengujian di Python, dapat ditarik kesimpulan model mana yang memiliki tingkat akurasi dan metrik evaluasi terbaik untuk memecahkan permasalahan klasifikasi biner ini.
