# reports/results

Hasil pengujian dari `notebooks/04_modeling_skenario.ipynb`. Metrik utamanya F1-macro.

| Berkas | Isi |
|---|---|
| `rekap_skenario.csv` | Rekap seluruh variasi dari lima skenario |
| `skenario1_preprocessing.csv` | Empat variasi *preprocessing* |
| `skenario2_fitur.csv` | BoW, TF-IDF, Word2Vec, dan LSA |
| `skenario3_algoritma.csv` | Naive Bayes, Logistic Regression, dan Linear SVM |
| `skenario4_input_rasio.csv` | Judul saja atau judul dan isi, dengan tiga rasio data |
| `skenario5_gridsearch.csv` | Skor 32 kombinasi parameter GridSearchCV |
| `skenario5_tuning.csv` | Linear SVM sebelum dan sesudah *tuning* |
| `eksperimen_nama_media.csv` | Hasil dengan dan tanpa penghapusan nama media |
| `final_classification_report.csv` | *Precision*, *recall*, dan F1 per kategori |
| `final_confusion_matrix.csv` | *Confusion matrix* (baris: kategori asli, kolom: prediksi) |

Kecuali skenario 4, semua pengujian memakai pembagian 80:20 *stratified* dengan `random_state=42`. Tab Evaluasi model di aplikasi membaca berkas ini, jadi jangan mengubah nama berkas atau kolomnya.
