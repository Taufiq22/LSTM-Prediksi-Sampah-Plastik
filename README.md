# 🌊 LSTM untuk Prediksi Akumulasi Konsentrasi Limbah Plastik

Repository ini berisi implementasi **Long Short-Term Memory (LSTM)** untuk memproyeksikan akumulasi konsentrasi limbah plastik di pesisir menggunakan dataset hidrodinamika laut.

---

## 👤 Identitas Mahasiswa
* **Nama** : Muh. Taufiqqurahman Saleh Akbar
* **NIM** : 223280059
* **Kelas** : TI C 2023
* **Prodi** : Teknik Informatika
* **Universitas** : Universitas Muhammadiyah Parepare

---

## 📌 Deskripsi Proyek
Proyek ini mengimplementasikan model pembelajaran mendalam (Deep Learning) menggunakan arsitektur **Bidirectional LSTM 3-Layer** yang dirancang untuk memprediksi konsentrasi limbah plastik di permukaan perairan pesisir berdasarkan 15 parameter hidrodinamika laut dan temporal (deret waktu). 

Model dilatih menggunakan **Huber Loss** untuk mengatasi sensitivitas outlier data lapangan, serta dioptimalkan dengan regularisasi **Layer Normalization** dan **Dropout** untuk menjamin kestabilan konvergensi tanpa *overfitting*.

### 📊 Parameter & Metrik Kinerja Model
* **Dimensi Input:** 15 Variabel Lingkungan & Waktu
* **Skema Sekuensial (Sliding Window):** 120 Jam Histori input untuk memproyeksikan **24 Jam** ke depan (Horizon).
* **Epoch Optimal:** Epoch 11 (Val Loss Terbaik: `0.002840`) dengan mekanisme *Early Stopping*.
* **Evaluasi Test Set:**
  * **RMSE:** `51.52` partikel/m³
  * **MAE:** `41.63` partikel/m³
  * **MAPE:** `10.40%` (Menunjukkan tingkat keandalan dan akurasi yang tinggi)
  * **R² Score:** `0.4389` (Korelasi moderat terhadap variabilitas spasial-temporal)

---

## 📁 Struktur Repository
* 📄 **`LSTM_Hidrodinamika_Plastik.ipynb`**: File notebook Jupyter/Google Colab berisi implementasi algoritma lengkap (pembuatan data sintetis, EDA, training, evaluasi, hingga inferensi 24 jam ke depan).
* 📄 **`Laporan_LSTM_Hidrodinamika_Plastik.docx`**: Dokumen laporan resmi terformat akademik (Times New Roman, 11pt, spasi 1.15) dengan ulasan mendalam setiap visualisasi.
* 📄 **`data_hidrodinamika_sintetis.csv`**: Dataset hidrodinamika sintetis.
* 📁 **`model/`**: Bobot model terlatih (`.h5`) dan file konfigurasi evaluasi (`.json`).
* 📁 **`visualisasi/`**: Aset visual grafik evaluasi model:
  * `eda_hidrodinamika.png` : Analisis Eksplorasi Data (EDA) & Matriks Korelasi Pearson.
  * `kurva_training.png` : Kurva Pelatihan (Huber Loss & MAE) untuk mengamati konvergensi model.
  * `hasil_prediksi_lstm.png` : Komparasi Prediksi 1 Jam ke depan, Multi-horizon, dan Scatter Plot aktual vs prediksi.
  * `analisis_residual.png` : Analisis Residual (Uji Homoskedastisitas dan distribusi normalitas galat).
  * `prediksi_24jam.png` : Simulasi Proyeksi Operasional 24 Jam ke depan (1 Januari 2026).
