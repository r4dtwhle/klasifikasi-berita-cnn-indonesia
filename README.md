# Klasifikasi Kategori Berita CNN Indonesia

Final project Text Mining: klasifikasi teks berita berbahasa Indonesia ke 6 kategori
(Nasional, Internasional, Ekonomi, Olahraga, Teknologi, Hiburan) dengan prototipe Streamlit.

**Coba aplikasinya:** https://klasifikasi-berita-cnn-indonesia-crfvp5z5fclexdhxgfvtay.streamlit.app/

Tempel teks berita atau unggah berkas `.txt` / `.csv`, lalu aplikasi menampilkan kategori, probabilitas,
dan kata yang mendorong prediksi. Tidak perlu memasang apa pun.

## Dataset
- **Sumber:** scraping mandiri dari https://www.cnnindonesia.com (robots.txt: `User-agent: * Allow: /`)
- **Metode:** halaman indeks per kanal per tanggal (`/{kanal}/indeks/{id}?date=YYYY/MM/DD`) → halaman artikel
- **Periode:** 1 Januari – 30 November 2026
- **Label:** kanal/rubrik berita
- **Jumlah:** 8.788 artikel hasil scraping → 8.754 setelah cleaning dan penghapusan duplikat
- Script: `src/scraper.py`

> Teks lengkap artikel **tidak disertakan** di repositori ini karena hak ciptanya milik CNN Indonesia
> (dan ukurannya ±95 MB). Yang disertakan adalah `data/raw/urls.csv` (daftar 9.597 URL beserta kategori
> dan tanggal indeks) serta `data/processed/log_cleaning.csv`. Untuk membuat ulang dataset:
> `python src/scraper.py articles` (memakai `urls.csv` yang sudah ada), lalu jalankan notebook 03.

## Hasil utama
| Skenario | Konfigurasi terbaik | F1-macro (data uji) |
|---|---|---|
| 1 Preprocessing | tanpa stopword removal & stemming | 0,9419 |
| 2 Ekstraksi fitur | TF-IDF unigram | 0,9418 |
| 3 Algoritma | Linear SVM | 0,9417 |
| 4 Input & rasio | judul + isi, 90:10 | 0,9472 |
| 5 Tuning | Linear SVM, C=5, TF-IDF uni+bigram, min_df=2 | **0,9447** (accuracy 0,9446) |

## Struktur
Setiap folder punya README sendiri yang menjelaskan isinya.

| Folder | Isi |
|---|---|
| [`app/`](app/) | Prototipe Streamlit |
| [`data/`](data/) | Data mentah, hasil *preprocessing*, dan ringkasan untuk aplikasi |
| [`models/`](models/) | Model final dan metadatanya |
| [`notebooks/`](notebooks/) | EDA, *preprocessing*, dan lima skenario pengujian |
| [`reports/`](reports/) | Grafik dan tabel hasil pengujian |
| [`src/`](src/) | *Scraper* dan modul *preprocessing* |
| [`.streamlit/`](.streamlit/) | Tema aplikasi |

## Cara menjalankan
Pakai Python 3.12.

### Aplikasi saja
Model dan data pendukungnya sudah ada di repo, jadi aplikasi bisa langsung dijalankan.

```bash
python -m venv .venv
.venv\Scripts\activate            # Windows
pip install -r app/requirements.txt
streamlit run app/streamlit_app.py
```

### Seluruh proses dari awal
```bash
pip install -r requirements.txt
python src/scraper.py all --start 2026-01-01 --end 2026-11-30 --per-category 1600
# lalu jalankan notebook berurutan: 02_eda, 03_preprocessing, 04_modeling_skenario
```

## Skenario pengujian
1. Variasi preprocessing (stopword removal / stemming)
2. Metode ekstraksi fitur (BoW, TF-IDF, Word2Vec, LSA)
3. Perbandingan algoritma (Naive Bayes, Logistic Regression, Linear SVM)
4. Input judul saja vs judul + isi × rasio data latih:uji
5. Hyperparameter tuning (GridSearchCV)

## Tim
Kelompok 2, Kelas A, mata kuliah Text Mining (SD234506), Sains Data, Institut Teknologi Sepuluh Nopember.

- **Anggota:** Dewa Putra Yuda, Raditya Mahaputra, George Eldzen Edison, Dimas Rizki Gemilang Bajuri
- **Dosen:** Dr. Dra. Kartika Fithriasari, M.Si.; Dini Adni Navastara, S.Kom., M.Sc.; Nurul Fajrin Ariyani, S.Kom., M.Sc.
- **Asisten dosen:** Quinn Maxine Lee; Kasih Kristanti Novianto

## Atribusi
- Stemmer & stopword Bahasa Indonesia: [Sastrawi](https://github.com/sastrawi/sastrawi) (PySastrawi)
- Library: scikit-learn, pandas, BeautifulSoup, gensim, Streamlit, Altair
- Data berita © CNN Indonesia, digunakan hanya untuk keperluan akademik.
