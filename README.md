 UAS Machine Learning

- Nama: Muhammad Aldiansyah
- NIM: 241011401576
- Kelas: Reg B 


Ringkasan Hasil

1. Bagian A – K-Means Clustering (`Kopi_Data.csv`)

* Metode: Implementasi `StandardScaler`, `KMeans`, `kmeans_best`, dan `silhouette_score` menggunakan NumPy.
* Jumlah Cluster (K) Terpilih: K = 4 (berdasarkan Elbow Method dengan inertia = `23.69` dan puncak tertinggi Silhouette Score = `0.6325`).
* Profil Segmen Pelanggan:
  1. Cluster 0 (Pelanggan Reguler Menengah – 31 pelanggan): Rata-rata kunjungan `13.87` kali/bulan, rata-rata belanja `75.81` ribu Rp.
  2. Cluster 1 (High Spender / Sultan – 24 pelanggan): Rata-rata kunjungan `10.33` kali/bulan, rata-rata belanja `121.79` ribu Rp.
  3. Cluster 2 (Pelanggan Harian Hemat – 35 pelanggan): Rata-rata kunjungan `21.80` kali/bulan, rata-rata belanja `27.91` ribu Rp.
  4. Cluster 3 (Pelanggan Kasual / Jarang – 30 pelanggan): Rata-rata kunjungan `4.47` kali/bulan, rata-rata belanja `47.37` ribu Rp.
* Prediksi Pelanggan Baru: `P1` Cluster 2, `P2` Cluster 3, `P3` \rightarrow Cluster 1, `P4`  Cluster 0, `P5` Cluster 1 (posisi paling perbatasan antara Cluster 1 dan Cluster 0).


2. Bagian B – PCA + K-Means Clustering (`Smartphone_Data.csv`)

* Metode: Reduksi dimensi dengan `PCA` (NumPy) dari 7 spesifikasi smartphone menjadi 2 komponen utama, dilanjutkan segmentasi dengan `kmeans_best`.
* Explained Variance:
  * `PC1`: `44.52%` (didominasi fitur performa & harga: `Harga`, `RAM`, `Storage`, `Kamera`)
  * `PC2`: `34.43%` (didominasi dimensi fisik & daya: `Berat`, `Baterai`, `Layar`)
  * Kumulatif 2 Komponen: `78.95%` (batas minimal `80%` tercapai pada 3 komponen sebesar `85.81%`).
* Jumlah Cluster (K) Terpilih: K = 4 (Silhouette Score pada ruang PCA = `0.7114`).
* Perbandingan dengan 7 Fitur Asli (Scaled): Sebanyak 119 dari 120 smartphone dikelompokkan secara konsisten (hanya `1` data berbeda cluster pada batas segmen).
* Profil Segmen Smartphone:
  * Cluster 0: Mid-Range Ringkas (31 unit)
  * Cluster 1: Flagship / Performa & Kamera Tinggi (29 unit)
  * Cluster 2: Entry-Level / Budget (30 unit)
  * Cluster 3: Baterai Besar & Layar Lebar (30 unit)
* Prediksi Smartphone Baru: `H1` Cluster 2 (Entry-Level), `H2` Cluster 1 (*Flagship*), `H3` Cluster 3 (Baterai & Layar Besar), `H4` Cluster 0 (Mid-Range Ringkas).


3. Bagian C – Reinforcement Learning: Q-Learning (`Maze_Map.csv`)

* Environment: Labirin 7 X 9 dengan `S` di `(0,0)`, `G` di `(6,0)` (`+20`), lubang `H` (`-20`), tembok `W` (`-1`), dan lumpur `M` di `(3,1)` (`-10`).
* Hyperparameter Training: `alpha=0.1`, `gamma=0.9`, `epsilon=1.0`, `epsilon_decay=0.99`, `epsilon_min=0.05`, `n_episodes=500`, `max_steps=100`, `random_state=76`.
* Jalur yang Dipelajari (`agent.play`): Agent memilih jalur memutar yang menghindari sel lumpur karena memberikan total reward lebih tinggi dibandingkan menerobos lumpur (`-10`).
* Eksperimen Reward Lumpur & Hyperparameter:
  * Pada penalti lumpur ringan (`-1` dan `-2`), agent memilih melewati lumpur; pada penalti besar (`-5` dan `-10`), agent memilih memutar.
  * `alpha` terlalu kecil (`0.01`) memperlambat konvergensi Q-table, sedangkan `epsilon_decay` terlalu lambat (`0.999`) membuat *reward* selama training tetap rendah akibat eksplorasi berlebih.


4. Bagian D & Bonus

* Bagian D (Pemahaman Konsep)**: Seluruh pertanyaan konseptual mengenai paradigma *machine learning*, evaluasi clustering*, reduksi dimensi PCA, *exploration vs exploitation*, dan desain *reward* telah dijawab pada notebook.
* Bonus (scikit-learn): Hasil implementasi NumPy menunjukkan nilai inertia, silhouette score, dan explained variance ratio yang konsisten dengan pustaka `scikit-learn`.