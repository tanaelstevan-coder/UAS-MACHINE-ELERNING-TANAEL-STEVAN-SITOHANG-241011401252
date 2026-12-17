# Tugas UAS: K-Means, PCA, & Q-Learning

**Mata Kuliah:** Machine Learning

**Nama:** Tanael Stevan Sitohang

**NIM:** 241011401252

**Kelas:** Reg B

**`RANDOM_STATE`:** `52` (2 digit terakhir NIM)

## Ringkasan Hasil

### Bagian A – K-Means Clustering (`Kopi_Data.csv`)

* **Sensitivitas Inisialisasi:** Dari 10 percobaan (`random_state` 52–61) pada $K=4$, inertia terkecil adalah **23,6910** dan terbesar **105,2483** (terjebak *local minimum*).

* **Pemilihan** $K$**:** Terpilih $K = 4$ berdasarkan *elbow method* dan **Silhouette Score tertinggi = 0,6325**.

* **Profil Segmen Pelanggan:**

  * **C0 – Pelanggan Moderat Seimbang** (31 pelanggan): 13,87 kunjungan/bln, Rp75,81 rb

  * **C1 – Pelanggan Rutin Hemat** (35 pelanggan): 21,80 kunjungan/bln, Rp27,91 rb

  * **C2 – Pelanggan Jarang & Hemat** (30 pelanggan): 4,47 kunjungan/bln, Rp47,37 rb

  * **C3 – Pelanggan Royal / Sultan** (24 pelanggan): 10,33 kunjungan/bln, Rp121,79 rb

* **Prediksi Pelanggan Baru:** P1 → C1, P2 → C2, P3 → C3, P4 → C0, P5 → C3 (P5 paling meragukan dengan selisih jarak ke 2 centroid terdekat hanya 0,1689).

### Bagian B – PCA + K-Means (`Smartphone_Data.csv`)

* **Explained Variance:** 2 komponen utama (PC1 = **44,52%**, PC2 = **34,43%**) menyimpan total **78,95%** variansi (3 komponen dibutuhkan untuk $\ge 80\%$, yakni 85,81%).

* **Interpretasi Komponen:** PC1 merepresentasikan **performa & harga** (`Harga`, `RAM`, `Storage`, `Kamera`); PC2 merepresentasikan **ukuran fisik & baterai** (`Berat`, `Baterai`, `Layar`).

* **Pemilihan** $K$ **& Perbandingan:** Terpilih $K = 4$ (**Silhouette Score = 0,7091**). Dibandingkan clustering pada 7 fitur asli, **117 dari 120** smartphone (97,5%) dikelompokkan konsisten (hanya 3 berbeda).

* **Segmen & Prediksi Baru:**

  * **C0 – Flagship Kamera** (27 unit) → H2

  * **C1 – Entry-Level** (30 unit) → H1

  * **C2 – Gaming / Baterai Jumbo** (30 unit) → H3

  * **C3 – Mid-Range Ringkas** (33 unit) → H4

### Bagian C – Q-Learning (`Maze_Map.csv`)

* **Random Agent (1000 episode):** 59 `goal` (5,9%), 923 `hole` (92,3%), 18 `time out` (1,8%).

* **Q-Learning (`alpha=0.1, gamma=0.9, epsilon_decay=0.99`):** Rata-rata reward meningkat dari **-47,48** (50 episode awal) menjadi **+9,42** (50 episode akhir); mulai konsisten mencapai `G` sejak episode \~201.

* **Jalur Optimal (`mud_reward = -10`):** **10 langkah**, **total reward = +11**, **menghindari lumpur** (memutar lewat kolom 2).

* **Eksperimen Reward Lumpur:** Melewati lumpur (8 langkah) pada `mud_reward` = -1 (+13) dan -2 (+12); memutar (10 langkah, +11) pada -5 dan -10; titik impas pada **`mud_reward = -3`** (kedua jalur bernilai +11).

## Struktur Repositori

```
uas-machine-learning-241011401252/
├── README.md
├── tugas_UAS.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv

```