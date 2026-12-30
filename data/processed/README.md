# data/processed: Hasil Pembersihan

Folder ini berisi keluaran [`notebooks/03_preprocessing.ipynb`](../../notebooks/03_preprocessing.ipynb).

> Jalankan semua perintah dari folder utama repositori.
> Gambaran umum proyek dan hasil model ada di [README utama](../../README.md).

## Berkas

| Berkas | Di GitHub | Isi |
|---|---|---|
| [`log_cleaning.csv`](log_cleaning.csv) | Ya | Jumlah data pada tiap tahap pembersihan |
| [`stem_cache.json`](stem_cache.json) | Ya | 66.392 kata dan kata dasarnya. Dibaca aplikasi, jangan dihapus |
| `news_clean.csv` | Tidak | 8.754 artikel bersih |

## Tahap Pembersihan

| Tahap | Jumlah data |
|---|---|
| Data mentah | 8.788 |
| Penghapusan judul atau isi yang kosong | 8.784 |
| Penyaringan berita teks | 8.771 |
| Penghapusan duplikat URL | 8.771 |
| Penghapusan duplikat judul | 8.768 |
| Penghapusan duplikat isi | 8.768 |
| Penghapusan *near-duplicate* (300 karakter pertama sama) | 8.755 |
| Penghapusan isi kurang dari 50 kata | 8.754 |

## Kolom Teks `news_clean.csv`

| Kolom | *Stopword removal* | *Stemming* |
|---|---|---|
| `text_clean` | Tidak | Tidak |
| `text_nostop` | Ya | Tidak |
| `text_stem` | Tidak | Ya |
| `text_final` | Ya | Ya |

Kolom `text_final` dipakai model final.

---

*Kembali ke [README utama](../../README.md).*
