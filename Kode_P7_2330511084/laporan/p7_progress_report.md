# Progress Report Pra-UTS SIMUTEH | Rikza Aidil Rifqi (2330511084)

1. Masalah dan pengguna: penilaian mutu daun teh oleh petugas sortir kelompok tani; keluaran kelas mutu, persen bercak, dan jumlah bercak.
2. Data citra dan izinnya: 60 citra sintetis (SEED 1084), 3 kelas x 5 kondisi cahaya; rencana akuisisi foto nyata dan izin: rencana foto daun teh asli dengan kamera ponsel pada beberapa kondisi cahaya, setelah meminta izin tertulis dari kelompok tani; belum ada foto nyata yang dikumpulkan
3. Rangkaian praproses: {"lebar": 640, "gamma": "auto", "clahe_clip": 1.0, "clahe_tile": 4, "clahe_otomatis": true, "batas_tidak_rata": 0.65, "penapis": "median", "kernel": 3, "sigma": 1.0, "tajam_k": 0.0}
4. Hasil segmentasi: metode mask daun terbaik = Otsu S + dirapikan (rerata IoU 0.994,
   kondisi terburuk kontras_rendah = 0.986);
   rangkaian P7: akurasi kelas 0.967, galat persen bercak 0.144,
   galat jumlah bercak 0.23, IoU bercak 0.821.
5. Umpan balik mitra atas overlay (hasil/p7_overlay_panel.png): belum ada umpan balik dari mitra; overlay akan ditunjukkan kepada petugas sortir untuk menilai batas daun dan bercak
6. Risiko dan rencana sesudah UTS: risiko: foto nyata memiliki latar, bayangan, dan jenis kerusakan yang lebih beragam daripada data sintetis; rencana: mengumpulkan foto nyata, membuat anotasi acuan, menguji ulang per kondisi cahaya, lalu lanjut ke ekstraksi fitur (P9) dan klasifikasi (P11)
