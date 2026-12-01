# Pengenalan Angka Bahasa Isyarat Indonesia (BISINDO) Real-Time

Sistem pengenalan angka Bahasa Isyarat Indonesia (**BISINDO 0–9**) secara *real-time* menggunakan kamera standar dengan membandingkan dua pendekatan klasifikasi: **Landmark-MLP** berbasis titik sendi tangan (MediaPipe Hands) dan **ROI-2D-CNN** berbasis potongan citra *grayscale*, serta penggabungan keduanya melalui mode **HYBRID**.

- **Kelompok 5:**
  - Papa Khafid Saibuna (`2409020017`)
  - Intan Rizky Yuniar (`24090620034`)
- **Mata Kuliah:** Teori Computer Vision — Semester Ganjil
- **Dosen Pengampu:** Dr. Aris Nasuha S.Si., M.T.
- **Program Studi:** Teknik Elektronika, Fakultas Vokasi, Universitas Negeri Yogyakarta (2026)

---

## Tautan Proyek & Dataset
- **Video Demo Aplikasi:** [Tonton di YouTube](https://youtu.be/M6268M0jLUg)
- **Dataset Pribadi (`raw_webcam`):** [Google Drive](https://drive.google.com/drive/folders/1SeSDoYOqSzhcUmfkDgdtcOOEkKDVUcKT?usp=sharing)
- **Dataset Publik (`raw_public`):** [Google Drive](https://drive.google.com/drive/folders/15kNeiJJqvxYxYBqMzzgJAPbfa50_-CMg?usp=sharing)

---

## Struktur Direktori Proyek

```text
UAS_Kelompok 5_ Angka BISINDO/
├── data/
│   └── bisindo_digits_dataset.npz   # Dataset terproses (1.767 sampel valid)
├── models/
│   ├── landmark_mlp_best.pt         # Bobot terbaik model Landmark-MLP
│   └── roi_cnn2d_best.pt            # Bobot terbaik model ROI-2D-CNN
├── reports/                         # Hasil evaluasi, confusion matrix & grafik pelatihan
├── src/
│   ├── __init__.py
│   ├── app_realtime.py              # Aplikasi inferensi kamera real-time dengan HUD
│   ├── capture_webcam.py            # Utilitas pengambilan gambar webcam
│   ├── collect_webcam.py            # Pengumpulan dataset per kelas angka (0–9)
│   ├── evaluate.py                  # Evaluasi metrik kuantitatif & latensi pada test set
│   ├── prepare_dataset.py           # Penyaringan MediaPipe & pembagian train/val/test
│   ├── preprocessing.py             # Ekstraksi 21 hand landmarks & ROI 128x128
│   └── train.py                     # Pelatihan Landmark-MLP & ROI-2D-CNN (+ augmentasi rotasi)
├── LAPORAN PRAKTIKUM TEORI COMPUTER VISION.docx
├── Pengenalan Angka Bahasa Isyarat (BISINDO) Real-Time.pdf
├── requirements.txt
└── README.md
```
