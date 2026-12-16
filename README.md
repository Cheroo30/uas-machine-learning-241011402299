# UAS Machine Learning

**Nama:** M.Yandhi Pratama.G  
**NIM:** 241011402299  
**Kelas:** Reg B  
**Mata kuliah:** Machine Learning

`random_state = 99` (dua digit terakhir NIM). Model dan metrik dibuat sendiri dengan NumPy, mengikuti materi: `StandardScaler`, `KMeans`, `PCA`, `GridWorld`, `QLearning`, dan `draw_grid`. Library yang dipakai adalah `numpy`, `pandas`, dan `matplotlib`. scikit-learn hanya dipakai pada soal bonus.

## Isi repositori

| File | Isi |
|---|---|
| `tugas_UAS.ipynb` | Jawaban lengkap, sudah dijalankan beserta output dan grafik |
| `Kopi_Data.csv` | 120 pelanggan kedai kopi: kunjungan per bulan dan belanja (ribu Rp) |
| `Smartphone_Data.csv` | 120 smartphone, 7 spesifikasi, tanpa label |
| `Maze_Map.csv` | Labirin 7 × 9 untuk Q-Learning |

## Ringkasan hasil

### Bagian A — K-Means (pelanggan kopi)

K dipilih **4**. Elbow dan silhouette memberi jawaban yang sama. Silhouette tertinggi **0.633**, inertia model akhir **23.691**.

| Cluster | Nama | Kunjungan | Belanja (ribu Rp) | Jumlah |
|---|---|---:|---:|---:|
| 0 | Penikmat premium | 10.3 | 121.8 | 24 |
| 1 | Pelanggan reguler | 13.9 | 75.8 | 31 |
| 2 | Pengunjung jarang | 4.5 | 47.4 | 30 |
| 3 | Pelanggan harian hemat | 21.8 | 27.9 | 35 |

Dari 10 inisialisasi, sembilan berhenti di inertia 23.691. `random_state` 108 terjebak di local minimum (inertia 45.792). Pelanggan baru yang posisinya paling meragukan adalah **P5** (8 kunjungan, belanja 95): jarak ke centroid premium dan reguler hanya selisih 0.169.

### Bagian B — PCA + K-Means (smartphone)

| Komponen | Explained variance | Kumulatif |
|---|---:|---:|
| PC1 | 44.52% | 44.52% |
| PC2 | 34.43% | 78.95% |
| PC3 | 6.86% | 85.81% |

Dua komponen menyimpan **78.95%** informasi. Batas 80% baru tercapai pada **3 komponen** (85.81%). PC1 membaca kelas spesifikasi (harga, RAM, storage, kamera). PC2 membaca ukuran dan daya tahan (berat, baterai, layar).

K pada ruang PCA juga **4**, silhouette **0.709**, inertia **57.985**.

| Cluster | Segmen | Jumlah |
|---|---|---:|
| 0 | Entry-level | 30 |
| 1 | Mid-range ringan | 33 |
| 2 | HP besar baterai jumbo | 30 |
| 3 | Flagship kamera | 27 |

Dibanding K-Means pada 7 fitur asli, **3 dari 120** smartphone masuk kelompok yang berbeda. Smartphone baru: H1 entry-level, H2 flagship kamera, H3 baterai jumbo, H4 mid-range ringan.

### Bagian C — Q-Learning (labirin)

Lumpur (`M`) bisa dilewati, reward **−10**, dan episode tidak berakhir.

| Jalur | Langkah | Total reward |
|---|---:|---:|
| Terpendek lewat lumpur | 8 | 4 |
| Terpendek tanpa lumpur | 10 | 11 |

Policy yang dipelajari (`alpha=0.1`, `gamma=0.9`, `epsilon` 1.0 → 0.05, 500 episode) memakai jalur memutar: **10 langkah, reward 11, tidak melewati lumpur**. Rata-rata reward naik dari **−47.80** (50 episode pertama) menjadi **8.10** (50 episode terakhir). Agent hampir selalu sampai di goal mulai episode 201.

Reward lumpur −1 dan −2 membuat agent lewat lumpur. Reward −5 dan −10 membuat agent memutar. Kedua jalur sama-sama bernilai 11 saat reward lumpur **−3**, dan lima `random_state` tidak selalu memilih jalur yang sama.

`alpha=0.01` gagal sampai goal (jalur berputar 100 langkah, reward −100). `epsilon_decay=0.999` membuat reward training tetap rendah (−20.70) karena epsilon akhir masih 0.606, tetapi jalur greedy-nya sudah benar (reward 11).

### Bonus

Scaler, silhouette kopi (0.6325), inertia kopi (23.691), dan explained variance PCA sama dengan scikit-learn. Pada smartphone, inertia sklearn sedikit lebih kecil (57.962) dan satu ponsel berbeda kelompok, karena inisialisasi k-means++ berbeda dari centroid acak pada materi.
