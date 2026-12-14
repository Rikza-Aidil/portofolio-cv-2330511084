# SIMUTEH - Evaluasi Praktikum P1-P4 Computer Vision
Nama: Rikza Aidil Rifqi | NIM: 2330511084 | Kelas: TI-7B | SEED: 1084

## Cara menjalankan
1. `pip install -r requirements.txt`
2. Dari folder utama: `python src/buat_dataset_sintetis.py`
3. Jalankan notebook di folder `notebook/` dari awal sampai akhir.

## Ringkasan hasil
- Kanal terpilih: R (KB tertinggi pada semua kondisi cahaya)
- Praproses final: {"gamma": "auto", "clahe_clip": 1.0, "clahe_tile": 4, "clahe_otomatis": true, "penapis": "median", "kernel": 3}
- Rerata KB sesudah praproses per kondisi: {'bayangan': 8.84, 'gelap': 10.53, 'kontras_rendah': 7.8, 'normal': 13.01, 'terang': 11.86}
