# data

Data berita CNN Indonesia periode 1 Januari sampai 30 November 2026.

| Folder | Isi |
|---|---|
| [`raw/`](raw/) | Hasil *scraping* |
| [`processed/`](processed/) | Hasil *cleaning* dan *preprocessing* |
| [`summary/`](summary/) | Ringkasan angka untuk aplikasi online |

Alurnya: `raw/` → notebook 03 → `processed/` → `src/build_eda_summary.py` → `summary/`.

> Teks lengkap artikel (`news_raw.csv` dan `news_clean.csv`) tidak disertakan karena hak ciptanya milik CNN Indonesia. Cara membuatnya ulang ada di README tiap folder.
