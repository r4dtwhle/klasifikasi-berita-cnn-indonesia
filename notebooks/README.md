# notebooks

Jalankan berurutan. Pengumpulan data (tahap 01) dilakukan oleh `src/scraper.py`, jadi notebook dimulai dari nomor 02.

| Notebook | Isi | Masukan | Keluaran |
|---|---|---|---|
| `02_eda.ipynb` | Kualitas data, distribusi, panjang teks, kata khas, kemiripan Jaccard | `data/raw/news_raw.csv` | `reports/figures/02_*.png` |
| `03_preprocessing.ipynb` | *Cleaning* dan empat varian *preprocessing* | `data/raw/news_raw.csv` | `data/processed/`, `reports/figures/03_*.png` |
| `04_modeling_skenario.ipynb` | Lima skenario pengujian, evaluasi, dan penyimpanan model | `data/processed/news_clean.csv` | `reports/results/`, `reports/figures/04_*.png`, `models/` |

Hasil tiap sel sudah tersimpan, jadi notebook bisa dibaca langsung di GitHub tanpa dijalankan.

```bash
pip install -r requirements.txt
jupyter notebook
```

Untuk menjalankan ulang, buat dulu `news_raw.csv` sesuai petunjuk di [`data/raw/`](../data/raw/).
