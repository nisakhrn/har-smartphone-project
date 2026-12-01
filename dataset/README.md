# Dataset & Tautan Dataset

Folder ini mendokumentasikan sumber dataset yang digunakan dalam proyek **Pengenalan Aktivitas Manusia dari Smartphone secara Independen terhadap Subjek**. Karena ukuran berkas mentah (~60 MB terkompresi / ~250 MB terekstrak), dataset tidak diunggah langsung sebagai berkas biner ke GitHub melainkan diunduh secara otomatis melalui tautan resmi di bawah ini atau langsung dari sel pertama [notebook/har_experiments.ipynb](../notebook/har_experiments.ipynb).

---

## 1. Dataset Utama: UCI HAR (Smartphone Inertial Sensors)

- **Sumber Resmi:** UCI Machine Learning Repository (Dataset ID: 240)  
- **Tautan Halaman Dataset:** https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones  
- **Tautan Unduh Langsung (ZIP):** https://archive.ics.uci.edu/static/public/240/human+activity+recognition+using+smartphones.zip  
- **Referensi:** D. Anguita, A. Ghio, L. Oneto, X. Parra, and J. L. Reyes-Ortiz, *"A public domain dataset for human activity recognition using smartphones,"* in Proc. ESANN, 2013.

### Ringkasan Spesifikasi
| Atribut | Detail |
|---|---|
| Jumlah Subjek | 30 relawan (usia 19–48 tahun), smartphone di pinggang |
| Kelas Aktivitas (6) | `Walking`, `Upstairs`, `Downstairs`, `Sitting`, `Standing`, `Laying` |
| Frekuensi Sampling | 50 Hz; *sliding window* 2.56 detik (128 sampel, overlap 50%) |
| Fitur Rekayasa | 561 fitur domain waktu & frekuensi (ternormalisasi ke `[-1, 1]`) |
| Sinyal Inersial Mentah | 9 kanal (`body_acc`, `body_gyro`, `total_acc` masing-masing sumbu `x, y, z`) |
| Split Resmi (Independen Subjek) | Train: 7.352 window (21 subjek) · Test: 2.947 window (9 subjek) · Overlap subjek: **0** |

### Cara Unduh Otomatis (Terminal / Google Colab)
```bash
wget -q "https://archive.ics.uci.edu/static/public/240/human+activity+recognition+using+smartphones.zip" -O har.zip
unzip -q har.zip
unzip -q "UCI HAR Dataset.zip"
```

---

## 2. Dataset Pembanding / Ekstensi (Pekerjaan Selanjutnya)

1. **Dataset Pires dkk. (2020) — Akselerometer + Magnetometer (rujukan PeerJ CS 2025, DOI: `10.7717/peerj-cs.3137`):**  
   - Tautan Mendeley Data: https://doi.org/10.17632/xknhpz5t96.2
2. **Dataset WISDM (rujukan kedua pada Scientific Reports 2024, DOI: `10.1038/s41598-024-63934-8`):**  
   - Tautan UCI / Fordham WISDM: https://archive.ics.uci.edu/dataset/507/wisdm+smartphone+and+smartwatch+activity+and+biometrics+dataset
