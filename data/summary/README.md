# data/summary: Ringkasan untuk Aplikasi

Folder ini berisi [`eda_summary.json`](eda_summary.json), ringkasan yang dibaca *tab* Eksplorasi data pada aplikasi daring. Berkas ini tidak memuat isi artikel.

> Jalankan semua perintah dari folder utama repositori.
> Gambaran umum proyek dan hasil model ada di [README utama](../../README.md).

## Isi Berkas

| Kunci | Isi |
|---|---|
| `jumlah_berita` | Jumlah artikel (8.754) |
| `rata_token` | Rata-rata token per artikel setelah *preprocessing* (sekitar 243) |
| `distribusi` | Jumlah artikel per kategori |
| `kata` | 100 kata tersering per kategori beserta frekuensinya |
| `contoh` | 20 contoh berita per kategori: tanggal, judul, dan URL |

## Membuat Ulang

```bash
python src/build_eda_summary.py
```

Perintah ini memerlukan `data/processed/news_clean.csv`.

---

*Kembali ke [README utama](../../README.md).*
