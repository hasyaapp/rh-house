# Arus kas tahap 1 versi hemat Rumah Tropis 65 (layout 10 × 15)

Dibuat oleh `viewer/tools/rumah-tropis/arus_kas.py` dari paket hemat [rab-hemat-tahap-1.md](rab-hemat-tahap-1.md), jadwal [kurva-s-hemat.md](kurva-s-hemat.md), dan [belanja-tahap-1-hemat.md](belanja-tahap-1-hemat.md). Kurva S menghitung nilai pekerjaan yang selesai tiap minggu; dokumen ini menghitung uang yang keluar dari kantong pemilik tiap minggu. Versi hemat dikesampingkan pemilik 15-12-2026 dan tetap disimpan tanpa diubah; prioritas versi full: [arus-kas-tahap-1.md](arus-kas-tahap-1.md).

## Ringkasan

- Sisa tahap 1 yang perlu disiapkan Rp 334.638.278 = arus kas terjadwal Rp 304.216.617 + tak terduga 10% Rp 30.421.661 yang disimpan, tidak dijadwalkan.
- Minggu dengan uang keluar terbesar: minggu 15, Rp 62.607.067, termasuk bahan Rufingku untuk pekerjaan 5 Rp 51.560.700.
- Dana yang harus siap di awal tiap blok 4 minggu: minggu 1 s.d. 4: Rp 25.083.715; minggu 5 s.d. 8: Rp 47.750.508; minggu 9 s.d. 12: Rp 28.073.771; minggu 13 s.d. 16: Rp 102.855.190; minggu 17 s.d. 20: Rp 47.968.955; minggu 21 s.d. 23: Rp 52.484.477.
- Minggu 1 s.d. 14 (pondasi sampai dinding): Rp 117.931.243. Minggu 15 s.d. 23 (pesan Rufingku, ring balok, kusen, atap, listrik, pipa, isi KM): Rp 186.285.373, 61% dari arus kas terjadwal dalam 9 minggu terakhir.
- Material milik (semen 200 sak, pasir, batu belah, split 12 m³, bata) sudah dibayar: nilainya Rp 54.330.248 mengurangi belanja bahan di minggu pemakaiannya.
- Belum ada di arus kas dan RAB hemat (dibayar dari tak terduga bila tidak ada dana tambahan): ongkir Rufingku Rp 2.343.769 s.d. Rp 7.031.306 saat barang tiba (sebelum minggu 18); selisih anti rayap bergaransi sampai Rp 1.274.175 (belanja-tahap-1-hemat.md); upah lebih besar bila regu dibayar penuh setiap hari jadwal (tukang-tahap-1-hemat.md).

## Cara menghitung

- Pekerjaan regu: bahan = harga pasar pos dikurangi porsi upah (rab.py), dibeli seminggu sebelum dipakai dan dibagi rata ke hari kerjanya; sewa turap, isi septic, tutup pracetak, dan persiapan dibayar saat pekerjaannya mulai. Upah tukang, kenek, dan kepala tukang dibayar tiap Sabtu menurut hari kerja minggu itu.
- Material milik dipakai lebih dulu sampai habis (urutan jadwal); nilainya (harga milik di rab.py) dikurangi dari bahan yang dibeli minggu itu, jadi minggu awal hampir tanpa belanja bahan. Bila nilainya lebih besar dari belanja minggu itu, sisanya mengurangi belanja minggu berikutnya.
- Pekerjaan borongan (bahan dan pasang satu penyedia) dibayar menurut tabel di bawah; termin ini anggapan, pakai termin yang disepakati di surat penawaran dan geser minggunya.

| Pelaksana | Cara bayar (anggapan) | Pesan sebelum mulai |
|---|---|---|
| aplikator anti rayap | penuh saat selesai, bersama surat garansi | 2 minggu |
| aplikator atap | bahan Rufingku penuh saat pesan; sisanya 50% saat mulai, 50% saat selesai | 3 minggu |
| aplikator gipsum | 50% saat mulai (bahan rangka dan papan), 50% saat selesai | 2 minggu |
| aplikator kusen | 50% saat pesan sesudah ukur lubang, 50% saat selesai | 4 minggu |
| tukang listrik | 50% saat mulai (bahan), 50% sesudah uji | - |
| tukang pipa | 50% saat mulai (bahan), 50% sesudah uji | - |
| tukang septic dan sumur | 50% saat pesan buis dan bak, 50% saat selesai | 2 minggu |

## Uang keluar per minggu

Kode pekerjaan sama dengan [kurva-s-hemat.md](kurva-s-hemat.md). Bahan = belanja bahan pekerjaan regu sebelum dikurangi milik; Milik = nilai material milik yang dipakai (sudah dibayar, pengurang).

| Minggu | Pekerjaan | Bahan | Milik | Upah regu | Borongan | Uang keluar | Kumulatif |
|---|---|---:|---:|---:|---:|---:|---:|
| 1 | 0 | Rp 6.511.209 | −Rp 518.149 | Rp 0 | Rp 0 | **Rp 5.993.061** | Rp 5.993.061 |
| 2 | 1a | Rp 5.764.193 | −Rp 5.764.193 | Rp 1.409.246 | Rp 0 | **Rp 1.409.246** | Rp 7.402.306 |
| 3 | 1a, 1b | Rp 8.390.684 | −Rp 8.390.684 | Rp 2.048.948 | Rp 0 | **Rp 2.048.948** | Rp 9.451.254 |
| 4 | 1b | Rp 9.445.582 | −Rp 4.531.920 | Rp 2.368.799 | Rp 8.350.000 | **Rp 15.632.461** | Rp 25.083.715 |
| 5 | 1b, 1c | Rp 5.274.344 | −Rp 776.627 | Rp 2.508.030 | Rp 0 | **Rp 7.005.746** | Rp 32.089.462 |
| 6 | 1c, 1d, 2a, 2c, 2f | Rp 7.350.000 | Rp 0 | Rp 2.013.507 | Rp 1.750.000 | **Rp 11.113.507** | Rp 43.202.969 |
| 7 | 2a, 2c, 2f, 2b | Rp 5.196.402 | −Rp 1.300.249 | Rp 2.237.386 | Rp 12.384.640 | **Rp 18.518.180** | Rp 61.721.149 |
| 8 | 2c, 2f, 2d | Rp 6.101.298 | −Rp 5.154.910 | Rp 1.816.686 | Rp 8.350.000 | **Rp 11.113.074** | Rp 72.834.224 |
| 9 | 2d, 2e, 3 | Rp 3.413.020 | −Rp 2.858.719 | Rp 1.522.894 | Rp 4.459.612 | **Rp 6.536.808** | Rp 79.371.032 |
| 10 | 3, 2g | Rp 10.472.184 | −Rp 3.753.177 | Rp 1.245.446 | Rp 0 | **Rp 7.964.453** | Rp 87.335.485 |
| 11 | 2g, 4a | Rp 9.854.527 | −Rp 5.629.766 | Rp 2.307.316 | Rp 0 | **Rp 6.532.077** | Rp 93.867.562 |
| 12 | 4a | Rp 9.614.527 | −Rp 5.629.766 | Rp 3.055.672 | Rp 0 | **Rp 7.040.433** | Rp 100.907.995 |
| 13 | 4a | Rp 9.614.527 | −Rp 4.480.024 | Rp 3.055.672 | Rp 0 | **Rp 8.190.175** | Rp 109.098.170 |
| 14 | 4a | Rp 9.614.527 | −Rp 3.837.126 | Rp 3.055.672 | Rp 0 | **Rp 8.833.073** | Rp 117.931.243 |
| 15 | 4a | Rp 8.963.468 | −Rp 972.774 | Rp 3.055.672 | Rp 51.560.700 | **Rp 62.607.067** | Rp 180.538.310 |
| 16 | 4a, 4b | Rp 1.472.209 | −Rp 66.651 | Rp 2.657.316 | Rp 19.162.000 | **Rp 23.224.875** | Rp 203.763.185 |
| 17 | 4b | Rp 0 | Rp 0 | Rp 429.608 | Rp 0 | **Rp 429.608** | Rp 204.192.792 |
| 18 | 5 | Rp 0 | Rp 0 | Rp 0 | Rp 20.290.696 | **Rp 20.290.696** | Rp 224.483.489 |
| 19 | 5 | Rp 0 | Rp 0 | Rp 0 | Rp 0 | **Rp 0** | Rp 224.483.489 |
| 20 | 5, 6b, 7, 6a | Rp 2.358.892 | −Rp 338.437 | Rp 0 | Rp 25.228.196 | **Rp 27.248.651** | Rp 251.732.140 |
| 21 | 6b, 7, 6a, 8a, 7b, 8b, 10a | Rp 3.229.785 | −Rp 327.079 | Rp 1.104.957 | Rp 34.471.025 | **Rp 38.478.688** | Rp 290.210.828 |
| 22 | 8b, 10a, 8c, 9, 10b | Rp 0 | Rp 0 | Rp 550.789 | Rp 8.250.000 | **Rp 8.800.789** | Rp 299.011.617 |
| 23 | 10a | Rp 0 | Rp 0 | Rp 0 | Rp 5.205.000 | **Rp 5.205.000** | Rp 304.216.617 |
|  | **Jumlah** | **Rp 122.641.378** | **−Rp 54.330.248** | **Rp 36.443.617** | **Rp 199.461.870** | **Rp 304.216.617** |  |

## Pembayaran borongan

| Minggu | Pembayaran | Jumlah |
|---|---|---:|
| 4 | tukang septic dan sumur 2c pesan 50% | Rp 8.350.000 |
| 6 | tukang pipa 2a mulai 50% | Rp 1.750.000 |
| 7 | tukang pipa 2a selesai 50% | Rp 1.750.000 |
| 7 | tukang pipa 2b mulai 50% | Rp 5.317.320 |
| 7 | tukang pipa 2b selesai 50% | Rp 5.317.320 |
| 8 | tukang septic dan sumur 2c selesai 50% | Rp 8.350.000 |
| 9 | aplikator anti rayap 2e selesai 100% | Rp 4.459.612 |
| 15 | bahan Rufingku untuk pekerjaan 5 | Rp 51.560.700 |
| 16 | aplikator kusen 7 pesan 50% | Rp 19.162.000 |
| 18 | aplikator atap 5 mulai 50% | Rp 20.290.696 |
| 20 | aplikator atap 5 selesai 50% | Rp 20.290.696 |
| 20 | tukang pipa 6b mulai 50% | Rp 1.750.000 |
| 20 | tukang listrik 6a mulai 50% | Rp 3.187.500 |
| 21 | tukang pipa 6b selesai 50% | Rp 1.750.000 |
| 21 | aplikator kusen 7 selesai 50% | Rp 19.162.000 |
| 21 | tukang listrik 6a selesai 50% | Rp 3.187.500 |
| 21 | aplikator gipsum 7b mulai 50% | Rp 2.583.262 |
| 21 | aplikator gipsum 7b selesai 50% | Rp 2.583.262 |
| 21 | tukang listrik 10a mulai 50% | Rp 5.205.000 |
| 22 | tukang pipa 8c mulai 50% | Rp 2.250.000 |
| 22 | tukang pipa 8c selesai 50% | Rp 2.250.000 |
| 22 | tukang pipa 10b mulai 50% | Rp 1.875.000 |
| 22 | tukang pipa 10b selesai 50% | Rp 1.875.000 |
| 23 | tukang listrik 10a selesai 50% | Rp 5.205.000 |

## Saran

- Siapkan dana per blok 4 minggu di depan, bukan sekaligus. Dana untuk minggu 15 s.d. 18 (Rufingku, DP kusen, DP atap) harus sudah ada sebelum minggu 15: Rp 106.552.245.
- Catat setiap pembayaran (tanggal, toko atau tukang, barang, jumlah, nota) dan bandingkan dengan kolom Kumulatif tiap Sabtu; selisih besar berarti harga atau volume berubah, cek sebelum lanjut belanja.
- Tak terduga tidak dipakai untuk menambah pekerjaan; pakai hanya untuk ongkir, selisih harga, dan perbaikan yang tidak terduga.
