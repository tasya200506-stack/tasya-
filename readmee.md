---

## 📌 Langkah Pengerjaan di Google Colab

### 1. *Import library & Load Dataset*
- Upload dataset ke folder /data atau langsung ke Colab.
- Tampilkan 5 baris awal dataset.
- Cek kolom, missing values, dan tipe data.

### 2. *Exploratory Data Analysis (EDA)*
Beberapa hal yang saya lakukan di tahap EDA:
- Menampilkan statistik deskriptif (mean, median, std, min, max).
- Menampilkan distribusi IPK dalam bentuk histogram.
- Membuat countplot untuk label “Lulus” dan “Tidak Lulus”.
- Melihat korelasi antar fitur numerik.
- Menganalisis apakah fitur tertentu terlihat dominan memengaruhi kelulusan mahasiswa.

### 3. *Preprocessing Data*
Tahapan preprocessing yang dilakukan:
- Mengatasi missing values (median untuk numerik dan mode untuk kategorikal).
- One-hot encoding untuk fitur kategorikal.
- StandardScaler untuk normalisasi fitur (wajib untuk SVM).
- Train-test split dengan rasio: *60:40, **75:25, **80:20, dan **90:10*.

### 4. *Training Model SVM*
Saya melatih dua jenis model:
- *SVM Linear*
- *SVM dengan RBF Kernel*

Parameter yang diuji melalui GridSearchCV:
- C = [0.1, 1, 10]
- gamma = ['scale', 0.1, 1]
- kernel = ['linear', 'rbf']

Dari proses tuning ini saya mendapatkan:
- Parameter terbaik (best_params_)
- Model terbaik (best_estimator_)

### 5. *Evaluasi Model*
Evaluasi dilakukan menggunakan:
- *Accuracy Score*
- *Classification Report*
- *Confusion Matrix*
- *Precision, Recall, dan F1-score*

Saya juga membandingkan performa model Linear dan RBF untuk melihat mana yang lebih cocok untuk dataset ini.

### 6. *Interpretasi Model*
Beberapa hal yang saya simpulkan:
- Fitur-fitur tertentu (misalnya IPK, jumlah SKS, atau lama studi) memiliki pengaruh yang cukup besar terhadap kelulusan.
- Mahasiswa dengan IPK lebih rendah cenderung memiliki peluang lebih tinggi untuk tidak lulus.
- Jika model terbaik adalah Linear SVM, koefisien fitur dapat digunakan untuk melihat fitur paling berpengaruh.

### 7. *Deployment Sederhana*
Saya membuat fungsi:

```python
predict_status(IPK=..., SKS=..., Umur=..., LamaStudi=..., ...)