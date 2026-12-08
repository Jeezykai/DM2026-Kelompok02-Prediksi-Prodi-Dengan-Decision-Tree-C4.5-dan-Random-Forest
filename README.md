# Judul
Klasifikasi Faktor Penentu Pemilihan Program Studi Mahasiswa Fakultas Komputer Universitas XYZ dengan Decision Tree C4.5 dan Random Forest

## Anggota
| Nama | NIM |
|------|-----|
| Jorgie Gil Salim | 2024133002 |
| Amelia Glory Octaviani | 2024133012 |

## Abstrak
Penelitian ini menguji apakah faktor pribadi, minat bidang, dan faktor eksternal dapat memprediksi program studi (TPL, TIF, SI) yang dipilih mahasiswa Fakultas Komputer. Data berasal dari kuesioner sendiri (130 responden, skala Likert 1-5 untuk 23 faktor). Model yang dibandingkan adalah Decision Tree (kriteria entropi, setara C4.5) dan Random Forest, dengan baseline kelas mayoritas. Pada validasi silang 5-lipat berulang 3 kali, F1 macro tertinggi adalah 0,390 (Decision Tree, 5 skor kelompok faktor; Random Forest 0,389), jauh di atas baseline (0,203), tetapi accuracy (0,413 dan 0,403) belum melampaui baseline 0,438. Uji Kruskal-Wallis juga menunjukkan alasan memilih prodi cenderung mirip antar prodi. Kesimpulannya, faktor-faktor dalam kuesioner hanya sedikit membedakan prodi.

## Sumber dataset
- Lisensi data: CC BY 4.0 (data kuesioner milik penulis, dianonimkan).
- Kuesioner Google Form yang dibuat dan disebarkan sendiri kepada mahasiswa Fakultas Komputer
- Data tidak memuat nama, email, maupun NIM.
- Kolom yang digunakan: prodi saat ini, pendidikan terakhir, jurusan asal sekolah, dan Q1-Q24.
- File: `dataset/processed/kuesioner_jawaban_clean.xlsx` (sheet `Jawaban Clean` dipakai notebook, sheet `Kategori` dan `Questions` adalah catatan data) dan `dataset/processed/jawaban_clean.csv` (salinan sheet `Jawaban Clean`).
- Data mentah: lihat `dataset/raw/kuesioner_jawaban_raw.xlsx`.

## Metode
1. Target: prodi saat ini (TPL, TIF, SI).
2. Fitur: 23 faktor Likert diringkas menjadi 5 skor rata-rata (pribadi, TPL, TIF, SI, eksternal), ditambah `tahu_perbedaan`, pendidikan dan jurusan sekolah. Set fitur penuh (34 fitur) juga dibandingkan.
3. Model: Decision Tree (`criterion='entropy'`, `class_weight='balanced'`, `max_depth` dan `min_samples_leaf` dipilih dengan GridSearchCV), Random Forest (300 pohon) dan baseline `DummyClassifier(most_frequent)`.
4. Evaluasi: validasi silang bersarang (5-lipat x 3 pengulangan), metrik accuracy dan F1 macro, satu pembagian 80/20 hanya untuk confusion matrix, aturan pohon dan feature importance.
5. Gambaran data: rata-rata faktor per prodi dan uji Kruskal-Wallis (dengan catatan koreksi Bonferroni).

## Ringkasan hasil (validasi silang)
| Set fitur | Model | Accuracy | F1 macro |
|-----------|-------|---------:|---------:|
| Penuh | Baseline | 0,438 | 0,203 |
| Penuh | Decision Tree | 0,331 | 0,308 |
| Penuh | Random Forest | 0,379 | 0,348 |
| Kelompok | Baseline | 0,438 | 0,203 |
| Kelompok | Decision Tree | 0,413 | 0,390 |
| Kelompok | Random Forest | 0,403 | 0,389 |

Hasil satu pembagian data uji (26 responden) lebih tinggi untuk Random Forest (accuracy 0,538), tetapi angka itu tidak stabil; yang dipegang adalah validasi silang.
Gambar: `figures/` (distribusi prodi, validasi silang, confusion matrix, feature importance, pohon keputusan).

## Cara menjalankan notebook
```bash
git clone <https://github.com/Jeezykai/DM2026-Kelompok02-Prediksi-Prodi-Dengan-Decision-Tree-C4.5-dan-Random-Forest.git>
cd DM2026-Kelompok02-Prediksi-Prodi-Dengan-Decision-Tree-C4.5-dan-Random-Forest/code
pip install -r requirements.txt
jupyter notebook Klasifikasi_Prodi.ipynb
```
Notebook memakai path relatif (`../dataset/processed/...`) dan menyimpan gambar ke `../figures/`.
Di Google Colab: unggah seluruh folder repositori, lalu `%cd` ke folder `code/` sebelum Run All.
Lingkungan yang dipakai: Google Colab, Python 3.13.18, pandas 2.2.3, scikit-learn 1.6.1, NumPy 2.4.6, SciPy 1.16.3, Matplotlib 3.10.0.
`RANDOM_STATE = 42` dikunci. Angka dapat berbeda sedikit pada versi library yang berbeda; angka di README dan naskah berasal dari notebook yang dijalankan di Google Colab (output tersimpan di notebook).
Jalankan dari folder `code/` (path data `../dataset/processed/...`); gambar disimpan otomatis ke `../figures/`.


## Jurnal Tujuan
https://journal.uvers.ac.id/index.php/jodens/id/index

## Struktur folder
```
README.md
manuscript/   jurnal, daftar pertanyaan (.docx dan .pdf)
code/         Klasifikasi_Prodi.ipynb, requirements.txt
dataset/
  raw/        data mentah (lihat catatan)
  processed/  data hasil preprocessing
figures/      gambar visualisasi (.png)
submission/   bukti submit jurnal
```
