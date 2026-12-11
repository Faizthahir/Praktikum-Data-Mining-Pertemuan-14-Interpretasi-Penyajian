# Praktikum Data Mining – Interpretasi Hasil dan Penyajian Solusi Berbasis Data

**Pertemuan 14: Interpretasi Hasil dan Penyajian Solusi Berbasis Data untuk Pengambilan Keputusan**

Repository ini berisi pengerjaan praktikum mata kuliah **Data Mining** yang membahas interpretasi hasil model klasifikasi dan penyajian solusi berbasis data untuk mendukung pengambilan keputusan.

Praktikum menggunakan studi kasus prediksi risiko ketidaklulusan siswa pada mata pelajaran matematika dengan memanfaatkan algoritma Decision Tree. Fokus utama praktikum adalah menerjemahkan hasil prediksi model menjadi informasi yang mudah dipahami dan dapat digunakan oleh guru dalam menentukan prioritas pendampingan siswa.

## 📌 Tujuan Praktikum

1. Membangun ulang model klasifikasi dari praktikum sebelumnya.
2. Memahami frekuensi alami dan distribusi hasil prediksi model.
3. Mengukur ketidakpastian hasil evaluasi menggunakan metode Bootstrap.
4. Mengelompokkan siswa berdasarkan tingkat risiko ketidaklulusan.
5. Memahami dan membuat Kurva Gain untuk menentukan prioritas pendampingan.
6. Menjelaskan proses pengambilan keputusan dari satu hasil prediksi.
7. Membandingkan performa beberapa algoritma klasifikasi.
8. Menyajikan hasil analisis melalui visualisasi yang informatif.

## 📂 Dataset

Dataset yang digunakan adalah **Student Performance – Mathematics (student-mat.csv)** yang berisi data siswa dari sekolah menengah di Portugal.

Informasi dataset:
- Jumlah data: 395 siswa.
- Mata pelajaran: Matematika.
- Target klasifikasi: `tidak_lulus`.
- Kriteria tidak lulus: Nilai akhir (G3) kurang dari 10 pada skala 0–20.

Dataset digunakan kembali dari praktikum sebelumnya dengan skenario B, yaitu prediksi setelah nilai periode pertama (G1) tersedia.

## 🛠️ Teknologi dan Library

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## 📖 Tahapan Praktikum

### 1. Membangun Ulang Model Minggu 13

Membangun kembali model Decision Tree dengan konfigurasi yang sama seperti praktikum sebelumnya.

Konfigurasi model:
- Algoritma: Decision Tree Classifier.
- Max Depth: 3.
- Class Weight: Balanced.
- Random State: 42.
- Pembagian data: 75% training dan 25% testing.
- Stratified sampling.

### 2. Frekuensi Alami

Menerjemahkan hasil Confusion Matrix menjadi informasi yang lebih mudah dipahami.

Hasil pengujian pada 99 siswa:
- 33 siswa akhirnya tidak lulus.
- 66 siswa berhasil lulus.
- Model menandai 48 siswa untuk mendapatkan pendampingan.
- Sebanyak 32 siswa tidak lulus berhasil ditandai.
- Sebanyak 16 siswa yang sebenarnya lulus ikut ditandai.

### 3. Bootstrap

Menggunakan metode Bootstrap dengan 2.000 iterasi untuk memperkirakan interval kepercayaan 95% dari metrik evaluasi.

Hasil pengujian:

| Metrik | Nilai | Interval Kepercayaan 95% |
|---|---:|---:|
| Recall | 0,970 | 0,897 – 1,000 |
| Precision | 0,667 | 0,529 – 0,804 |

Hasil ini menunjukkan adanya ketidakpastian dalam estimasi performa model, terutama pada Precision.

### 4. Tingkat Risiko

Mengelompokkan siswa berdasarkan probabilitas prediksi ketidaklulusan menjadi tiga kategori:

- Rendah: Probabilitas di bawah atau sama dengan 0,50.
- Sedang: Probabilitas di atas 0,50 hingga 0,85.
- Tinggi: Probabilitas di atas 0,85.

Hasil pengelompokan:

| Tingkat Risiko | Jumlah Siswa | Tidak Lulus | Proporsi |
|---|---:|---:|---:|
| Tinggi | 28 | 23 | 82% |
| Sedang | 20 | 9 | 45% |
| Rendah | 51 | 1 | 2% |

Hasil tersebut menunjukkan bahwa kelompok risiko tinggi memiliki proporsi ketidaklulusan paling besar.

### 5. Kurva Gain

Membuat Kurva Gain untuk menunjukkan jumlah siswa tidak lulus yang berhasil dijangkau berdasarkan urutan skor risiko tertinggi.

Visualisasi ini membantu menentukan jumlah siswa yang perlu diprioritaskan untuk mendapatkan pendampingan.

### 6. Menjelaskan Satu Prediksi

Menelusuri jalur keputusan pada Decision Tree untuk menjelaskan bagaimana model menghasilkan prediksi terhadap seorang siswa.

Penjelasan dilakukan berdasarkan nilai fitur dan aturan pemisahan (*decision rules*) yang dilewati hingga mencapai leaf node.

## 📋 Tugas Praktikum

### Tugas 1 – Interpretasi Frekuensi Alami

Menganalisis hasil prediksi model melalui jumlah siswa yang lulus, tidak lulus, berhasil ditandai, serta kesalahan prediksi yang terjadi.

### Tugas 2 – Ketidakpastian Hasil

Menggunakan Bootstrap untuk menghitung interval kepercayaan Recall dan Precision serta memahami pengaruh jumlah data terhadap kestabilan metrik evaluasi.

### Tugas 3 – Perbandingan Model dan Visualisasi

Membandingkan tiga algoritma klasifikasi menggunakan Stratified 5-Fold Cross Validation.

Hasil perbandingan:

| Model | Accuracy | Recall |
|---|---:|---:|
| Decision Tree | 0,797 | 0,962 |
| Naive Bayes | 0,744 | 0,562 |
| k-NN (k=7) | 0,765 | 0,469 |

Akurasi baseline yang selalu memprediksi siswa lulus adalah 0,67.

Selain perbandingan model, dilakukan perbaikan visualisasi dengan menampilkan Accuracy, Recall, dan baseline agar hasil evaluasi lebih mudah dipahami dan tidak menyesatkan.

### Tugas 4 – Perbandingan Skenario A dan B

Membandingkan model tanpa nilai G1 (skenario A) dan model dengan nilai G1 (skenario B).

| Skenario | TP | FN | FP | TN | Recall |
|---|---:|---:|---:|---:|---:|
| A – Tanpa G1 | 16 | 17 | 13 | 53 | 48% |
| B – Dengan G1 | 32 | 1 | 16 | 50 | 97% |

Hasil menunjukkan bahwa penggunaan nilai G1 meningkatkan kemampuan model dalam mendeteksi siswa yang berisiko tidak lulus.

## 💡 Kesimpulan

Berdasarkan hasil praktikum, dapat disimpulkan bahwa:

1. Model Decision Tree mampu mendeteksi 32 dari 33 siswa yang akhirnya tidak lulus.
2. Bootstrap membantu menunjukkan ketidakpastian hasil evaluasi model.
3. Pengelompokan tingkat risiko membantu menentukan prioritas pendampingan siswa.
4. Kurva Gain dapat digunakan untuk memperkirakan jumlah siswa yang dapat dijangkau melalui program pendampingan.
5. Decision Tree menghasilkan Recall tertinggi dibandingkan Naive Bayes dan k-NN dalam eksperimen perbandingan model.
6. Penggunaan nilai G1 meningkatkan Recall dari 48% menjadi 97% dibandingkan skenario tanpa G1.

Hasil praktikum menunjukkan bahwa model Machine Learning tidak hanya digunakan untuk menghasilkan prediksi, tetapi juga dapat membantu menyusun strategi pengambilan keputusan berdasarkan informasi yang tersedia.

## 🚀 Cara Menjalankan Praktikum

1. Clone repository:

   ```bash
   git clone https://github.com/Faizthahir/Praktikum-Data-Mining-Pertemuan-14-Interpretasi-Penyajian.git
   ```

2. Masuk ke direktori repository:

   ```bash
   cd Praktikum-Data-Mining-Pertemuan-14-Interpretasi-Penyajian
   ```

3. Install library yang dibutuhkan:

   ```bash
   pip install pandas numpy matplotlib scikit-learn jupyter
   ```

4. Jalankan Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Buka file `Praktikum14_Interpretasi_Penyajian.ipynb`.

6. Jalankan seluruh cell notebook secara berurutan.

**Catatan:** Notebook mengambil dataset `student-mat.csv` secara langsung dari URL GitHub yang sudah ditentukan dalam kode. Koneksi internet diperlukan ketika menjalankan bagian pemuatan dataset.

## 📁 Struktur Repository

```text
Praktikum-Data-Mining-Pertemuan-14-Interpretasi-Penyajian/
│
├── Praktikum14_Interpretasi_Penyajian.ipynb
└── README.md
```

---

**Mata Kuliah:** Data Mining  
**Program Studi:** Informatika  
**Fakultas:** Teknik  
**Universitas:** Universitas Negeri Padang
