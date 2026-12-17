# UAS Machine Learning: K-Means, PCA, dan Q-Learning

| | |
|---|---|
| **Nama** | Irzal Ihsan Nur Ali |
| **NIM** | 241011401283 |
| **Kelas** | Reg B |
| **RANDOM_STATE** | 83 |

## Tujuan

Menerapkan K-Means, PCA, dan Q-Learning pada dataset dan environment baru, lalu mengevaluasi dan bereksperimen dengan hasilnya. Scaler, K-Means, silhouette score, PCA, GridWorld, dan Q-Learning diimplementasikan sendiri dengan NumPy. `scikit-learn` hanya dipakai sebagai pembanding di bagian bonus.

## Dataset

| File | Isi |
|---|---|
| `Kopi_Data.csv` | 120 pelanggan kedai kopi: kunjungan per bulan dan rata-rata belanja (ribu Rp) |
| `Smartphone_Data.csv` | 120 smartphone, 7 fitur: harga, RAM, storage, kamera, baterai, berat, layar |
| `Maze_Map.csv` | Labirin 7 × 9: `S` start, `G` goal, `H` lubang, `W` tembok, `M` lumpur, `.` kosong |

## Bagian A: K-Means Clustering

K terpilih **4** (elbow dan silhouette sepakat), silhouette **0,6325**, inertia **23,691**. Dari 10 inisialisasi, 2 terjebak di local minimum (inertia 49,296 dan 45,198).

| Segmen | Kunjungan | Belanja (ribu) | Jumlah |
|---|---|---|---|
| Pelanggan Loyal Premium | 13,87 | 75,81 | 31 |
| Pelanggan Sesekali Hemat | 4,47 | 47,37 | 30 |
| Pembelanja Besar | 10,33 | 121,79 | 24 |
| Pelanggan Harian Hemat | 21,80 | 27,91 | 35 |

**Pelanggan baru:** P1 Harian Hemat, P2 Sesekali Hemat, P3 Pembelanja Besar, P4 Loyal Premium, P5 Pembelanja Besar (paling meragukan, selisih jarak 0,169).

## Bagian B: PCA + K-Means

- **Korelasi kuat:** Harga–RAM 0,78; RAM–Storage 0,78; Baterai–Berat 0,67; Harga–Storage 0,65; Baterai–Layar 0,63.
- **Explained variance:** PC1 44,52% dan PC2 34,43% (total **78,95%**). Untuk minimal 80% dibutuhkan 3 komponen.
- **Arti komponen:** PC1 = kelas spesifikasi (harga, RAM, storage, kamera); PC2 = ukuran dan daya tahan (berat, baterai, layar).
- **Clustering:** K = **4**, silhouette **0,7101** di ruang PCA. Model tanpa PCA hanya berbeda pada **2 dari 120** smartphone.

| Segmen | Harga (juta) | RAM (GB) | Kamera (MP) | Baterai (mAh) | Jumlah |
|---|---|---|---|---|---|
| Entry-level | 1,56 | 3,23 | 10,50 | 5622 | 30 |
| Mid-range | 5,06 | 8,38 | 85,12 | 4658 | 32 |
| Performa & Baterai Besar | 7,92 | 14,13 | 56,53 | 6228 | 30 |
| Flagship | 14,71 | 14,43 | 130,36 | 4521 | 28 |

**Smartphone baru:** H1 Entry-level, H2 Flagship, H3 Performa & Baterai Besar, H4 Mid-range.

## Bagian C: Q-Learning

| Jalur manual | Langkah | Total reward (lumpur −10) |
|---|---|---|
| Lewat lumpur | 8 | 4 |
| Memutar | 10 | 11 |

- **Random agent:** 60 goal, 916 lubang, 24 time out dari 1000 episode.
- **Q-Learning:** rata-rata reward naik dari −49,40 menjadi 9,60; goal ≥ 90% mulai jendela episode 127. Agent memilih jalur memutar (10 langkah, reward 11).

**Eksperimen reward lumpur** (500 episode): −1 dan −2 lewat lumpur; −5 dan −10 memutar. Pada titik impas total reward (−3), kelima seed memutar, tetapi setelah 2000 episode kelimanya lewat lumpur, sesuai return terdiskon (γ = 0,9).

**Eksperimen hyperparameter:**

| Pengaturan | Reward 50 episode akhir | Jatuh ke lubang | Jalur akhir |
|---|---|---|---|
| `alpha=0.01` | −16,16 | 201 | time out |
| `alpha=0.1` (dasar) | 9,60 | 116 | 10 langkah, 11 |
| `alpha=0.5` | 7,92 | 86 | 10 langkah, 11 |
| `epsilon_decay=0.9` | 6,74 | 42 | 10 langkah, 11 |
| `epsilon_decay=0.999` | −24,82 | 349 | 10 langkah, 11 |

## Bonus: Perbandingan dengan scikit-learn

Scaling, explained variance ratio, loading, clustering data kopi, dan clustering 7 fitur identik. Pada ruang PCA, sklearn (`n_init=10`) menghasilkan inertia 57,985 dibanding 57,962 (1 data berbeda); dengan `n_init=100` hasilnya sama.

## Kesimpulan

Data kopi dan smartphone sama-sama membentuk 4 kelompok yang cukup jelas. Segmen ini adalah ringkasan pola pada 120 data, bukan label yang pasti; data di perbatasan seperti P5 perlu ditafsirkan hati-hati. Q-Learning menemukan jalur yang baik pada labirin ini, tetapi hasilnya peka terhadap desain reward, hyperparameter, dan lama training.

## Struktur Repositori

```
uas-machine-learning-241011401283/
├── README.md
├── tugas_UAS.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv
```

## Cara Menjalankan

```bash
pip install numpy pandas matplotlib scikit-learn ipykernel notebook
jupyter notebook tugas_UAS.ipynb   # lalu Kernel > Restart & Run All
```
