# data/raw: Daftar URL

Folder ini berisi hasil *scraping* dengan [`src/scraper.py`](../../src/scraper.py).

> Jalankan semua perintah dari folder utama repositori.
> Gambaran umum proyek dan hasil model ada di [README utama](../../README.md).

## Berkas

| Berkas | Di GitHub | Isi |
|---|---|---|
| [`urls.csv`](urls.csv) | Ya | 9.597 URL artikel: 1.600 per kategori, kecuali Teknologi 1.597 |
| `news_raw.csv` | Tidak | 8.788 artikel lengkap |

## Kolom

| Berkas | Kolom |
|---|---|
| `urls.csv` | `url`, `kategori`, `tanggal_indeks` |
| `news_raw.csv` | `url`, `kategori`, `judul`, `isi`, `tanggal`, `kata_kunci`, `tipe_konten`, `subkanal_id` |

## Dari URL Menjadi Artikel

| Tahap | Jumlah |
|---|---|
| URL terkumpul | 9.597 |
| Dilewati karena alamatnya menunjukkan foto, video, atau infografis | 405 |
| URL dibuka | 9.192 |
| Dilewati karena judulnya FOTO/VIDEO/INFOGRAFIS atau isinya tidak terbaca | 404 |
| Artikel tersimpan | 8.788 |

## Membuat `news_raw.csv`

```bash
python src/scraper.py articles --workers 3
```

Perintah ini memakai `urls.csv` yang sudah ada dan dapat dilanjutkan jika terhenti. Jumlah artikel dapat berbeda jika ada halaman yang sudah dihapus.

---

*Kembali ke [README utama](../../README.md).*
