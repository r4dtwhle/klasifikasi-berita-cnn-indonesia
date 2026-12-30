# app

Prototipe Streamlit untuk mengklasifikasikan berita berbahasa Indonesia ke enam kategori.

**Aplikasi online:** https://klasifikasi-berita-cnn-indonesia-crfvp5z5fclexdhxgfvtay.streamlit.app/

## Isi folder

| Berkas | Fungsi |
|---|---|
| `streamlit_app.py` | Aplikasi utama |
| `tokens.css` | Warna, ukuran huruf, dan jarak yang dipakai seluruh tampilan |
| `base.css` | Gaya dasar elemen HTML |
| `style.css` | Tema portal berita (merah, hitam, putih) untuk komponen Streamlit |
| `requirements.txt` | Dependensi khusus aplikasi, dipakai Streamlit Community Cloud |

## Tab aplikasi

1. **Klasifikasi**: tempel teks atau unggah berkas `.txt` / `.csv`, lalu lihat kategori, probabilitas, dan kata pendorongnya. Hasil unggahan dapat diunduh sebagai `.csv`.
2. **Evaluasi model**: metrik, *confusion matrix*, *classification report*, dan hasil lima skenario.
3. **Eksplorasi data**: distribusi kategori, kata yang sering muncul, dan contoh berita.
4. **Tentang**: penjelasan dataset dan metode.

Untuk unggahan, `.txt` berisi satu berita per berkas, sedangkan `.csv` berisi satu berita per baris.

## Menjalankan di komputer sendiri

Jalankan dari akar repo, bukan dari folder ini, dengan Python 3.12:

```bash
pip install -r app/requirements.txt
streamlit run app/streamlit_app.py
```

## Berkas yang dibaca aplikasi

- `models/model_final.joblib` dan `models/model_meta.json`
- `reports/results/*.csv`
- `data/processed/stem_cache.json` dan `data/processed/log_cleaning.csv`
- `data/summary/eda_summary.json`, dipakai bila `data/processed/news_clean.csv` tidak ada
- `src/preprocess.py`, agar teks pengguna diproses sama seperti data latih

Tema terinspirasi CNN Indonesia, tetapi tidak memakai logo atau font resminya. Jika mengubah warna di `tokens.css`, samakan juga `.streamlit/config.toml` dan variabel `TOKEN` di `streamlit_app.py`.
