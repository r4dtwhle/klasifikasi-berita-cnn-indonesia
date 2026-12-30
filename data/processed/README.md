# data/processed

Hasil *cleaning* dan *preprocessing* dari `notebooks/03_preprocessing.ipynb`.

| Berkas | Ada di repo | Isi |
|---|---|---|
| `log_cleaning.csv` | Ya | Jumlah data setelah tiap tahap *cleaning* |
| `stem_cache.json` | Ya | 66.392 pasangan kata dan kata dasarnya, supaya *stemming* tidak dihitung ulang |
| `news_clean.csv` | Tidak | 8.754 artikel bersih yang dipakai notebook 04 |

## Tahap *cleaning*

| Tahap | Jumlah data |
|---|---|
| Data mentah | 8.788 |
| Hapus judul atau isi kosong | 8.784 |
| Hanya berita teks | 8.771 |
| Hapus duplikat URL | 8.771 |
| Hapus duplikat judul | 8.768 |
| Hapus duplikat isi | 8.768 |
| Hapus *near-duplicate* | 8.755 |
| Hapus isi kurang dari 50 kata | 8.754 |

## Kolom teks di `news_clean.csv`

| Kolom | *Stopword removal* | *Stemming* |
|---|---|---|
| `text_clean` | Tidak | Tidak |
| `text_nostop` | Ya | Tidak |
| `text_stem` | Tidak | Ya |
| `text_final` | Ya | Ya |

`stem_cache.json` juga dibaca aplikasi, jadi jangan dihapus. Untuk membuat ulang `news_clean.csv`, siapkan `data/raw/news_raw.csv` lalu jalankan notebook 03.
