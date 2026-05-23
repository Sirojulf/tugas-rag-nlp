# 📘 RAG Parameter Exploration Assignment

Pada tugas ini kamu akan bereksperimen dengan **6 parameter utama Retrieval-Augmented Generation (RAG)** menggunakan **RAG Playground**.

### 🎯 Tujuan Pembelajaran

Kamu akan:

✅ Memahami **apa fungsi** masing-masing parameter RAG

✅ Mengamati **pengaruh** tuning terhadap kualitas jawaban vs kecepatan

✅ Belajar **trade-off** antara retrieval & generation

✅ Menulis **insight praktis** dari eksperimen yang kamu lakukan

> **Tools sudah disediakan.** Kamu **tidak perlu ngoding**, hanya ubah nilai parameter di file `app.py` & restart server.

### ⚠️ Notes Penting

- **Ikuti video di LMS jika kamu kebingungan.**
- **Sediakan penyimpanan at least 2GB**, akan ada download model yang cukup besar ke laptopmu.
- **Hapus proyek ini kalau sudah selesai**, biar laptop-mu tidak tercekik.
- **Ketika proyek ini sudah diisi & dikerjakan di bawah, upload ke GitHub.**

---

## ⚙️ Parameter yang Diuji

Semua parameter berikut dapat ditemukan di file `app.py`:

```python
# Buka app.py, cari bagian KONFIGURASI INTI
CHUNK_SIZE = 300
TOP_K_INITIAL = 20
FINAL_TOP_M = 5
USE_RERANKER = True
TEMPERATURE = 0.2
GROQ_MODEL = "llama-3.1-8b-instant"
```

---

### 📏 1. CHUNK_SIZE

```python
CHUNK_SIZE = 300  # ubah angka ini
```

**Apa itu CHUNK_SIZE?**

Saat dokumen PDF diupload, teksnya dipotong-potong menjadi bagian kecil (chunk) agar bisa diproses dan dicari. `CHUNK_SIZE` menentukan berapa banyak **kata** per potongan.

**Fungsi:** *(Jelaskan dengan kata-katamu sendiri apa fungsi dari CHUNK_SIZE)*

> Jawab: CHUNK_SIZE digunakan untuk menentukan ukuran tiap potongan teks saat dokumen dipecah menjadi potongan potongan kecil.

**Pengaruhnya:**

| Range Nilai | Efek |
| --- | --- |
| **Kecil (100–200)** | Presisi tinggi karena setiap chunk fokus pada topik yang spesifik tapi konteks sering kepotong sehingga jawaban bisa kurang lengkap sehingga cocok untuk pertanyaan singkat. |
| **Sedang (250–400)** ⭐ Recommended | Keseimbangan antara presisi dan kelengkapan konteks karena ukuran chunk cukup besar untuk menyimpan ide dan tetap fokus sehingga keputusan tetap akurat|
| **Besar (500–1000)** | Konteks sangat lengkap dalam 1 chunk tapi relevansi pencarian menurun karena 1 chunk bisa berisi banyak topik sekaligus |

**Pertanyaan Refleksi:**

* Chunk besar atau kecil yang lebih tepat untuk dokumen yang kamu tes? Mengapa?
  > Jawab: Chunk kecil karena dokumen yang saya upload hanya mengandung perjelasan singkat tiap topik sehingga chunk kecil sudah cukup dan hasil jawabanya juga sesuai dengan topik yang saya tanyakan serta juga diberikan konteksnya juga 

* Apa yang terjadi kalau jawaban terasa "terpotong" atau kurang konteks? Parameter mana yang harus diubah?
  > Jawab: Jawaban terpotong karena CHUNK_SIZE nya terlalu kecil solusinya yaitu dengan memperbesar CHUNK_SIZE nya.

---

### 🔍 2. TOP_K_INITIAL

```python
TOP_K_INITIAL = 20
```

**Apa itu TOP_K_INITIAL?**

Setelah pertanyaan diubah jadi vektor, sistem mencari chunk yang paling mirip. `TOP_K_INITIAL` menentukan berapa banyak **kandidat awal** yang diambil dari hasil pencarian vektor sebelum di-filter/rerank.

**Fungsi:** *(Jelaskan dengan kata-katamu sendiri apa fungsi dari TOP_K_INITIAL)*

> Jawab: TOP_K_INITIAL berfungsi untuk menangkap berapa banyak chunk yang paling mirip. Semakin besar nilainya, semakin luas pool kandidat yang dievaluasi, sehingga peluang menemukan chunk paling relevan meningkat.

**Pengaruhnya:**

| Range Nilai | Efek |
| --- | --- |
| **Kecil (5–10)** | Kecepatan retrieval tinggi karena sedikit kandidat yang diproses, tapi recall rendah  dengan risiko melewatkan chunk yang sebenarnya. |
| **Sedang (15–25)** ⭐ Recommended | Memberi cukup ruang bagi reranker untuk menemukan chunk yang relevan tapi awalnya berada di peringkat menengah dengan tetap menjaga waktu proses supaya tidak terlalu lama. |
| **Besar (30–50)** | Recall tinggi karena hampir semua chunk relevan tertangkap  tetapi prosesnya jadi lebih lama dan komputasi berat.|

> 💡 **Catatan:** Nilai ini hanya berpengaruh signifikan jika `USE_RERANKER = True`. Tanpa reranker, yang dipakai langsung hanya `FINAL_TOP_M` teratas.

**Pertanyaan Refleksi:**

* Apakah top-k kecil (5–10) cukup untuk dataset kamu? Jelaskan alasannya.
  > Jawab: Cukup karena dokumen yang saya upload kecil hanya 2 halaman sehingga total chunk yang ada juga sedikit.

* Apa hubungan antara `TOP_K_INITIAL` dan `USE_RERANKER`?
  > Jawab: `TOP_K_INITIAL` menyaring kandidat awal dari vector database berdasarkan cosine similarity  dan USE_RERANKER` mengurutkan ulang kandidat tersebut dengan model Cross-Encoder.

---

### 📋 3. FINAL_TOP_M

```python
FINAL_TOP_M = 5
```

**Apa itu FINAL_TOP_M?**

Dari sekian banyak kandidat yang ditemukan, hanya **M teratas** (setelah reranking) yang dikirim ke LLM sebagai konteks untuk menjawab pertanyaan.

**Fungsi:** *(Jelaskan dengan kata-katamu sendiri apa fungsi dari FINAL_TOP_M)*

> Jawab: FINAL_TOP_M berfungsi sebagai filter akhir yang menentukan berapa banyak chunk hasil reranking yang benar-benar dikirim ke LLM sebagai konteks untuk menjawab pertanyaan.

**Pengaruhnya:**

| Range Nilai | Efek |
| --- | --- |
| **Sedikit (2–3)** | Jawaban sangat fokus dan latency rendah karena token input ke LLM sedikit, tapi berisiko melewatkan konteks pendukung yang penting. |
| **Sedang (4–6)** ⭐ Recommended | Memberi LLM cukup konteks pendukung tanpa memberikan banyak informasi yang tidak relevan |
| **Banyak (7–10)** | Konteks lengkap maksimal, tapi LLM bisa bingung karena menyaring noise dari chunk yang kurang relevan |

> 💡 **Catatan:** Semakin banyak konteks = semakin banyak token yang dikirim ke LLM = latency lebih tinggi. Jaga agar tetap efisien.

**Pertanyaan Refleksi:**

* Benarkah "semakin banyak konteks semakin bagus"? Jelaskan berdasarkan eksperimenmu.
  > Jawab: Tidak juga. Saya coba FINAL_TOP_M = 10 hasil jawabannya sesuai tapi konteks yang ditemukan antara satu sama lainnya tidak nyambung.

* Apa yang terjadi kalau konteks yang dikirim ke LLM saling bertentangan?
  > Jawab: LLM memberi jawaban yang ambigu.

---

### 🎯 4. USE_RERANKER

```python
USE_RERANKER = True  # atau False
```

**Apa itu Reranker?**

Reranker adalah model tambahan (Cross-Encoder) yang mengevaluasi ulang pasangan `[pertanyaan, chunk]` untuk mengurutkan relevansi lebih akurat daripada hanya cosine similarity biasa.

**Fungsi:** *(Jelaskan dengan kata-katamu sendiri apa fungsi dari USE_RERANKER)*

> Jawab: USE_RERANKER berfungsi mengaktifkan/menonaktifkan tahap reranking yaitu proses pengurutan ulang chunk kandidat menggunakan model Cross-Encoder.

**Pengaruhnya:**

| Mode | Efek |
| --- | --- |
| `True` | Presisi dan relevansi konteks meningkat tetapi latency naik karena model Cross-Encoder memiliki komputasi lebih berat.  |
| `False` | Pipeline jadi lebih cepat dan ringan tapi relevansi bisa turun |

> 💡 **Catatan:** Untuk dokumen teknis atau pertanyaan yang ambigu, reranker sangat membantu. Untuk kecepatan maksimal, matikan.

**Pertanyaan Refleksi:**

* Pada query jenis apa reranker paling terasa manfaatnya? Berikan contoh.
  > Jawab: reranker paling terasa manfaatnya pada query yang melibatkan perbandingan konsep contohnya pada dokumen yang saya upload tentang panduan dasar pemrogaman golang tentang "apa beda Goroutines dan Channels?"  tanpa reranker sistem hanya mengambil chunk yang menyebut salah satu istilah sedangkan dengan reranker chunk yang membahas keduanya secara bersamaan.

* Berapa kira-kira tambahan latency saat reranker dinyalakan di eksperimenmu?
  > Jawab: Saat tes PDF  2 halaman ini dengan TOP_K_INITIAL=20, tambahan latency dari reranker sekitar +- 1 - 2 detik. 

---

### 🌡️ 5. TEMPERATURE

```python
TEMPERATURE = 0.2  # range: 0.0 - 1.0
```

**Apa itu Temperature?**

Temperature mengatur distribusi probabilitas saat LLM memilih kata berikutnya. Semakin rendah, semakin "pasti" dan konsisten jawabannya.

**Fungsi:** *(Jelaskan dengan kata-katamu sendiri apa fungsi dari TEMPERATURE)*

> Jawab: TEMPERATURE berfungsi mengatur tingkat keacakan LLM saat memilih kata berikutnya.

**Pengaruhnya:**

| Range Nilai | Efek |
| --- | --- |
| **0.0–0.2** ⭐ Recommended untuk RAG | Jawaban sangat konsisten dan faktual serta LLM mengikuti konteks dokumen dengan ketat. |
| **0.3–0.5** | Jawaban cukup faktual tapi ada variasi gaya bahasa |
| **0.6–0.8** | Jawaban lebih kreatif tetapi mulai melenceng dari konteks dokumen|
| **0.9–1.0** | Sangat acak dan ada resiko halusinasi mungkin cocok untuk mendongeng |

> ⚠️ **Catatan:** Untuk RAG (jawaban berdasarkan dokumen), gunakan temperature rendah (0.1–0.3) agar jawaban tetap *grounded* pada konteks yang diberikan.

**Pertanyaan Refleksi:**

* Untuk QA berbasis dokumen perusahaan, temperatur ideal berapa? Jelaskan alasannya.
  > Jawab: Temperature yang cocok untuk dokumen perusahaan adalah 0.0 - 0.2 karena dokumen perusahaan memiliki sifat yang bersifat strict sehingga perlu jawaban yang sangat konsisten dan sesuai dengan isi dokumen tersebut supaya jawaban konsisten. 

* Apa yang terjadi pada jawaban saat kamu naikkan temperature ke 0.9?
  > Jawab: LLM bisa mulai menambahkan detail yang tidak ada di dokumen.

---

### 🤖 6. GROQ_MODEL

```python
GROQ_MODEL = "llama-3.1-8b-instant"  # model default
```

**Model lain yang bisa dicoba:**

```python
# Ganti value GROQ_MODEL ke salah satu di bawah:
GROQ_MODEL = "openai/gpt-oss-120b"
GROQ_MODEL = "llama-3.3-70b-versatile"
```

**Apa bedanya tiap model?**

Setiap model punya ukuran parameter dan kemampuan yang berbeda. Isi tabel di bawah berdasarkan eksperimenmu:

| Model | Ukuran | Pengaruh terhadap Kecepatan & Kualitas |
| --- | --- | --- |
| `llama-3.1-8b-instant` (Default) | 8B parameter | Sangat cepat. Untuk dokumen yang saya unggah sudah mampu menjawab pertanyaan seperti "kapan Golang dirilis?" atau "apa itu Goroutines?" hasilnya faktual tetapi jawabannya cenderung pendek dan kurang menjelaskan kaitan antar konsep. Cocok untuk development & testing parameter   |
| `openai/gpt-oss-120b` | 120B parameter | Paling lambat. Untuk pertanyaan analitis pada PDF Golang seperti "bandingkan Goroutines dengan thread konvensional", model ini memberi jawaban yang sangat terstruktur. Cocok untuk dokumen teknis kompleks  |
| `llama-3.3-70b-versatile` | 70B parameter | Latency cukup cepat serta kualitas jauh lebih baik dari 8B, jawabannya lebih lengkap dan kontekstual bisa untuk production|

> 💡 **Tips:** Mulai dengan `llama-3.1-8b-instant` untuk development. Saat butuh akurasi tinggi, switch ke `llama-3.3-70b-versatile` atau `openai/gpt-oss-120b`.

**Pertanyaan Refleksi:**

* Apakah peningkatan kualitas jawaban dari model besar sebanding dengan penambahan waktu? Jelaskan.
  > Jawab: Tergantung jenis pertanyaan. Untuk pertanyaan faktual sederhana model 8B sudah memberi jawaban yang akurat dan cepat, sehinggan upgrade ke 70B/120B tidak sebanding dengan tambahan latency. Tetapi untuk pertanyaan reasoning atau dalam konteks ini perbandingan model 70B/120B memberi jawaban yang jauh lebih terstruktur.

* Model mana yang paling cocok untuk use-case dokumenmu? Mengapa?
  > Jawab: Untuk PDF yang saya upload ini model llama-3.1-8b-instant sudah paling cocok karena dokumen pendek dan straightforward jadi sebagian besar pertanyaan terjawab baik tanpa butuh reasoning kompleks. Kecepatan responsnya membuat eksperimen ulang dengan parameter berbeda jadi enak dan hemat kuota API Groq.

---

## ⚙️ Parameter Tambahan (Non-Tunable)

Parameter ini sudah di-set optimal. Ubah hanya jika paham dampaknya.

```python
CHUNK_OVERLAP = 60     # overlap antar chunk (kata)
SCORE_THRESHOLD = 0.30 # skor minimum cosine similarity
```

**Penjelasan:**

| Parameter | Nilai Default | Fungsi |
| --- | --- | --- |
| `CHUNK_OVERLAP` | 60 | Berfungsi menjaga kontinuitas konteks antar chunk dengan menumpang-tindih 60 kata di akhir chunk sebelumnya dengan awal chunk berikutnya. Tujuannya agar kalimat penting yang berada di batas chunk tidak terpotong dan kehilangan makna. Terlalu besar mengakibatkan banyak chunk duplikat, vector DB membengkak, waktu retrieval naik. Terlalu kecil  berisiko informasi teknis terpotong di batas chunk. |
| `SCORE_THRESHOLD` | 0.30 | Berfungsi sebagai filter minimum cosine similarity. Dinaikkan jika dokumen punya banyak topik berbeda dan ingin retrieval lebih ketat sementara diturunkan jika pertanyaan sering "no result" padahal jawabannya ada di dokumen.  |

---

## 📝 Tips Eksperimen

* Pakai PDF minimal 1 halaman, maksimal 10 halaman, biar gak berat
* Coba berbagai jenis pertanyaan: **definisi**, **konteks**, dan **reasoning**
* Catat kapan sistem salah & mengapa
* Ubah **satu parameter pada satu waktu** agar bisa melihat pengaruhnya secara jelas
* Prioritaskan kualitas insight dalam laporan

---

## 🔗 Referensi

* Dokumentasi lengkap parameter: buka `docs.html` di browser atau akses via menu **📖 Dokumentasi** di RAG Playground
* Source code: `app.py` — semua parameter ada di bagian `KONFIGURASI INTI`
