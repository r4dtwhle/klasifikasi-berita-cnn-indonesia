# models: Model Final

Folder ini berisi model yang dipakai aplikasi, hasil dari [`notebooks/04_modeling_skenario.ipynb`](../notebooks/04_modeling_skenario.ipynb).

> Jalankan semua perintah dari folder utama repositori.
> Gambaran umum proyek dan hasil model ada di [README utama](../README.md).

## Berkas

| Berkas | Isi |
|---|---|
| [`model_final.joblib`](model_final.joblib) | *Pipeline* TF-IDF dan Linear SVM yang dikalibrasi (sekitar 48 MB) |
| [`model_meta.json`](model_meta.json) | Algoritma, parameter terbaik, metrik, label, dan tanggal pembuatan |

## Ringkasan Model

| Aspek | Nilai |
|---|---|
| Masukan | Judul dan isi, setelah *stopword removal* dan *stemming* |
| Fitur | TF-IDF *unigram* dan *bigram*, min_df = 2, *sublinear TF* |
| Algoritma | Linear SVM, C = 5 |
| Data | 7.003 artikel latih dan 1.751 artikel uji |
| F1 validasi silang | 0,9351 |
| F1-macro data uji | 0,9447 |
| *Accuracy* data uji | 0,9446 |
| *Precision*-macro dan *recall*-macro | 0,9443 dan 0,9453 |
| F1-macro setelah kalibrasi | 0,9394 |

Metrik di `model_meta.json` berasal dari model sebelum kalibrasi. Aplikasi memakai versi terkalibrasi agar dapat menampilkan probabilitas.

## Memakai Model

```python
import sys
import joblib

sys.path.insert(0, "src")
import preprocess as pp

model = joblib.load("models/model_final.joblib")
teks = pp.preprocess("Bank Indonesia mempertahankan suku bunga acuan di level 6 persen.")
print(model.predict([teks])[0])   # ekonomi
```

## Pemecahan Masalah

| Pesan | Arti dan solusi |
|---|---|
| `InconsistentVersionWarning` | Model disimpan dengan scikit-learn 1.9.1, sedangkan aplikasi memakai 1.10.0. Pada 120 judul yang diperiksa, prediksi kedua versi sama |

Muat berkas `.joblib` hanya dari sumber tepercaya karena format ini dapat menjalankan kode.

---

*Kembali ke [README utama](../README.md).*
