# Arus kas tahap 1 versi full Rumah Tropis 65 (layout 10 × 15)

Dibuat oleh `viewer/tools/rumah-tropis/arus_kas.py` dari isi tahap 1 [rab.md](rab.md), jadwal [kurva-s.md](kurva-s.md), dan [belanja-tahap-1.md](belanja-tahap-1.md). Kurva S menghitung nilai pekerjaan yang selesai tiap minggu; dokumen ini menghitung uang yang keluar dari kantong pemilik tiap minggu. Versi full, prioritas pemilik sejak 15-12-2026. Versi hemat tetap disimpan: [arus-kas-tahap-1-hemat.md](arus-kas-tahap-1-hemat.md).

## Ringkasan

- Sisa tahap 1 yang perlu disiapkan Rp 392.780.488 = arus kas terjadwal Rp 357.073.171 + tak terduga 10% Rp 35.707.317 yang disimpan, tidak dijadwalkan.
- Minggu dengan uang keluar terbesar: minggu 13, Rp 68.653.975, termasuk bahan Rufingku untuk pekerjaan 5 Rp 57.146.100.
- Dana yang harus siap di awal tiap blok 4 minggu: minggu 1 s.d. 4: Rp 38.456.165; minggu 5 s.d. 8: Rp 37.481.340; minggu 9 s.d. 12: Rp 52.778.663; minggu 13 s.d. 16: Rp 119.406.801; minggu 17 s.d. 20: Rp 69.735.256; minggu 21 s.d. 24: Rp 33.458.458; minggu 25 s.d. 26: Rp 5.756.489.
- Minggu 1 s.d. 12 (pondasi sampai dinding): Rp 128.716.168. Minggu 13 s.d. 26 (pesan Rufingku, ring balok, kusen, atap, listrik, pipa, isi KM, acian, pembersihan akhir): Rp 228.357.003, 64% dari arus kas terjadwal dalam 14 minggu terakhir.
- Material milik (semen 200 sak, pasir, batu belah, split 12 m³, bata) sudah dibayar: nilainya Rp 55.887.105 mengurangi belanja bahan di minggu pemakaiannya.
- Versi full Rp 42.780.488 di atas batas Rp 350.000.000. Tanpa memakai tak terduga pun, arus kas terjadwal sudah Rp 7.073.171 di atas batas: uang keluar kumulatif melewati Rp 350.000.000 di minggu 24. Dana tambahan harus sudah ada sebelum minggu 24, atau pekerjaan sesudahnya ditunda.
- Belum ada di arus kas dan RAB full (perlu dana tambahan): ongkir Rufingku Rp 2.597.737 s.d. Rp 7.793.212 saat barang tiba (sebelum minggu 16); selisih anti rayap bergaransi sampai Rp 1.274.175 (belanja-tahap-1.md); upah lebih besar bila regu dibayar penuh setiap hari jadwal (tukang-tahap-1.md).

## Cara menghitung

- Pekerjaan regu: bahan = harga pasar pos dikurangi porsi upah (rab.py), dibeli seminggu sebelum dipakai dan dibagi rata ke hari kerjanya; persiapan, pondasi tiang teras, selongsong AC, dan lapisan kedap KM dibayar saat pekerjaannya mulai; pembersihan akhir dibayar sebagai upah. Upah tukang, kenek, dan kepala tukang dibayar tiap Sabtu menurut hari kerja minggu itu.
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

Kode pekerjaan sama dengan [kurva-s.md](kurva-s.md). Bahan = belanja bahan pekerjaan regu sebelum dikurangi milik; Milik = nilai material milik yang dipakai (sudah dibayar, pengurang).

| Minggu | Pekerjaan | Bahan | Milik | Upah regu | Borongan | Uang keluar | Kumulatif |
|---|---|---:|---:|---:|---:|---:|---:|
| 1 | 0 | Rp 6.511.209 | −Rp 518.149 | Rp 0 | Rp 0 | **Rp 5.993.061** | Rp 5.993.061 |
| 2 | 1a | Rp 5.333.901 | −Rp 5.333.901 | Rp 1.409.246 | Rp 0 | **Rp 1.409.246** | Rp 7.402.306 |
| 3 | 1a, 1b | Rp 10.145.247 | −Rp 7.885.605 | Rp 1.927.471 | Rp 0 | **Rp 4.187.113** | Rp 11.589.420 |
| 4 | 1b | Rp 8.859.139 | −Rp 5.078.977 | Rp 2.186.583 | Rp 20.900.000 | **Rp 26.866.745** | Rp 38.456.165 |
| 5 | 1b, 1c | Rp 4.986.516 | −Rp 1.164.940 | Rp 2.382.114 | Rp 0 | **Rp 6.203.689** | Rp 44.659.854 |
| 6 | 1c, 1d, 2a, 2c | Rp 5.355.311 | −Rp 1.733.665 | Rp 1.697.320 | Rp 1.750.000 | **Rp 7.068.966** | Rp 51.728.820 |
| 7 | 2a, 2c, 2b, 2d | Rp 7.454.868 | −Rp 6.150.853 | Rp 930.658 | Rp 7.067.320 | **Rp 9.301.992** | Rp 61.030.812 |
| 8 | 2c, 2b, 2d, 2e, 3 | Rp 9.607.840 | −Rp 6.120.831 | Rp 1.642.751 | Rp 9.776.932 | **Rp 14.906.693** | Rp 75.937.505 |
| 9 | 2c, 3, 4a | Rp 9.934.596 | −Rp 5.629.766 | Rp 2.914.623 | Rp 0 | **Rp 7.219.453** | Rp 83.156.958 |
| 10 | 2c, 4a | Rp 9.694.596 | −Rp 5.629.766 | Rp 3.074.522 | Rp 0 | **Rp 7.139.352** | Rp 90.296.309 |
| 11 | 2c, 4a | Rp 9.694.596 | −Rp 4.181.251 | Rp 3.074.522 | Rp 20.900.000 | **Rp 29.487.867** | Rp 119.784.176 |
| 12 | 4a | Rp 9.694.596 | −Rp 3.837.126 | Rp 3.074.522 | Rp 0 | **Rp 8.931.992** | Rp 128.716.168 |
| 13 | 4a | Rp 8.833.256 | −Rp 399.903 | Rp 3.074.522 | Rp 57.146.100 | **Rp 68.653.975** | Rp 197.370.143 |
| 14 | 4b | Rp 0 | Rp 0 | Rp 2.577.645 | Rp 0 | **Rp 2.577.645** | Rp 199.947.788 |
| 15 | - | Rp 0 | Rp 0 | Rp 0 | Rp 19.162.000 | **Rp 19.162.000** | Rp 219.109.788 |
| 16 | 5 | Rp 0 | Rp 0 | Rp 0 | Rp 29.013.181 | **Rp 29.013.181** | Rp 248.122.969 |
| 17 | 5 | Rp 0 | Rp 0 | Rp 0 | Rp 0 | **Rp 0** | Rp 248.122.969 |
| 18 | 5 | Rp 0 | Rp 0 | Rp 0 | Rp 0 | **Rp 0** | Rp 248.122.969 |
| 19 | 5, 6b, 7, 6a | Rp 1.628.508 | −Rp 291.829 | Rp 0 | Rp 34.438.181 | **Rp 35.774.860** | Rp 283.897.829 |
| 20 | 6b, 7, 6a, 7b, 8a | Rp 3.257.016 | −Rp 583.657 | Rp 1.533.512 | Rp 29.753.525 | **Rp 33.960.395** | Rp 317.858.225 |
| 21 | 8a | Rp 5.345.374 | −Rp 698.379 | Rp 3.067.023 | Rp 0 | **Rp 7.714.019** | Rp 325.572.243 |
| 22 | 8a, 8b, 10a, 8c, 9 | Rp 1.219.919 | Rp 0 | Rp 2.117.807 | Rp 10.192.500 | **Rp 13.530.226** | Rp 339.102.469 |
| 23 | 10a, 10b | Rp 0 | Rp 0 | Rp 0 | Rp 10.092.500 | **Rp 10.092.500** | Rp 349.194.969 |
| 24 | - | Rp 2.584.933 | −Rp 463.220 | Rp 0 | Rp 0 | **Rp 2.121.713** | Rp 351.316.682 |
| 25 | 8d | Rp 1.033.973 | −Rp 185.288 | Rp 2.434.145 | Rp 0 | **Rp 3.282.831** | Rp 354.599.513 |
| 26 | 8d, 10c | Rp 0 | Rp 0 | Rp 2.473.658 | Rp 0 | **Rp 2.473.658** | Rp 357.073.171 |
|  | **Jumlah** | **Rp 121.175.392** | **−Rp 55.887.105** | **Rp 41.592.644** | **Rp 250.192.240** | **Rp 357.073.171** |  |

## Pembayaran borongan

| Minggu | Pembayaran | Jumlah |
|---|---|---:|
| 4 | tukang septic dan sumur 2c pesan 50% | Rp 20.900.000 |
| 6 | tukang pipa 2a mulai 50% | Rp 1.750.000 |
| 7 | tukang pipa 2a selesai 50% | Rp 1.750.000 |
| 7 | tukang pipa 2b mulai 50% | Rp 5.317.320 |
| 8 | tukang pipa 2b selesai 50% | Rp 5.317.320 |
| 8 | aplikator anti rayap 2e selesai 100% | Rp 4.459.612 |
| 11 | tukang septic dan sumur 2c selesai 50% | Rp 20.900.000 |
| 13 | bahan Rufingku untuk pekerjaan 5 | Rp 57.146.100 |
| 15 | aplikator kusen 7 pesan 50% | Rp 19.162.000 |
| 16 | aplikator atap 5 mulai 50% | Rp 29.013.181 |
| 19 | aplikator atap 5 selesai 50% | Rp 29.013.181 |
| 19 | tukang pipa 6b mulai 50% | Rp 1.750.000 |
| 19 | tukang listrik 6a mulai 50% | Rp 3.675.000 |
| 20 | tukang pipa 6b selesai 50% | Rp 1.750.000 |
| 20 | aplikator kusen 7 selesai 50% | Rp 19.162.000 |
| 20 | tukang listrik 6a selesai 50% | Rp 3.675.000 |
| 20 | aplikator gipsum 7b mulai 50% | Rp 2.583.262 |
| 20 | aplikator gipsum 7b selesai 50% | Rp 2.583.262 |
| 22 | tukang listrik 10a mulai 50% | Rp 5.692.500 |
| 22 | tukang pipa 8c mulai 50% | Rp 2.250.000 |
| 22 | tukang pipa 8c selesai 50% | Rp 2.250.000 |
| 23 | tukang listrik 10a selesai 50% | Rp 5.692.500 |
| 23 | tukang pipa 10b mulai 50% | Rp 2.200.000 |
| 23 | tukang pipa 10b selesai 50% | Rp 2.200.000 |

## Saran

- Siapkan dana per blok 4 minggu di depan, bukan sekaligus. Dana untuk minggu 13 s.d. 16 (Rufingku, DP kusen, DP atap) harus sudah ada sebelum minggu 13: Rp 119.406.801.
- Catat setiap pembayaran (tanggal, toko atau tukang, barang, jumlah, nota) dan bandingkan dengan kolom Kumulatif tiap Sabtu; selisih besar berarti harga atau volume berubah, cek sebelum lanjut belanja.
- Tak terduga tidak dipakai untuk menambah pekerjaan; pakai hanya untuk ongkir, selisih harga, dan perbaikan yang tidak terduga.
