# Proyek Klasifikasi Gambar: Penyakit Daun Jagung

## Deskripsi Proyek
Proyek ini merupakan submission akhir untuk kelas Belajar Fundamental Deep Learning. Proyek ini bertujuan untuk membangun model Machine Learning (Convolutional Neural Network) yang dapat mengklasifikasikan jenis penyakit pada daun jagung. 

## Dataset
Dataset yang digunakan berasal dari Kaggle, yaitu `daun-jagung`. Dataset ini telah memenuhi kriteria proyek karena memiliki lebih dari 1000 gambar dan dibagi menjadi tiga bagian: Train Set, Validation Set, dan Test Set.

## Arsitektur Model
Model ini dibangun menggunakan arsitektur CNN dengan Keras (TensorFlow) yang terdiri dari:
- Layer `Sequential`
- Layer `Conv2D`
- Layer `MaxPooling2D`
- Serta dilengkapi dengan `Dropout` untuk mencegah *overfitting* dan `Callback` untuk menghentikan pelatihan jika akurasi telah melampaui target.

## Format Model
Sesuai dengan kriteria submission, model yang telah dilatih kemudian diekspor ke dalam tiga format berbeda agar dapat dideploy di berbagai platform:
1. **SavedModel** (`saved_model/`) - Untuk penggunaan di server/cloud.
2. **TF-Lite** (`tflite/`) - Dioptimalkan untuk perangkat *mobile* dan *embedded*.
3. **TFJS** (`tfjs_model/`) - Untuk dijalankan di *browser* atau aplikasi berbasis JavaScript.

## Cara Menjalankan
1. Pastikan Anda telah menginstal semua library yang tertera di `requirements.txt`.
2. Buka file `notebook.ipynb` melalui Google Colab atau Jupyter Notebook.
3. Jalankan seluruh cell dari atas ke bawah.