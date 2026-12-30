# Klasifikasi Kategori Berita Berbahasa Indonesia dari CNN Indonesia Menggunakan TF-IDF dan Linear SVM

Proyek ini membangun dan menguji model yang mengelompokkan berita berbahasa Indonesia ke dalam enam kategori: Nasional, Internasional, Ekonomi, Olahraga, Teknologi, dan Hiburan. Hasilnya disajikan dalam prototipe Streamlit yang dapat dicoba langsung.

**Coba aplikasinya:** https://klasifikasi-berita-cnn-indonesia-crfvp5z5fclexdhxgfvtay.streamlit.app/

***FINAL PROJECT* TEXT MINING (SD234506)**  
**Program studi**: Sarjana Sains Data, Departemen Statistika, Institut Teknologi Sepuluh Nopember (ITS)  
**Semester**: Gasal 2026/2027  
**Kelompok**: 2, Kelas A

**Dosen pengampu**: Dr. Dra. Kartika Fithriasari, M.Si.; Dini Adni Navastara, S.Kom., M.Sc.; Nurul Fajrin Ariyani, S.Kom., M.Sc.  
**Asisten dosen**: Quinn Maxine Lee; Kasih Kristanti Novianto

**Anggota kelompok**

| No. | Nama | Tahapan | Skenario |
|---|---|---|---|
| 1 | Dewa Putra Yuda | Evaluasi dan analisis hasil | 4 dan 5 |
| 2 | Raditya Mahaputra | Representasi teks dan ekstraksi fitur | 2 |
| 3 | George Eldzen Edison | Pengumpulan data dan *preprocessing* | 1 |
| 4 | Dimas Rizki Gemilang Bajuri | Pemodelan dan prototipe Streamlit | 3 |

## Tujuan Proyek

Portal berita menerbitkan banyak artikel setiap hari. Pelabelan rubrik secara manual memakan waktu dan rentan terhadap inkonsistensi. Proyek ini mencari komponen *pipeline* yang benar-benar menaikkan kinerja klasifikasi otomatis.

Rumusan masalah:

1. Bagaimana membangun model klasifikasi kategori berita berbahasa Indonesia dari data *scraping* CNN Indonesia?
2. Bagaimana pengaruh *stopword removal* dan *stemming* terhadap kinerja model?
3. Metode ekstraksi fitur dan algoritma klasifikasi mana yang memberikan kinerja terbaik?
4. Seberapa besar pengaruh bagian teks yang digunakan serta rasio data latih dan uji?
5. Berapa kinerja model terbaik setelah *hyperparameter tuning*?

### Temuan Utama

1. **Model final mencapai F1-macro 94,47% dan *accuracy* 94,46%** pada 1.751 artikel uji.
2. ***Stopword removal* dan *stemming* tidak menaikkan akurasi.** Teks tanpa keduanya justru 0,70 poin lebih baik, tetapi *preprocessing* memangkas jumlah fitur sebesar 22%.
3. **Isi berita sangat penting.** Judul dan isi menaikkan F1-macro sebesar 5 sampai 7 poin dibandingkan judul saja.
4. **Nasional dan Ekonomi paling sering tertukar** (17 dan 16 artikel) karena rubrik keduanya beririsan.
5. **Model belajar dari topik, bukan dari nama media.** Setelah nama media dihapus, F1-macro hampir tidak berubah: dari 0,9441 menjadi 0,9447.

### Hasil Pengujian

Setiap skenario mengubah satu komponen, sedangkan komponen lain tetap.

| Skenario | Yang dibandingkan | Terbaik | F1-macro (data uji) |
|---|---|---|---|
| 1 | Empat variasi *preprocessing* | Tanpa *stopword removal* dan *stemming* | 0,9419 |
| 2 | BoW, TF-IDF, Word2Vec, LSA | TF-IDF *unigram* | 0,9418 |
| 3 | Multinomial NB, Logistic Regression, Linear SVM | Linear SVM | 0,9417 |
| 4 | Judul saja atau judul dan isi, tiga rasio data | Judul dan isi, rasio 90:10 | 0,9472 |
| 5 | 32 kombinasi parameter Linear SVM | C = 5, TF-IDF *unigram* dan *bigram*, min_df = 2, *sublinear TF* | **0,9447** |

- **Metrik utama:** F1-macro, yaitu rata-rata F1 semua kelas dengan bobot sama.
- **Pembagian data:** 80:20 *stratified* dengan `random_state = 42` (7.003 artikel latih dan 1.751 artikel uji), kecuali pada Skenario 4.
- **Skor Skenario 4 tidak setara dengan skenario lain** karena data uji pada rasio 90:10 hanya 876 artikel.
- **Sumber angka:** tabel lengkap ada di [`reports/results/`](reports/results/README.md).

### Batasan

- Data hanya berasal dari satu portal sehingga model mungkin bergantung pada gaya satu redaksi.
- Setiap artikel hanya memiliki satu label, yaitu kanal tempat artikel terbit, meskipun sebagian berita cocok untuk dua rubrik.
- Model selalu memilih salah satu dari enam kategori, termasuk untuk teks yang bukan berita.
- Prototipe memakai model yang dikalibrasi agar dapat menampilkan probabilitas. F1-macro model ini 0,9394.

## Alur Kerja

```
cnnindonesia.com
      │  src/scraper.py
      ▼
data/raw/  (8.788 artikel mentah)
      │  notebooks/03_preprocessing.ipynb, src/preprocess.py
      ▼
data/processed/  (8.754 artikel bersih)
      │  notebooks/04_modeling_skenario.ipynb
      ▼
models/ dan reports/  (model final, tabel, dan grafik)
      │  app/streamlit_app.py
      ▼
Prototipe Streamlit
```

Rincian tiap bagian: [`app/`](app/README.md) · [`data/`](data/README.md) · [`models/`](models/README.md) · [`notebooks/`](notebooks/README.md) · [`reports/`](reports/README.md) · [`src/`](src/README.md).

## Sumber Data

| Aspek | Keterangan |
|---|---|
| Sumber | [CNN Indonesia](https://www.cnnindonesia.com); `robots.txt` mengizinkan semua *user-agent* (`Allow: /`) |
| Metode | *Scraping* mandiri dari halaman indeks tiap kanal per tanggal, lalu halaman artikelnya |
| Periode | 1 Januari–30 November 2026 |
| Label | Kanal tempat artikel terbit |
| Jumlah | 9.597 URL, 8.788 artikel mentah, 8.754 artikel setelah pembersihan |

**Teks lengkap artikel tidak disertakan** karena hak ciptanya milik CNN Indonesia dan ukurannya sekitar 95 MB. Daftar URL tersedia di [`data/raw/urls.csv`](data/raw/urls.csv) sehingga *dataset* dapat dibuat ulang.

## *Notebook*

| *Notebook* | Isi |
|---|---|
| [`02_eda.ipynb`](notebooks/02_eda.ipynb) | Eksplorasi data mentah |
| [`03_preprocessing.ipynb`](notebooks/03_preprocessing.ipynb) | Pembersihan data dan empat varian *preprocessing* |
| [`04_modeling_skenario.ipynb`](notebooks/04_modeling_skenario.ipynb) | Lima skenario pengujian, evaluasi, dan penyimpanan model |

## Cara Menjalankan

Kebutuhan: Git dan **Python 3.12**. Model dan ringkasan data sudah ada di repositori sehingga aplikasi bisa langsung dijalankan.

1. **Unduh repositori:**
```bash
git clone https://github.com/r4dtwhle/klasifikasi-berita-cnn-indonesia.git
cd klasifikasi-berita-cnn-indonesia
```

2. **Pasang pustaka:**
```bash
python -m venv .venv
.venv\Scripts\activate            # Windows
source .venv/bin/activate         # Mac atau Linux
python -m pip install -r app/requirements.txt
```

3. **Jalankan aplikasi:**
```bash
streamlit run app/streamlit_app.py
```

### Mengulang Seluruh Proses

```bash
python -m pip install -r requirements.txt
python src/scraper.py articles --workers 3
```

Setelah itu, jalankan *notebook* secara berurutan: `02_eda`, `03_preprocessing`, lalu `04_modeling_skenario`.

## Struktur Direktori

```
klasifikasi-berita-cnn-indonesia/
├── README.md             # berkas ini
├── requirements.txt      # pustaka untuk scraping dan notebook
├── .streamlit/           # tema aplikasi
├── app/                  # prototipe Streamlit
├── data/
│   ├── raw/              # daftar URL hasil scraping
│   ├── processed/        # catatan pembersihan dan cache stemming
│   └── summary/          # ringkasan data untuk aplikasi
├── models/               # model final dan metadatanya
├── notebooks/            # eksplorasi, preprocessing, dan pemodelan
├── reports/
│   ├── figures/          # grafik
│   └── results/          # tabel hasil pengujian
└── src/                  # scraper dan modul preprocessing
```

## Lisensi dan Atribusi

- **Kode:** belum memiliki lisensi khusus.
- **Data berita:** hak cipta CNN Indonesia, digunakan hanya untuk keperluan akademik. Aplikasi ini bukan situs resmi dan tidak berafiliasi dengan CNN Indonesia.
- **Pustaka utama:** scikit-learn, Sastrawi, gensim, pandas, BeautifulSoup, Streamlit, dan Altair.

## Pernyataan Penggunaan AI

Claude (Anthropic) digunakan sebagai alat bantu, antara lain untuk tema aplikasi, README, laporan, dan presentasi. Kelompok bertanggung jawab penuh atas seluruh isi repositori ini.

---

*Repositori ini disusun untuk* final project *mata kuliah Text Mining.*
