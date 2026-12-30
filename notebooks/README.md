# notebooks: Eksplorasi, *Preprocessing*, dan Pemodelan

Folder ini berisi tiga *notebook* yang dijalankan berurutan. Pengumpulan data (tahap 01) dilakukan oleh [`src/scraper.py`](../src/scraper.py) sehingga penomoran dimulai dari 02.

> Jalankan semua perintah dari folder utama repositori.
> Gambaran umum proyek dan hasil model ada di [README utama](../README.md).

## Berkas

| *Notebook* | Isi | Masukan | Keluaran |
|---|---|---|---|
| [`02_eda.ipynb`](02_eda.ipynb) | Kualitas data, sebaran, panjang teks, kata khas, dan kemiripan Jaccard | `data/raw/news_raw.csv` | `reports/figures/02_*.png` |
| [`03_preprocessing.ipynb`](03_preprocessing.ipynb) | Pembersihan data dan empat varian *preprocessing* | `data/raw/news_raw.csv` | `data/processed/`, `reports/figures/03_*.png` |
| [`04_modeling_skenario.ipynb`](04_modeling_skenario.ipynb) | Lima skenario pengujian, evaluasi, dan penyimpanan model | `data/processed/news_clean.csv` | `models/`, `reports/results/`, `reports/figures/04_*.png` |

Keluaran sel sudah tersimpan sehingga *notebook* dapat dibaca di GitHub tanpa dijalankan.

## Konfigurasi *Baseline*

| Komponen | Konfigurasi |
|---|---|
| Teks | Judul dan isi, dengan *stopword removal* dan *stemming* |
| Fitur | TF-IDF *unigram* dan *bigram*, min_df = 2, max_df = 0,9, *sublinear TF* |
| Model | Logistic Regression (C = 10) |
| Pembagian data | 80:20, *stratified*, `random_state = 42` |
| Metrik utama | F1-macro |

Algoritma untuk Skenario 5 dipilih dari skor *cross-validation* pada Skenario 3, bukan dari skor data uji.

## Menjalankan

```bash
python -m pip install -r requirements.txt
jupyter notebook notebooks/
```

Siapkan `data/raw/news_raw.csv` terlebih dahulu sesuai petunjuk di [`data/raw/`](../data/raw/README.md).

---

*Kembali ke [README utama](../README.md).*
