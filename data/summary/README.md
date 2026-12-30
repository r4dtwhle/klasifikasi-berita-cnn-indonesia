# data/summary

`eda_summary.json` adalah ringkasan untuk tab Eksplorasi data di aplikasi online. Berkas ini tidak memuat isi artikel.

| Kunci | Isi |
|---|---|
| `jumlah_berita` | Jumlah artikel (8.754) |
| `rata_token` | Rata-rata token per artikel setelah *preprocessing* (sekitar 243) |
| `distribusi` | Jumlah artikel per kategori |
| `kata` | 100 kata tersering per kategori beserta frekuensinya |
| `contoh` | 20 contoh berita per kategori (tanggal, judul, URL) |

Distribusi: Ekonomi 1.539, Olahraga 1.523, Nasional 1.516, Hiburan 1.501, Teknologi 1.416, Internasional 1.259.

Buat ulang dari akar repo (memerlukan `data/processed/news_clean.csv`):

```bash
python src/build_eda_summary.py
```
