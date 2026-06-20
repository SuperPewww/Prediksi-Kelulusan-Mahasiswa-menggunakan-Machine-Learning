# Prediksi Kelulusan Mahasiswa Menggunakan Machine Learning

## 1. Topik Proyek

Topik proyek ini adalah prediksi kelulusan mahasiswa menggunakan Machine Learning. Proyek ini termasuk ke dalam jenis supervised learning dengan metode klasifikasi biner, karena model dilatih menggunakan data yang sudah memiliki label target, yaitu status kelulusan mahasiswa.

Target prediksi pada proyek ini adalah:

- `1` = Lulus
- `0` = Tidak Lulus

Model akan mempelajari pola dari data mahasiswa, seperti jam belajar, tingkat kehadiran, nilai akademik, IPK sebelumnya, tingkat stres, dan faktor pendukung lainnya untuk memprediksi apakah seorang mahasiswa berpotensi lulus atau tidak.

## 2. Tujuan Proyek

Tujuan utama proyek ini adalah membangun model Machine Learning yang mampu memprediksi status kelulusan mahasiswa berdasarkan data akademik dan non-akademik.

Secara lebih spesifik, tujuan proyek ini adalah:

- Membuat dataset tabular berformat CSV dengan jumlah data lebih dari 300 baris.
- Melakukan preprocessing data agar siap digunakan untuk training model.
- Melatih model klasifikasi menggunakan algoritma Random Forest Classifier.
- Menguji performa model menggunakan data testing.
- Mengevaluasi model menggunakan metrik Accuracy, Precision, Recall, dan F1-Score.
- Menampilkan hasil evaluasi dalam bentuk confusion matrix.
- Menyediakan dokumentasi proyek yang dapat dipahami dan dijalankan kembali.

## 3. Dataset

Dataset yang digunakan pada proyek ini adalah dummy dataset yang dibuat menggunakan Python. Dataset ini berisi 400 baris data mahasiswa dengan beberapa fitur yang relevan terhadap kelulusan.

Fitur yang digunakan dalam dataset:

| Fitur | Deskripsi |
|---|---|
| `study_hours_per_week` | Jumlah jam belajar mahasiswa per minggu |
| `attendance_rate` | Persentase kehadiran mahasiswa |
| `assignment_score` | Nilai tugas mahasiswa |
| `midterm_score` | Nilai ujian tengah semester |
| `final_project_score` | Nilai proyek akhir |
| `previous_gpa` | IPK mahasiswa pada semester sebelumnya |
| `sleep_hours` | Rata-rata jam tidur mahasiswa per hari |
| `stress_level` | Tingkat stres mahasiswa dalam skala 1 sampai 10 |
| `internet_access` | Status akses internet mahasiswa |
| `part_time_job` | Status apakah mahasiswa memiliki pekerjaan paruh waktu |
| `parental_support` | Tingkat dukungan orang tua |
| `extracurricular` | Status keikutsertaan dalam kegiatan ekstrakurikuler |
| `lulus` | Target prediksi, yaitu lulus atau tidak lulus |

Dataset ini disimpan dalam file: student_graduation_dummy_dataset.csv
