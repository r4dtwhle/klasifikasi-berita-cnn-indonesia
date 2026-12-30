# src: Skrip Data

Folder ini berisi skrip untuk mengumpulkan dan memproses data.

> Jalankan semua perintah dari folder utama repositori.
> Gambaran umum proyek dan hasil model ada di [README utama](../README.md).

## Berkas

| Urutan | Berkas | Fungsi |
|---|---|---|
| 1 | [`scraper.py`](scraper.py) | Mengumpulkan URL dan isi artikel |
| 2 | [`preprocess.py`](preprocess.py) | Modul *preprocessing* untuk *notebook* dan aplikasi |
| 3 | [`build_eda_summary.py`](build_eda_summary.py) | Membuat `data/summary/eda_summary.json` |

## Perintah

| Perintah | Kegunaan |
|---|---|
| `python src/scraper.py urls` | Mengumpulkan URL saja |
| `python src/scraper.py articles` | Mengambil isi artikel dari `urls.csv` |
| `python src/scraper.py all` | Menjalankan kedua tahap |
| `python src/build_eda_summary.py` | Membuat ringkasan untuk aplikasi |

| Argumen `scraper.py` | Nilai bawaan | Arti |
|---|---|---|
| `--start`, `--end` | 2026-01-01, 2026-11-30 | Periode berita |
| `--per-category` | 1600 | Kuota URL per kategori |
| `--categories` | Keenam kategori | Kategori yang diambil |
| `--delay` | 1.0 | Jeda antar-*request* per *worker* (detik) |
| `--workers` | 3 | Jumlah *worker* |
| `--urls-csv`, `--out` | `data/raw/` | Lokasi berkas |

*Scraper* dapat dihentikan dan dilanjutkan. Data yang sudah tersimpan akan dilewati.

## Tahapan *Preprocessing*

1. Penghapusan *boilerplate* dan nama media.
2. *Case folding*.
3. *Cleaning*: penghapusan URL, surel, angka, tanda baca, dan simbol.
4. Tokenisasi.
5. *Stopword removal* dengan daftar Sastrawi ditambah kata umum berita.
6. *Stemming* dengan Sastrawi.

## Aturan Perubahan

Jika `preprocess.py` diubah, jalankan ulang *notebook* 03 dan 04. Tanpa itu, teks masukan aplikasi diproses dengan cara yang berbeda dari data latih.

---

*Kembali ke [README utama](../README.md).*
