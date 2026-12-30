# data/raw

Data mentah hasil *scraping* dengan `src/scraper.py`.

| Berkas | Ada di repo | Isi |
|---|---|---|
| `urls.csv` | Ya | 9.597 URL artikel dengan kolom `url`, `kategori`, `tanggal_indeks` |
| `news_raw.csv` | Tidak | 8.788 artikel lengkap |

Jumlah URL per kategori adalah 1.600, kecuali Teknologi 1.597.

Kolom `news_raw.csv`: `url`, `kategori`, `judul`, `isi`, `tanggal`, `kata_kunci`, `tipe_konten`, `subkanal_id`.

## Membuat ulang `news_raw.csv`

Dari akar repo:

```bash
python src/scraper.py articles --workers 3
```

Perintah ini memakai `urls.csv` yang sudah ada dan bisa dilanjutkan bila terhenti. Jumlah artikel dapat berbeda bila ada halaman yang sudah dihapus CNN Indonesia.
