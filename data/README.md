# data: Data Mentah dan Hasil Olahan

Folder ini berisi daftar URL, catatan pembersihan, dan ringkasan data berita CNN Indonesia periode 1 Januari–30 November 2026.

> Jalankan semua perintah dari folder utama repositori.
> Gambaran umum proyek dan hasil model ada di [README utama](../README.md).

## Isi

| Folder | Isi |
|---|---|
| [`raw/`](raw/README.md) | Daftar URL hasil *scraping* |
| [`processed/`](processed/README.md) | Catatan pembersihan dan *cache* *stemming* |
| [`summary/`](summary/README.md) | Ringkasan angka untuk aplikasi daring |

Berkas berikut hanya ada di komputer yang sudah menjalankan kode, tidak ada di GitHub:

| Lokasi | Isi |
|---|---|
| `raw/news_raw.csv` | 8.788 artikel mentah |
| `processed/news_clean.csv` | 8.754 artikel bersih |

Keduanya tidak disertakan karena hak cipta teks artikel milik CNN Indonesia.

## Jumlah Artikel per Kategori

| Kategori | Jumlah artikel |
|---|---|
| Ekonomi | 1.539 |
| Olahraga | 1.523 |
| Nasional | 1.516 |
| Hiburan | 1.501 |
| Teknologi | 1.416 |
| Internasional | 1.259 |
| **Total** | **8.754** |

Rasio kelas terbesar terhadap terkecil adalah 1,22 sehingga data dianggap seimbang.

## Membuat Ulang *Dataset*

1. Jalankan `python src/scraper.py articles --workers 3`.
2. Jalankan `notebooks/03_preprocessing.ipynb`.
3. Jalankan `python src/build_eda_summary.py`.

---

*Kembali ke [README utama](../README.md).*
