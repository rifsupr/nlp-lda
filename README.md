# LDA Topic Modeling - News Dataset Analysis

**Natural Language Processing (NLP)**

## Penjelasan Project

Project ini mengimplementasikan teknik **Latent Dirichlet Allocation (LDA)** untuk melakukan *Topic Modeling* pada kumpulan artikel berita. Topic Modeling adalah metode *unsupervised learning* yang digunakan untuk menemukan topik-topik tersembunyi yang mendasari sekumpulan dokumen teks.

Dalam project ini, terdapat dua implementasi utama:
1.  **Bahasa Indonesia**: Menggunakan dataset berita Indonesia tahun 2024.
2.  **Bahasa Inggris**: Menggunakan dataset berita dari BBC News.

Tujuannya adalah untuk mengelompokkan dokumen-dokumen berita ke dalam beberapa topik utama berdasarkan kemunculan kata kunci (*keywords*) yang paling representatif.

## Fitur Utama

-   **Text Preprocessing**: 
    -   *Case Folding*: Mengubah teks menjadi huruf kecil.
    -   *Cleaning*: Menghapus karakter khusus, angka, dan simbol.
    -   *Tokenizing*: Memecah kalimat menjadi kata-kata (token).
    -   *Filtering*: Menghapus kata umum yang tidak memiliki makna penting (*stopword removal*).
    -   *Stemming/Lemmatization*: Mengembalikan kata ke bentuk dasar (menggunakan **Sastrawi** untuk Bahasa Indonesia dan **NLTK WordNet** untuk Bahasa Inggris).
-   **LDA Modeling**: Membangun kamus (*dictionary*) dan korpus (*corpus*), lalu melatih model LDA menggunakan library `gensim`.
-   **Topic Extraction**: Menampilkan kata-kata kunci yang mendominasi setiap topik.
-   **Model Evaluation**: Mengukur kualitas topik menggunakan **Coherence Score (C_V)**.

## Library yang Diinstall

Project ini dikembangkan menggunakan **Python 3**. Anda perlu menginstall beberapa library berikut:

-   **pandas**: Untuk manipulasi dan analisis data.
-   **gensim**: Library utama untuk pemodelan topik LDA dan perhitungan coherence score.
-   **Sastrawi**: Untuk proses *stemming* teks Bahasa Indonesia.
-   **nltk**: Untuk proses *lemmatization* dan *stopword* teks Bahasa Inggris.

Perintah instalasi:
```bash
pip install pandas gensim Sastrawi nltk
```

## Penjelasan Dataset

Dataset disimpan di dalam folder `datasets/`:

1.  **`dataset_id.csv`**:
    -   Sumber: Indonesia News Dataset 2024 (Kaggle).
    -   Kolom yang digunakan: `Content`.
    -   Karakteristik: Berisi artikel berita lokal dengan kosakata yang beragam.

2.  **`dataset_en.csv`**:
    -   Sumber: BBC News.
    -   Kolom yang digunakan: `title` dan `description` (digabungkan untuk memperkaya konteks).
    -   Karakteristik: Berisi ringkasan berita internasional.

## Cara Menjalankan

### 1. Menjalankan Versi Bahasa Indonesia
Gunakan script ini untuk menganalisis topik berita Indonesia:
```bash
python main_id.py
```

### 2. Menjalankan Versi Bahasa Inggris
Gunakan script ini untuk menganalisis topik berita BBC:
```bash
python main_en.py
```

## Evaluasi Model (Coherence Score)

Kualitas model diukur menggunakan **Coherence Score**. Nilai ini menunjukkan seberapa konsisten kata-kata di dalam satu topik secara semantik. 
-   Semakin tinggi nilai coherence score (mendekati 1.0), maka topik yang dihasilkan semakin "masuk akal" dan mudah diinterpretasi oleh manusia.
-   Jika score rendah, mungkin diperlukan penyesuaian pada jumlah topik (`NUM_TOPICS`) atau perbaikan pada tahap *cleaning*.

## Struktur Project

```text
lda/
├── datasets/
│   ├── dataset_id.csv    # Dataset berita Indonesia
│   └── dataset_en.csv    # Dataset berita BBC
├── main_id.py            # Script utama untuk LDA Bahasa Indonesia
├── main_en.py            # Script utama untuk LDA Bahasa Inggris
└── README.md             # Dokumentasi project
```
