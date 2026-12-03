# Pengenalan Aktivitas Manusia dari Smartphone secara Independen terhadap Subjek: ML Klasik vs BiLSTM + Optimasi Bayesian pada UCI HAR

**Kategori Proyek:** Athletics & Sensing Devices  
**Tim:** Shafa Disya Aulia & Khairun Nisa  
**Mata Kuliah:** Pemrograman Data (Program Magister Informatika)

---

## Ringkasan Proyek

Proyek ini merupakan studi aplikasi dengan komponen analitis dan audit reproduksibilitas untuk tugas *Human Activity Recognition* (HAR) berbasis sensor inersial smartphone. Kami mengevaluasi ulang klaim dua publikasi terbaru di bawah **protokol validasi ketat yang independen terhadap subjek**:

1. **Xiao dkk. (Scientific Reports, 2024)** — *A hybrid deep approach to recognizing student activity and monitoring health physique based on accelerometer data from smartphones* ([DOI: 10.1038/s41598-024-63934-8](https://doi.org/10.1038/s41598-024-63934-8))
2. **Silva Zendron dkk. (PeerJ Computer Science, 2025)** — *Enhancing human activity recognition with machine learning: insights from smartphone accelerometer and magnetometer data* ([DOI: 10.7717/peerj-cs.3137](https://doi.org/10.7717/peerj-cs.3137))

### Temuan Utama
- **Kebocoran Data (*Data Leakage*):** 5-fold Stratified CV acak menggelembungkan akurasi **+3.75 hingga +9.55 poin** dibanding `GroupKFold` per subjek (terbesar pada kNN: 96.04% vs 86.49%).
- **ML Klasik vs Deep Learning:** Pada *test set* resmi UCI HAR (9 subjek terpisah), **SVM Linear (96.27%, 0.0048 ms/sampel)** dan **Regresi Logistik (95.55%, 0.0069 ms/sampel)** pada 561 fitur hasil rekayasa mengungguli **BiLSTM-TPE (92.06%, 143.878 parameter)** pada 9 kanal sinyal mentah.
- **Ablasi Sensor (3 vs 9 Kanal):** Penambahan kanal giroskop dan akselerasi tubuh menaikkan akurasi model rekuren sebesar **+5.42 hingga +9.71 poin** (BiLSTM-TPE naik dari 86.64% menjadi 92.06%).
- **Bayesian HPO (TPE) vs Random Search:** Pada anggaran 20 *trial*, selisih BiLSTM-TPE (92.06%) atas BiLSTM-Random (91.57% ± 1.09%) masih berada dalam rentang deviasi antar-*seed*.

---

## Tautan Dataset

- **Dataset Utama — UCI HAR (Anguita dkk., 2013):**  
  https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones  
  *(30 relawan, 6 aktivitas, 50 Hz, window 2.56 detik / 128 sampel overlap 50%, 561 fitur + 9 kanal sinyal inersial mentah; split resmi 7.352 latih / 21 subjek dan 2.947 uji / 9 subjek).*
- **Dataset Ekstensi (Pekerjaan Selanjutnya / PeerJ 2025 — Pires dkk., 2020):**  
  https://doi.org/10.17632/xknhpz5t96.2

---

## Struktur Repositori

```text
har-smartphone-project/
├── README.md
├── notebook/
│   └── har_experiments.ipynb        # Notebook eksperimen lengkap (EDA, ML klasik, LSTM/BiLSTM, Optuna HPO, ablasi)
├── hasil/
│   ├── results/                     # Output eksperimen 9 kanal inersial + ML klasik (CSV & PNG)
│   └── results_acc3/                # Output eksperimen ablasi 3 kanal akselerometer (CSV & PNG)
├── laporan/
│   ├── final_report.tex             # Laporan akhir format IEEE Journal (LaTeX, Bahasa Indonesia)
│   ├── references.bib               # Daftar pustaka BibTeX (15 referensi)
│   ├── figures/                     # Gambar untuk kompilasi LaTeX (self-contained untuk Overleaf)
│   └── laporan_final_id.pdf         # Draf PDF laporan akhir
└── presentasi/
    ├── presentasi_har_final.pdf     # Slide presentasi akhir format PDF 16:9 (16 slide, 15 menit + 5 menit Q&A)
    └── presentasi_har_final.pptx    # Versi PowerPoint editable (dilengkapi speaker notes)
```

---

## Ringkasan Hasil Eksperimen (Official Test Set UCI HAR)

| Model | Input | Akurasi Uji (%) | Macro-F1 Uji (%) | Latensi (ms/sampel) |
|---|---|---:|---:|---:|
| **SVM Linear** | 561 fitur | **96.27** | **96.31** | **0.0048** |
| Regresi Logistik | 561 fitur | 95.55 | 95.54 | 0.0069 |
| RBF-SVM (scaled) | 561 fitur | 95.22 | 95.15 | 1.1401 |
| Random Forest (200) | 561 fitur | 92.57 | 92.38 | 0.0264 |
| **BiLSTM-TPE** | 9 kanal mentah | **92.06** | **92.12** | 0.0348 |
| BiLSTM-Random | 9 kanal mentah | 91.57 | 91.66 | 0.0587 |
| LSTM-TPE | 9 kanal mentah | 90.67 | 90.76 | 0.0174 |
| BiLSTM-TPE (ablasi) | 3 kanal aksel. | 86.64 | 86.57 | 0.0335 |

---

## Cara Menjalankan Ulang Eksperimen

### 1. Menjalankan Notebook (Google Colab / Lokal)
```bash
pip install scikit-learn pandas matplotlib torch optuna
```
Buka `notebook/har_experiments.ipynb` dan jalankan seluruh sel secara berurutan. Sel pertama akan mengunduh dan mengekstrak `UCI HAR Dataset` secara otomatis dari repositori resmi UCI.

### 2. Kompilasi Laporan Akhir IEEE LaTeX
- **Via Overleaf (disarankan):** Unggah seluruh isi folder `laporan/` (`final_report.tex`, `references.bib`, dan folder `figures/`) ke proyek Overleaf baru, lalu klik **Recompile** dengan compiler `pdfLaTeX`.
- **Via Lokal (TeX Live / MiKTeX):**
  ```bash
  cd laporan
  pdflatex final_report.tex
  bibtex final_report
  pdflatex final_report.tex
  pdflatex final_report.tex
  ```
  
