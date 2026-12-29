# Segmentasi Data Pelanggan Grosir dengan *Clustering*

**Tugas Proyek: Fundamental Data Science — Universitas Islam Indonesia**  
**Judul:** Membangun dan Membandingkan Model *Clustering* dengan *Unsupervised Learning*

## Anggota Kelompok

| No | Nama | NIM | Peran |
|----|------|-----|-------|
| 1 | **Hanafi Raihan Firmansyah Putra** | `25523052` | **Ketua** |
| 2 | M. Naufal Allaam Najib | `25523063` | Anggota |
| 3 | Purnama Annisa | `25523279` | Anggota |
| 4 | Fathin Nishrina Nurul Auliya | `25523256` | Anggota |

> `random_state` yang digunakan pada seluruh proses acak adalah NIM ketua: **`25523052`**.

## Deskripsi Singkat

Proyek ini melakukan segmentasi **440 pelanggan grosir** berdasarkan **6 fitur numerik pengeluaran tahunan** (`Fresh`, `Milk`, `Grocery`, `Frozen`, `Detergents_Paper`, `Delicassen`) dari **Wholesale Customers Data Set** ([UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/machine-learning-databases/00292/Wholesale%20customers%20data.csv)). Kolom `Channel` (label kelas) dan `Region` (kode wilayah kategorikal) tidak digunakan sebagai fitur *clustering*.

Tiga algoritma *clustering* dibandingkan pada data hasil *preprocessing* yang sama (`np.log1p` + `StandardScaler`):
- **K-Means** (`n_clusters=2`, `random_state=25523052`, `n_init=10`)
- **Hierarchical Clustering** (`AgglomerativeClustering`, `linkage='ward'`, `n_clusters=2`)
- **DBSCAN** (`min_samples=5`, `eps=0.90`)

## Berkas dalam Repository

- `Segmentasi_Pelanggan_Wholesale_Clustering.ipynb` — Notebook Google Colab lengkap (seluruh sel telah dijalankan dan keluarannya terlihat).
- `Wholesale customers data.csv` — Salinan dataset dari UCI Machine Learning Repository.
- `README.md` — Ringkasan proyek dan panduan menjalankan notebook.

## Ringkasan Hasil Evaluasi

| Model | Parameter | Jumlah Cluster | Silhouette Score (↑) | Davies-Bouldin Index (↓) | Noise |
|-------|-----------|----------------|----------------------|--------------------------|-------|
| **K-Means** *(Terbaik)* | `K=2, n_init=10, random_state=25523052` | 2 (`188, 252`) | **0,2903** | 1,3515 | 0,00% |
| Hierarchical Clustering | `linkage='ward', K=2` | 2 (`178, 262`) | 0,2585 | 1,6004 | 0,00% |
| DBSCAN | `min_samples=5, eps=0.90` | 3 (`262, 10, 8`) | 0,2741 *(tanpa noise)* | 0,8102 *(tanpa noise)* | 36,36% (160 titik) |

**Model terbaik:** **K-Means (`K=2`)** karena menghasilkan *Silhouette Score* tertinggi (0,2903), mencakup 100% pelanggan dengan pembagian segmen seimbang (**188 vs 252 pelanggan**), dan mudah ditafsirkan menjadi dua segmen bisnis utama:
1. **Cluster 0 — Ritel & Bahan Pangan Skala Besar** (188 pelanggan, 42,7% — menyumbang 57,72% total pendapatan)
2. **Cluster 1 — Horeca / Produk Segar & Beku** (252 pelanggan, 57,3% — menyumbang 42,28% total pendapatan)

## Cara Menjalankan di Google Colab

1. Buka [Google Colab](https://colab.research.google.com/).
2. Pilih menu **File → Upload notebook** atau tab **GitHub**, lalu buka `Segmentasi_Pelanggan_Wholesale_Clustering.ipynb`.
3. Jalankan seluruh sel melalui **Runtime → Run all**. Notebook akan memuat dataset secara otomatis dari file lokal maupun tautan UCI.
