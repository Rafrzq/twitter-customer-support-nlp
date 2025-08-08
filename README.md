# 🤖 Capstone Project: Analisis Tweet Pelanggan untuk Pengembangan AI Chatbot

## 📌 Deskripsi Singkat
Proyek ini menganalisis data percakapan antara pelanggan dan brand melalui Twitter (dataset TWCS).  
Tujuannya adalah untuk menemukan pola umum dalam keluhan pelanggan dan memberikan insight berbasis data untuk mengembangkan sistem AI chatbot menggunakan teknik Natural Language Processing (NLP).

---

## 🔍 Masalah Nyata yang Diangkat
Brand besar seperti SprintCare dan AppleSupport menerima ribuan tweet setiap harinya dari pelanggan. Namun, keterbatasan tim support manusia menyebabkan banyak pertanyaan tidak terjawab dengan cepat. Hal ini menurunkan kepuasan pelanggan dan meningkatkan churn rate. Oleh karena itu, proyek ini bertujuan menganalisis pola percakapan pelanggan dan memberikan rekomendasi berbasis AI untuk mempercepat layanan respons pelanggan.

---

## 🎯 Tujuan Proyek
- Mengetahui proporsi interaksi pelanggan vs brand
- Mengidentifikasi topik permasalahan yang sering muncul
- Menganalisis brand yang paling sering dihubungi
- Mengukur kecepatan waktu respon brand ke pelanggan
- Memberikan insight dan rekomendasi pengembangan AI chatbot

---

## 🧩 Dataset
- **Nama File**: `twcs.csv`
- **Sumber**: Customer Support Twitter Dataset (Cornell University)
- **Ukuran**: ~160MB setelah ekstraksi
- **Kolom Utama**:
  - `author_id`, `text`, `created_at`, `inbound`, `in_response_to_tweet_id`, dll.

---

## 📊 Analisis dan Visualisasi

### 1️⃣ Proporsi Tweet Pelanggan vs Brand
Mayoritas tweet berasal dari pelanggan → menandakan tingginya kebutuhan akan layanan otomatis (chatbot).

### 2️⃣ WordCloud – Topik Keluhan Umum
Topik yang sering muncul: `help`, `account`, `email`, `login`, `issue`, dst.  
Cocok untuk intent classification di NLP.

### 3️⃣ Brand yang Paling Sering Disebut
Tweet pelanggan paling banyak menyebut:
- `SprintCare`
- `AppleSupport`
- `comcastcares`

Ini bisa menjadi prioritas untuk pelatihan chatbot per brand.

### 4️⃣ Waktu Respon Brand
- Rata-rata respon: ~90–120 menit
- Median respon: ~50–60 menit
- Masih bisa ditingkatkan dengan AI chatbot (real-time)

---

## 🤖 Potensi AI/NLP

Dataset ini cocok untuk:

- **Intent Classification**: Mengenali maksud pertanyaan pelanggan
- **Summarization**: Meringkas percakapan panjang
- **Sentiment Analysis**: Mengukur emosi pelanggan (marah, netral, puas)

Model yang dapat digunakan:
- IBM Granite (LLM)
- IBM Watson Assistant
- Open-source model seperti Falcon, Mistral, dll.

---

## 💡 Rekomendasi
- Buat sistem AI chatbot untuk menjawab pertanyaan umum
- Latih model dengan data tweet pelanggan
- Uji sistem pada brand tertentu seperti SprintCare yang memiliki volume tinggi
- Optimalkan waktu respon dengan auto-reply berbasis NLP

---

## 👨‍💻 Tools & Teknologi
- Google Colab (Python + Pandas + Seaborn + Matplotlib)
- WordCloud Library
- Jupyter Markdown
- Dataset CSV (TWCS)

---

## 🏁 Kesimpulan
Dari analisis terhadap dataset Twitter Customer Support, dapat disimpulkan bahwa:

- Pelanggan mendominasi interaksi → potensi otomatisasi tinggi
- Topik yang sering muncul bersifat berulang → cocok untuk intent classification
- Brand besar seperti SprintCare, AppleSupport menerima volume tinggi → prioritas implementasi AI
- Waktu respon brand masih bervariasi → bisa ditingkatkan dengan chatbot

📌 Dataset ini sangat cocok untuk dijadikan dasar pelatihan model NLP seperti IBM Granite, Watson Assistant, atau solusi AI lainnya untuk meningkatkan layanan pelanggan secara signifikan.
