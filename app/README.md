# app: Prototipe Streamlit

Folder ini berisi aplikasi yang mengelompokkan teks berita ke dalam enam kategori. Versi daring: https://klasifikasi-berita-cnn-indonesia-crfvp5z5fclexdhxgfvtay.streamlit.app/

> Jalankan semua perintah dari folder utama repositori.
> Gambaran umum proyek dan hasil model ada di [README utama](../README.md).

## Berkas

| Berkas | Fungsi |
|---|---|
| [`streamlit_app.py`](streamlit_app.py) | Aplikasi utama |
| [`tokens.css`](tokens.css) | Warna, ukuran huruf, dan jarak |
| [`base.css`](base.css) | Gaya dasar elemen HTML |
| [`style.css`](style.css) | Tema portal berita (merah, hitam, dan putih) |
| [`requirements.txt`](requirements.txt) | Pustaka khusus aplikasi, dipakai Streamlit Community Cloud |

## *Tab* Aplikasi

| *Tab* | Fungsi |
|---|---|
| Klasifikasi | Mengklasifikasikan teks yang diketik atau ditempel, atau berkas `.txt` dan `.csv` yang diunggah |
| Evaluasi model | Menampilkan metrik, parameter terbaik, *confusion matrix*, *classification report*, dan hasil lima skenario |
| Eksplorasi data | Menampilkan jumlah berita, sebaran per kategori, *word cloud*, kata terbanyak, dan contoh berita |
| Tentang | Memuat gambaran proyek, temuan utama, ringkasan *dataset*, tahapan pengerjaan, batasan, dan profil kelompok |

Satu berkas `.txt` berisi satu berita. Berkas `.csv` berisi satu berita per baris, dengan kolom `isi`, `teks`, `text`, atau `judul`. Hasilnya dapat diunduh sebagai `.csv`.

## Menjalankan

```bash
python -m pip install -r app/requirements.txt
streamlit run app/streamlit_app.py
```

Aplikasi terbuka di `http://localhost:8501`.

## Berkas yang Dibaca Aplikasi

| Lokasi | Dipakai untuk |
|---|---|
| `models/` | Model final dan metriknya |
| `src/preprocess.py` | Memproses teks pengguna dengan cara yang sama seperti data latih |
| `data/processed/stem_cache.json` | Mempercepat *stemming* |
| `data/processed/log_cleaning.csv` | *Tab* Tentang |
| `data/summary/eda_summary.json` | *Tab* Eksplorasi data, jika `news_clean.csv` tidak ada |
| `reports/results/` | *Tab* Evaluasi model |

## Mengubah Tampilan

Tema terinspirasi CNN Indonesia, tetapi tidak memakai logo atau fon resminya. Jika warna di `tokens.css` diubah, samakan juga `.streamlit/config.toml` dan variabel `TOKEN` di `streamlit_app.py`.

---

*Kembali ke [README utama](../README.md).*
