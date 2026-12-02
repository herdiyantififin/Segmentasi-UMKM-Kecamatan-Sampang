# Segmentasi UMKM di Kecamatan Sampang Menggunakan CLARA dengan Seleksi Fitur Berbasis Entropy

Repository ini berisi implementasi program dari skripsi **"Segmentasi UMKM di Kecamatan Sampang Menggunakan Metode Clustering Large Applications (CLARA) dengan Seleksi Fitur Berbasis Entropy"**, Program Studi S1 Sistem Informasi, Fakultas Teknik, Universitas Trunojoyo Madura (2026).

Program ini mengelompokkan UMKM ke dalam segmen berdasarkan karakteristik usahanya. Metode yang dipakai adalah **CLARA** dengan **jarak Gower** untuk menangani data campuran (numerik dan kategorikal). **Entropy Weight Method (EWM)** dipakai untuk membobot dan menyeleksi fitur. Hasilnya dapat dijalankan melalui prototipe aplikasi web berbasis **Streamlit**.

---

## Tampilan Aplikasi

![Hasil clustering](assets/hasil-clustering.png)

![Visualisasi evaluasi](assets/visualisasi-evaluasi.png)

---

## Ringkasan

| | |
|---|---|
| **Tujuan** | Meningkatkan kualitas segmentasi UMKM dengan pembobotan dan seleksi fitur berbasis Entropy |
| **Metode** | CLARA + Gower distance + Entropy Weight Method (EWM) + seleksi fitur Top-N |
| **Evaluasi** | Silhouette Coefficient (SC) dan Davies-Bouldin Index (DBI) |
| **Data** | 1.049 UMKM di Kecamatan Sampang (setelah penghapusan 7 data duplikat) |
| **Hasil terbaik** | CLARA Top-4, k = 4: **SC 0,5588** dan **DBI 0,6181** |
| **Kerangka kerja** | CRISP-DM |
| **Antarmuka** | Streamlit |

---

## Latar Belakang Singkat

Segmentasi UMKM sering dilakukan secara sederhana, misalnya hanya berdasarkan aset atau omzet. Cara ini belum mempertimbangkan banyak variabel sekaligus. Data UMKM juga bersifat campuran (angka dan kategori), dan pada clustering biasa seluruh variabel dianggap sama penting. Penelitian ini mengatasi dua hal tersebut dengan:

1. **Jarak Gower** agar data numerik dan kategorikal dapat dihitung bersama.
2. **Entropy Weight Method** untuk menentukan bobot setiap variabel secara objektif berdasarkan variasi informasinya, lalu memilih fitur terbaik (Top-N).

---

## Fitur Aplikasi (Streamlit)

Prototipe aplikasi mengintegrasikan seluruh tahapan penelitian:

- Unggah dataset UMKM (format Excel atau CSV) dan pratinjau data.
- Preprocessing otomatis: pembersihan data, encoding, penanganan outlier (IQR), dan normalisasi Min-Max.
- Evaluasi **CLARA baseline** untuk k = 2 sampai 8 dan penentuan jumlah cluster optimal (`k_best`).
- Perhitungan bobot fitur dengan **EWM** beserta visualisasi.
- Clustering **CLARA berbobot** (Gower berbobot).
- Clustering dengan **seleksi fitur Top-N** (N = 8 sampai 3).
- Perbandingan hasil seluruh skenario dalam tabel dan grafik.
- **Prediksi cluster untuk UMKM baru** berdasarkan jumlah tenaga kerja, kapasitas produksi, omzet, dan aset, lengkap dengan jarak ke medoid, deskripsi kategori cluster, dan karakteristik rata-rata cluster.

---

## Metodologi

Penelitian mengikuti alur **CRISP-DM**: Business Understanding, Data Understanding, Data Preparation, Modeling, Evaluation, dan Deployment.

### 1. Data

- Sumber data: Dinas Koperasi, Perindustrian, dan Perdagangan (Koperindag) Kabupaten Sampang.
- Dataset awal berisi **1.056 UMKM** dengan 13 atribut. Setelah 7 data duplikat dihapus, tersisa **1.049 UMKM**. Tidak ditemukan *missing value*.
- **8 variabel** digunakan untuk clustering:

| Variabel | Tipe |
|---|---|
| Omzet per tahun | Numerik |
| Aset | Numerik |
| Jumlah tenaga kerja | Numerik |
| Kapasitas produksi per tahun | Numerik |
| Legalitas usaha (NIB/SKU) | Kategorikal |
| Penggunaan media sosial | Kategorikal |
| Pemanfaatan marketplace | Kategorikal |
| Kepemilikan lahan | Kategorikal |

### 2. Preprocessing

1. Penghapusan data duplikat.
2. Encoding variabel kategorikal.
3. Penanganan outlier pada variabel numerik dengan **IQR capping (winsorization)**: nilai di luar batas `Q1 - 1,5 x IQR` dan `Q3 + 1,5 x IQR` dibatasi ke batas tersebut tanpa menghapus data.
4. Normalisasi **Min-Max**.

### 3. Pemodelan (tiga skenario)

1. **CLARA baseline**: CLARA dengan jarak Gower biasa, diuji untuk k = 2 sampai 8. Nilai `k_best` dipilih berdasarkan SC dan DBI, lalu dipakai tetap pada semua skenario berikutnya.
2. **CLARA berbobot (weighted)**: bobot fitur dari EWM dimasukkan ke perhitungan jarak Gower.
3. **CLARA Top-N**: hanya N fitur dengan bobot EWM tertinggi yang dipakai (N = 8, 7, 6, 5, 4, 3). Bobot dinormalisasi ulang agar totalnya satu.

### 4. Evaluasi

- **Silhouette Coefficient (SC)**: semakin tinggi semakin baik.
- **Davies-Bouldin Index (DBI)**: semakin rendah semakin baik.

---

## Hasil

### 1. Jumlah cluster optimal (CLARA baseline)

| k | Silhouette | DBI |
|---|---|---|
| 2 | 0,3086 | 2,0058 |
| 3 | 0,3916 | 1,4331 |
| **4** | **0,4183** | **1,2393** |
| 5 | 0,3418 | 1,4411 |
| 6 | 0,3207 | 1,4276 |
| 7 | 0,3318 | 1,6370 |
| 8 | 0,3002 | 1,3821 |

SC tertinggi dan DBI terendah sama-sama terjadi pada **k = 4**, sehingga `k_best = 4`.

### 2. Bobot fitur (Entropy Weight Method)

| Peringkat | Fitur | Bobot |
|---|---|---|
| 1 | Kapasitas produksi per tahun | 0,2424 |
| 2 | Aset | 0,1744 |
| 3 | Omzet per tahun | 0,1719 |
| 4 | Jumlah tenaga kerja | 0,1672 |
| 5 | Marketplace | 0,1165 |
| 6 | Kepemilikan lahan | 0,0584 |
| 7 | Media sosial | 0,0524 |
| 8 | NIB/SKU | 0,0169 |

Variabel ekonomi dan operasional (kapasitas produksi, aset, omzet, tenaga kerja) paling berpengaruh dalam membedakan UMKM. Variabel kategorikal berkontribusi lebih kecil.

### 3. CLARA berbobot (k = 4)

| k | Silhouette | DBI |
|---|---|---|
| 2 | 0,4070 | 0,8426 |
| 3 | 0,4589 | 1,0757 |
| **4** | **0,4637** | **0,9258** |
| 5 | 0,3574 | 1,3356 |
| 6 | 0,3452 | 1,1965 |
| 7 | 0,3160 | 1,4169 |
| 8 | 0,3347 | 1,4981 |

### 4. Seleksi fitur Top-N (k = 4)

| Skenario | Jumlah fitur | Fitur | Silhouette | DBI |
|---|---|---|---|---|
| CLARA Top-8 | 8 | Semua fitur | 0,4637 | 0,9258 |
| CLARA Top-7 | 7 | Tanpa NIB/SKU | 0,4653 | 0,9141 |
| CLARA Top-6 | 6 | Tanpa NIB/SKU dan media sosial | 0,4802 | 0,8681 |
| CLARA Top-5 | 5 | Variabel utama + marketplace | 0,5070 | 0,9295 |
| **CLARA Top-4** | **4** | **Kapasitas produksi, omzet, aset, tenaga kerja** | **0,5588** | **0,6181** |
| CLARA Top-3 | 3 | Kapasitas produksi, omzet, aset | 0,5555 | 0,8772 |

Kualitas cluster naik sampai Top-4, lalu turun pada Top-3. Mengurangi fitur terlalu banyak membuat informasi penting hilang.

### 5. Perbandingan model

| Model | Silhouette | DBI |
|---|---|---|
| CLARA baseline | 0,4183 | 1,2393 |
| CLARA berbobot (EWM) | 0,4637 | 0,9258 |
| **CLARA Top-4 (terbaik)** | **0,5588** | **0,6181** |

- Pembobotan EWM: SC naik sekitar 10,9% dan DBI turun sekitar 25,3% dibanding baseline.
- CLARA Top-4: SC naik sekitar **33,59%** dan DBI turun sekitar **50,13%** dibanding baseline.
- Visualisasi PCA dan t-SNE menunjukkan cluster pada CLARA Top-4 lebih terpisah dibanding baseline dan weighted.

### 6. Profil segmen UMKM (CLARA Top-4, k = 4)

| Cluster | Nama segmen | Jumlah UMKM | Persentase | Tenaga kerja (rata-rata) | Kapasitas produksi/tahun | Omzet/tahun (Rp) | Aset (Rp) |
|---|---|---|---|---|---|---|---|
| 1 | Usaha Mikro Dasar | 534 | 50,9% | 6,98 | 1.203 | 109.621.395 | 99.599.485 |
| 2 | Usaha Kecil Berkembang | 145 | 13,8% | 29,51 | 7.486 | 427.525.000 | 337.107.931 |
| 3 | Wirausaha Mapan | 274 | 26,1% | 7,02 | 1.041 | 791.286.004 | 765.337.591 |
| 4 | Usaha Mikro Produktif | 96 | 9,2% | 4,00 | 10.268 | 198.036.458 | 205.406.770 |

Gambaran tiap segmen dan arah pembinaan yang direkomendasikan:

- **Cluster 1, Usaha Mikro Dasar:** kelompok terbesar dengan omzet dan aset paling rendah. Direkomendasikan permodalan dasar, pelatihan manajemen usaha, pendampingan legalitas, dan penguatan pemasaran digital.
- **Cluster 2, Usaha Kecil Berkembang:** tenaga kerja dan kapasitas produksi tinggi. Direkomendasikan perluasan akses pasar, sertifikasi produk, peningkatan kualitas produksi, dan jaringan distribusi.
- **Cluster 3, Wirausaha Mapan:** omzet dan aset tertinggi, tetapi kapasitas produksi dan tenaga kerja relatif rendah. Direkomendasikan pengembangan teknologi produksi, optimalisasi aset, efisiensi operasional, dan inovasi produk.
- **Cluster 4, Usaha Mikro Produktif:** kapasitas produksi tertinggi dengan tenaga kerja paling sedikit. Direkomendasikan penguatan pemasaran, branding, kemasan, perluasan distribusi, dan promosi digital.

---

## Struktur Repository

```
segmentasi-umkm-sampang/
│
├── app/
│   └── streamlit_clustering_complete.py   # Aplikasi Streamlit
│
├── notebooks/
│   └── [nama-file-notebook].ipynb         # Notebook penelitian
│
├── data/
│   └── [nama-file-dataset].csv            # Contoh dataset tanpa identitas
│
├── assets/
│   ├── hasil-clustering.png
│   └── visualisasi-evaluasi.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Cara Menjalankan

**Prasyarat:** Python 3.10 atau lebih baru dan Git sudah terpasang.

### 1. Clone repository

```bash
git clone https://github.com/USERNAME/segmentasi-umkm-sampang.git
```

### 2. Masuk ke folder proyek

```bash
cd segmentasi-umkm-sampang
```

### 3. (Opsional, disarankan) Buat virtual environment

```bash
python -m venv venv
```

Aktifkan:

```bash
# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 4. Instal library

```bash
pip install -r requirements.txt
```

### 5. Jalankan aplikasi Streamlit

```bash
streamlit run app/streamlit_clustering_complete.py
```

Setelah berjalan, buka alamat yang muncul di terminal (biasanya `http://localhost:8501`). Unggah dataset UMKM (Excel atau CSV) melalui sidebar, lalu ikuti tahapan yang ditampilkan: pratinjau data, evaluasi baseline, bobot Entropy, clustering berbobot, seleksi fitur Top-N, perbandingan hasil, dan prediksi cluster UMKM baru.

### 6. Jalankan notebook penelitian

Notebook di folder `notebooks/` dapat dibuka dengan **Jupyter Notebook** atau **Google Colab** untuk melihat tahapan preprocessing, perhitungan Entropy, proses clustering, dan evaluasi hasil penelitian.

- **Jupyter Notebook:** jalankan `jupyter notebook` lalu buka file `.ipynb` di folder `notebooks/`.
- **Google Colab:** unggah file `.ipynb` ke Colab, lalu unggah juga dataset yang akan dipakai.

### Format Dataset

Dataset memuat kolom identitas UMKM (hanya sebagai penanda, tidak dipakai untuk clustering) dan 8 variabel berikut: omzet per tahun, aset, jumlah tenaga kerja, kapasitas produksi per tahun, NIB/SKU, media sosial, marketplace, dan kepemilikan lahan.

---

## Catatan tentang Data

Data asli berasal dari Dinas Koperindag Kabupaten Sampang dan memuat identitas pelaku usaha. **Dataset asli tidak diunggah ke repository ini.** Contoh data yang disertakan sudah dihilangkan identitasnya (nama pemilik dan nama usaha). Untuk memakai aplikasi dengan data sendiri, siapkan dataset dengan format di atas.

---

## Penulis dan Pembimbing

- **Penulis:** Herdiyanti Fifin Purwaningrum (NIM 220441100083), S1 Sistem Informasi, Universitas Trunojoyo Madura
- **Dosen Pembimbing I:** Dr. Yeni Kustiyahningsih, S.Kom., M.Kom.
- **Dosen Pembimbing II:** Drs. Budi Soesilo, S.T., M.T.

Kontak: fifinherdiyanti22@gmail.com
