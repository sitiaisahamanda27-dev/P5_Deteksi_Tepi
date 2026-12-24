# Praktikum 5: Gradien Citra dan Deteksi Tepi

| Keterangan | Isi |
|---|---|
| Mata kuliah | Computer Vision |
| Studi kasus | SIMUTEH (deteksi bercak daun) |
| Nama | Siti Aisah Riski Amanda |
| NIM | 2330521007 |
| SEED | 1007 (4 digit terakhir NIM) |

## Deskripsi

Praktikum ini mempelajari cara menemukan tepi, yaitu tempat intensitas citra berubah tajam. Operator yang dibandingkan adalah Prewitt, Sobel, Laplacian, LoG, dan Canny, lalu diterapkan pada foto daun.


## Berkas

- `P05_DeteksiTepi_2330521007.ipynb`: notebook utama
- `Kode_P05_2330521007.zip`: arsip folder kerja, dibuat oleh sel terakhir
- Laporan praktikum
- `README.md`: dokumen ini

## Kebutuhan

- Python 3 (Google Colab atau Jupyter)
- `opencv-python`, `numpy`, `matplotlib`, `scikit-image`, `pandas`

```bash
pip install opencv-python numpy matplotlib scikit-image pandas
```

## Cara Menjalankan

1. Buka notebook di Google Colab atau Jupyter.
2. Isi variabel `NAMA` pada sel identitas.
3. Pilih **Runtime > Restart session and run all** (di Jupyter: **Restart Kernel and Run All Cells**). Jalankan berurutan karena sel B1 memakai fungsi dari A2–A6.
4. Ambil berkas ZIP yang dibuat oleh sel terakhir.

## Daftar Tugas

| Tugas | Topik | Temuan utama |
|---|---|---|
| A1 | Sobel, Prewitt, tipe data | Tipe `CV_8U` menghilangkan gradien negatif, jadi gunakan `CV_32F`. |
| A2 | Komponen gradien dan derau | Tepi palsu pada area rata turun dari 73,2% (σ=0) ke 6,3% (σ=1), untuk Sobel 3×3. |
| A3 | Laplacian, LoG, zero crossing | σ lebih besar mengurangi tepi akibat derau, tetapi lokasi tepi kurang presisi. |
| A4 | Canny langkah demi langkah | Implementasi manual 6.409 piksel tepi, `cv2.Canny` 6.391 piksel. |
| A5 | Pengaruh σ dan ambang | σ=2 dengan ambang 50/150 menjadi salah satu kandidat terbaik. |
| A6 | Perbandingan operator | F1: Canny 0,998; Sobel 0,949; Prewitt 0,944; LoG 0,940; Laplacian tanpa blur 0,140. |
| B1 | Detektor tepi pada citra proyek | Membandingkan Sobel, LoG, Canny tetap, dan Canny adaptif. |

Angka A6 diperoleh pada derau σ=25. Pada σ=40, F1 Canny (20/50) turun menjadi 0,661, sedangkan Sobel 0,871.

## Data

- A1–A6 memakai matriks contoh, `skimage.data.camera()`, dan adegan buatan.
- Secara bawaan, foto B1 adalah **foto sintetis** yang dibuat dari SEED (3 kondisi terkendali dan 3 kondisi alami), bukan foto daun asli.

### Memakai foto sendiri

1. Hapus isi `kerja_p05/data/raw` dan `kerja_p05/data/acuan` agar mask lama tidak terpakai.
2. Gunakan awalan nama `terkendali_` atau `alami_`.
3. Ubah `UNGGAH_FOTO_SENDIRI = True` (Colab), atau salin foto ke `kerja_p05/data/raw`.

Evaluasi F1 pada B1 hanya berjalan bila ada mask acuan. Tanpa mask, hasilnya berupa ukuran tepi dan panel visual.

## Struktur Keluaran

```
kerja_p05/
├── data/
│   ├── raw/        # foto masukan
│   └── acuan/      # mask bercak dan daun
├── project/
│   └── praproses.py
└── modul05/
    ├── panel_visual.pdf
    ├── uji_tepi.csv
    ├── sapu_canny.csv
    └── f1_terhadap_acuan.csv
```

`project/praproses.py` dibuat otomatis sebagai contoh bila berkas tersebut belum ada.

## Keterbatasan

- Ambang berbasis persentil memaksa sebagian piksel menjadi tepi, termasuk pada latar polos.
- Satu foto hanya berisi satu daun, sehingga kasus objek bersentuhan tidak dinilai.
- Hasil pada foto sintetis belum tentu sama dengan hasil pada foto daun asli.
