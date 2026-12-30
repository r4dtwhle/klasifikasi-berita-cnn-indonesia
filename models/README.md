# models

Model akhir yang dipakai aplikasi, dihasilkan oleh `notebooks/04_modeling_skenario.ipynb`.

| Berkas | Isi |
|---|---|
| `model_final.joblib` | *Pipeline* TF-IDF dan Linear SVM yang dikalibrasi agar menghasilkan probabilitas (sekitar 48 MB) |
| `model_meta.json` | Algoritma, parameter terbaik, metrik, daftar label, dan tanggal pembuatan |

## Ringkasan

- **Input:** judul dan isi berita setelah *stopword removal* dan *stemming*
- **Parameter:** C = 5, *n-gram* (1, 2), min_df = 2, *sublinear TF* aktif
- **Data:** 7.003 artikel latih dan 1.751 artikel uji
- **Hasil *tuning* pada data uji:** F1-macro 0,9447; *accuracy* 0,9446; *precision* 0,9443; *recall* 0,9453

Metrik di atas berasal dari model sebelum kalibrasi. Versi terkalibrasi yang dipakai aplikasi memperoleh F1-macro 0,9394 pada data uji yang sama.

## Memakai model

Jalankan dari akar repo:

```python
import sys
import joblib

sys.path.insert(0, "src")
import preprocess as pp

model = joblib.load("models/model_final.joblib")
teks = pp.preprocess("Bank Indonesia mempertahankan suku bunga acuan di level 6 persen.")
print(model.predict([teks])[0])
```

Pakai versi scikit-learn yang tercantum di `app/requirements.txt` (1.10.0). Model disimpan dengan versi 1.9.1, jadi `InconsistentVersionWarning` akan muncul; pada 120 judul uji, kedua versi memberi prediksi yang sama. Muat berkas `.joblib` hanya dari sumber tepercaya, karena format ini dapat menjalankan kode.
