# src

Skrip Python untuk pengumpulan dan pengolahan data. Jalankan semuanya dari akar repo.

| Berkas | Fungsi |
|---|---|
| `scraper.py` | Mengumpulkan URL dan isi artikel CNN Indonesia |
| `preprocess.py` | Modul *preprocessing* yang dipakai notebook dan aplikasi |
| `build_eda_summary.py` | Membuat `data/summary/eda_summary.json` |

## `scraper.py`

```bash
# kumpulkan URL, lalu isi artikel
python src/scraper.py all --start 2026-01-01 --end 2026-11-30 --per-category 1600

# hanya isi artikel, dari urls.csv yang sudah ada
python src/scraper.py articles --workers 3
```

| Argumen | Bawaan | Arti |
|---|---|---|
| `urls`, `articles`, `all` | wajib | Tahap yang dijalankan |
| `--start`, `--end` | 2026-01-01, 2026-11-30 | Periode berita |
| `--per-category` | 1600 | Jumlah URL per kategori |
| `--categories` | keenam kategori | Kategori yang diambil |
| `--delay` | 1.0 | Jeda (detik) antarpermintaan per *worker* |
| `--workers` | 3 | Jumlah *worker* |
| `--urls-csv`, `--out` | `data/raw/` | Lokasi berkas |

Skrip bisa dihentikan dan dilanjutkan; data yang sudah tersimpan akan dilewati.

## `preprocess.py`

Tahapannya: buang *boilerplate* → *case folding* → *cleaning* → tokenisasi → *stopword removal* → *stemming* (Sastrawi).

```python
from preprocess import preprocess

preprocess("Pemerintah mengumumkan kebijakan baru.", stopword=True, stemming=True)
```

Jika modul ini diubah, jalankan ulang notebook 03 dan 04 agar model tetap sesuai dengan teks masukan aplikasi.
