Berikut README kamu yang sudah dirapikan dan penjelasannya dibuat **pakai bahasa Indonesia semua**:

---

# ✌️ Peace Blur Detector

Project Computer Vision sederhana yang secara otomatis akan memberikan efek blur pada webcam ketika terdeteksi gesture tangan **peace sign (✌️)**.

Project ini dikembangkan dan dikustomisasi oleh **Ezz** menggunakan Python, OpenCV, dan MediaPipe.

## Fitur

* Deteksi webcam secara real-time
* Pengenalan gesture peace sign
* Efek blur otomatis pada layar webcam
* Ringan dan sederhana
* Cocok untuk pemula yang belajar Computer Vision

## Requirements

* Python 3.13
* OpenCV
* MediaPipe

## Instalasi

Clone repository ini:

```bash
git clone https://github.com/zra04/foto-kita-blur.git
cd REPOSITORY
```

Install dependency yang dibutuhkan:

```bash
pip install -r requirements.txt
```

## Menjalankan Program

Jalankan aplikasi dengan perintah:

```bash
python blur.py
```

Tekan tombol `ESC` untuk menutup aplikasi.

## Cara Kerja

Aplikasi ini menggunakan webcam untuk menangkap video secara real-time.

MediaPipe akan mendeteksi titik-titik (landmark) pada tangan, lalu mengecek apakah jari telunjuk dan jari tengah terangkat, sementara jari manis dan kelingking dalam posisi turun.

Jika gesture **peace sign (✌️)** terdeteksi, maka frame webcam akan langsung diberi efek blur menggunakan OpenCV.

## Tech Stack

* Python
* OpenCV
* MediaPipe

## Struktur Project

```text
foto-kita-blur/
│
├── blur.py
├── hand_landmarker.task
├── requirements.txt
└── README.md
```

## Author

**Ezz**

Project Computer Vision ini dibuat untuk pembelajaran dan eksperimen menggunakan Python, OpenCV, dan MediaPipe.

---