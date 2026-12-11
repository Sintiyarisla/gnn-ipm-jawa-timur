# Prediksi Indeks Pembangunan Manusia Kabupaten/Kota di Jawa Timur Menggunakan Graph Neural Network

## Deskripsi Proyek

Proyek ini bertujuan untuk memprediksi Indeks Pembangunan Manusia (IPM) pada 38 kabupaten/kota di Provinsi Jawa Timur menggunakan pendekatan **Graph Neural Network (GNN)** berbasis hubungan geografis.

Berbeda dari pendekatan pembelajaran mesin konvensional, proyek ini memanfaatkan hubungan ketetanggaan antarwilayah untuk mempelajari keterkaitan karakteristik sosial dan ekonomi dalam proses prediksi IPM.

Data yang digunakan merupakan data panel tahun 2018–2023, dengan setiap kabupaten/kota direpresentasikan sebagai sebuah simpul (*node*) dan hubungan antarwilayah direpresentasikan sebagai sisi (*edge*) berdasarkan metode Queen Contiguity.

## Tujuan

1. Menganalisis karakteristik data IPM dan indikator sosial ekonomi kabupaten/kota di Jawa Timur.
2. Mengidentifikasi struktur dan karakteristik jaringan geografis antarwilayah.
3. Mengembangkan dan membandingkan model MLP, Graph Convolutional Network (GCN), dan Graph Attention Network (GAT).
4. Mengevaluasi pengaruh struktur graf, jumlah lapisan, dan *skip connection* terhadap kinerja model.
5. Menganalisis hasil prediksi serta pola kesalahan model secara spasial.

## Dataset

Dataset mencakup **38 kabupaten/kota di Jawa Timur selama periode 2018–2023**, sehingga diperoleh 228 observasi (38 wilayah × 6 tahun).

### Variabel penelitian

**Variabel target:**

- Indeks Pembangunan Manusia (IPM)

**Variabel prediktor:**

- Persentase penduduk miskin
- Tingkat Pengangguran Terbuka (TPT)
- PDRB per kapita atas dasar harga konstan
- Kepadatan penduduk
- Jumlah penduduk
- Persentase rumah tangga dengan sanitasi layak
- Persentase rumah tangga dengan sumber air minum layak

### Struktur graf

- **Node:** 38 kabupaten/kota di Jawa Timur.
- **Edge:** Hubungan ketetanggaan geografis berdasarkan Queen Contiguity.
- **Graf alternatif:** Queen Contiguity dengan tambahan hubungan Bangkalan–Kota Surabaya melalui Jembatan Suramadu.

Pembentukan graf Queen menghasilkan 69 pasangan wilayah bertetangga atau 138 busur berarah dalam representasi `edge_index`. Graf terdiri atas dua komponen terhubung karena empat kabupaten di Pulau Madura terpisah secara geografis dari daratan Jawa.

## Metodologi

Proyek ini dilakukan melalui beberapa tahapan berikut.

### 1. Pra-pemrosesan Data

- Membersihkan data indikator dari format CSV tahunan.
- Menyeragamkan nama wilayah dan format variabel.
- Menggabungkan seluruh indikator menjadi dataset panel.
- Mengintegrasikan data indikator dengan identitas node.

### 2. Pembentukan Graf

- Membentuk 38 node berdasarkan kabupaten/kota.
- Membentuk edge menggunakan Queen Contiguity.
- Menyusun variasi graf dengan tambahan koneksi Suramadu.
- Menyiapkan representasi graf menggunakan PyTorch Geometric.

### 3. Exploratory Data Analysis (EDA)

Analisis eksploratif dilakukan untuk memahami:

- Struktur dan karakteristik dataset.
- Statistik deskriptif setiap variabel.
- Distribusi dan pencilan (*outlier*).
- Korelasi antarvariabel.
- Tren IPM selama periode pengamatan.

### 4. Exploratory Network Analysis (ENA)

Analisis jaringan dilakukan untuk memahami struktur hubungan geografis melalui:

- Network density dan sparsity.
- Distribusi degree.
- Degree, betweenness, dan closeness centrality.
- Connected components.
- Clustering coefficient dan jarak antarsimpul.
- Heterofili jenis wilayah.
- Hubungan IPM antarwilayah bertetangga.

### 5. Autokorelasi Spasial

Pengujian Moran's I dilakukan untuk mengetahui pola pengelompokan spasial IPM antarwilayah.

### 6. Pemodelan

Tiga model utama yang dikembangkan dan dibandingkan:

| Model | Pendekatan                                         |
| ----- | -------------------------------------------------- |
| MLP   | Pembelajaran berbasis fitur tanpa struktur graf    |
| GCN   | Agregasi informasi dari node bertetangga           |
| GAT   | Agregasi informasi menggunakan mekanisme attention |

Model pembanding yang digunakan:

- Ridge Regression
- Ridge Regression + Spatial Lag

### 7. Evaluasi dan Eksperimen Lanjutan

Eksperimen meliputi:

- Pelatihan menggunakan lima *random seed*.
- Pemilihan *learning rate* berdasarkan RMSE validasi.
- Early stopping.
- Perbandingan variasi struktur graf (Queen, Queen + Suramadu, graf acak, dan kNN).
- Pengujian jumlah lapisan dan *skip connection*.
- Uji Wilcoxon untuk membandingkan galat prediksi antarwilayah.
- Evaluasi bergulir (*rolling evaluation*) pada tahun pengujian 2021, 2022, dan 2023.

### 8. Analisis Hasil

Analisis hasil prediksi mencakup:

- Perbandingan IPM aktual dan prediksi.
- Analisis galat berdasarkan jenis wilayah.
- Moran's I pada residual.
- Interpretasi bobot attention pada GAT.

## Pembagian Data

Pembagian data dilakukan berdasarkan urutan tahun untuk mempertahankan urutan waktu pengamatan.

| Data      | Periode   | Jumlah graf |
| --------- | --------- | ----------: |
| Pelatihan | 2018–2021 |           4 |
| Validasi  | 2022      |           1 |
| Pengujian | 2023      |           1 |

Setiap tahun direpresentasikan sebagai satu graf yang terdiri atas 38 node. Struktur geografis graf dipertahankan, sedangkan nilai fitur dan target berubah sesuai tahun.

## Teknologi dan Library

- Python
- Google Colab
- Pandas dan NumPy
- GeoPandas
- NetworkX
- PyTorch
- PyTorch Geometric
- Scikit-learn
- PySAL (libpysal dan esda)
- Matplotlib dan Seaborn

## Keterbatasan Penelitian

Beberapa keterbatasan dalam proyek ini meliputi:

- Jumlah node terbatas pada 38 kabupaten/kota di Jawa Timur.
- Periode pengamatan hanya mencakup enam tahun, yaitu 2018–2023.
- Struktur graf bersifat statis dan tidak memodelkan perubahan hubungan geografis antarwaktu.
- Model menggunakan fitur dan target pada tahun yang sama, sehingga belum ditujukan untuk peramalan IPM periode mendatang.
- Perbandingan beberapa variasi graf dan arsitektur masih menggunakan hasil data uji sebagai analisis eksploratif.

## Penutup

Proyek ini menunjukkan potensi Graph Neural Network dalam memanfaatkan hubungan geografis untuk memprediksi IPM antarwilayah. Hasil eksperimen memperlihatkan bahwa informasi ketetanggaan dapat meningkatkan kinerja prediksi dibandingkan pendekatan tanpa struktur graf, meskipun kemampuan model dalam merepresentasikan karakteristik wilayah kota masih perlu ditingkatkan.


## Anggota Kelompok 
Nazula Sinta Wati (23031554105)
Monika Intan Puspitasari (23031554189)
Sintiya Risla Miftaqul Nikmah (23031554204)
Dimas Fatkhul Rahman (23031554211)
