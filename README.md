# Portofolio Praktikum Computer Vision (P1-P12) - Studi Kasus SIMUTEH

| | |
|---|---|
| Nama | Rikza Aidil Rifqi |
| NIM | 2330511084 (SEED 1084) |
| Kelas | TI-7B |
| Repository GitHub | https://github.com/USERNAME/NAMA-REPO |
| Tag versi terakhir | `v0.8-cnn` |

## Isi portofolio (satu folder per pertemuan)

| Folder | Isi |
|---|---|
| `Kode_EvalP1-4_2330511084/` | Laporan evaluasi P1-P4 (PDF), slide PPT evaluasi, notebook jawaban, README |
| `Kode_p5-p6_2330511084/` | Notebook praproses (P5) dan deteksi bercak (P6), laporan PDF, slide PPT, `src/`, `hasil/` |
| `Kode_P7_2330511084/` | Notebook segmentasi, progress report, `src/`, `hasil/`, `Kode_P7_2330511084.zip` |
| `Kode_P9_2330511084/` | Notebook ekstraksi fitur |
| `Kode_P10_2330511084/` | Notebook transformasi geometri dan pencocokan |
| `Kode_P11_2330511084/` | Notebook klasifikasi KNN dan SVM |
| `Kode_P12_2330511084/` | Notebook CNN dan transfer learning |

P8 adalah UTS sehingga tidak ada praktikum.

Setiap folder berisi `notebook/` (hasil run Colab), `src/` (kode modul), dan `hasil/` (tabel, gambar, parameter). Data citra dibuat otomatis oleh `src/buat_dataset_sintetis.py` dengan SEED dari NIM, sehingga tidak disertakan.

## Cara menjalankan

1. Buka notebook di Google Colab.
2. Pastikan NIM di sel identitas sudah benar (SEED diambil dari 4 digit terakhir NIM).
3. Pilih *Runtime > Restart session and run all*. Sel terakhir membuat `Kode_Pxx_NIM.zip`.

## Catatan bagian yang belum sempurna

- **P7, TUGAS 2.1:** anotasi manual hanya memakai 6 titik dan mencapai IoU 0,622, belum memenuhi target 0,95.
- **P7, TUGAS 4.1:** K-means K=3 tidak memisahkan bercak dari daun (IoU rerata 0,034), hasil dilaporkan apa adanya.
- **P10, Langkah 5.2:** `cv2.Stitcher` gagal pada data ini, sehingga panorama dibuat dengan cadangan pencocokan templat.
- **P10, Langkah 5.1:** tanpa pola acuan penjajaran ORB gagal; dengan penjajaran yang tepat hanya 2 dari 3 bercak baru terdeteksi.
- **P12:** CNN dari awal tidak mengungguli SVM fitur rekayasa karena data latih hanya 180 citra.
- Seluruh data bersifat sintetis. Hasil belum diuji pada foto daun teh nyata.

## Sumber kode dan bantuan AI

Sebagian kode pada sel TUGAS dan draf jawaban analisis disusun dengan bantuan asisten AI (Claude, Anthropic). Kode dan jawaban tersebut kemudian saya jalankan di Colab, saya cocokkan dengan output, dan saya pelajari. Modul pada `src/` adalah bawaan modul praktikum.
