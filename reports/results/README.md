# reports/results: Tabel Hasil Pengujian

Folder ini berisi keluaran [`notebooks/04_modeling_skenario.ipynb`](../../notebooks/04_modeling_skenario.ipynb). *Tab* Evaluasi model pada aplikasi membaca berkas ini, jadi nama berkas dan kolomnya tidak boleh diubah.

> Gambaran umum proyek dan hasil model ada di [README utama](../../README.md).

## Berkas

| Berkas | Skenario | Isi |
|---|---|---|
| [`rekap_skenario.csv`](rekap_skenario.csv) | 1–5 | Rekap semua variasi |
| [`skenario1_preprocessing.csv`](skenario1_preprocessing.csv) | 1 | Empat variasi *preprocessing* |
| [`skenario2_fitur.csv`](skenario2_fitur.csv) | 2 | BoW, TF-IDF, Word2Vec, dan LSA |
| [`skenario3_algoritma.csv`](skenario3_algoritma.csv) | 3 | Multinomial NB, Logistic Regression, dan Linear SVM |
| [`skenario4_input_rasio.csv`](skenario4_input_rasio.csv) | 4 | Dua jenis input pada tiga rasio data |
| [`skenario5_gridsearch.csv`](skenario5_gridsearch.csv) | 5 | Skor 32 kombinasi parameter |
| [`skenario5_tuning.csv`](skenario5_tuning.csv) | 5 | Linear SVM sebelum dan sesudah *tuning* |
| [`eksperimen_nama_media.csv`](eksperimen_nama_media.csv) | - | Dengan dan tanpa penghapusan nama media |
| [`final_classification_report.csv`](final_classification_report.csv) | - | *Precision*, *recall*, dan F1 per kategori |
| [`final_confusion_matrix.csv`](final_confusion_matrix.csv) | - | Baris: kategori asli. Kolom: kategori prediksi |

## Cara Membaca Kolom

| Kolom | Arti |
|---|---|
| `accuracy`, `precision_macro`, `recall_macro`, `f1_macro` | Metrik pada data uji |
| `f1_cv_mean`, `f1_cv_std` | Rata-rata dan simpangan baku F1 pada validasi silang 5-*fold* |
| `waktu_latih_detik` | Waktu latih. Bergantung pada beban komputer sehingga hanya sebanding secara kasar |
| `jumlah_fitur` | Jumlah fitur TF-IDF |
| `n_latih`, `n_uji` | Jumlah artikel latih dan uji |
| `mean_test_score`, `rank_test_score` | F1 validasi silang dan peringkat tiap kombinasi parameter |

---

*Kembali ke [README utama](../../README.md).*
