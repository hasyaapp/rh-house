# Jadwal dan kurva S tahap 1 versi hemat Rumah Tropis 65 (layout 10 × 15)

Dibuat oleh `viewer/tools/rumah-tropis/jadwal_hemat.py` dari `hemat.py` dan `jadwal.py`: pos, volume, dan harga tahap 1 sama dengan [rab-hemat-tahap-1.md](rab-hemat-tahap-1.md); regu, produktivitas, dan urutan langkah sama dengan jadwal versi full [kurva-s.md](kurva-s.md), yang tidak diubah. Bila RAB berubah, jalankan ulang `rab.py`, `hemat.py`, lalu `jadwal_hemat.py`. Paket hemat dikesampingkan pemilik 15-12-2026 dan tetap disimpan; prioritas versi full: [versi-full.md](versi-full.md).

## Tahap 1

- Lama rencana 134 hari kerja, 23 minggu (6 hari kerja seminggu), ±5,2 bulan, dari persiapan sampai pindah masuk; versi full 155 hari kerja, 26 minggu.
- Bobot tiap pekerjaan = harga swakelola tahap 1 versi hemat pos RAB di dalamnya, dari tabel "Swakelola versi hemat" di rab-hemat-tahap-1.md: jumlah Rp 358.546.865, sebelum tak terduga 10% yang tidak dijadwalkan. Cara membagi harga ke pekerjaan sama dengan kurva-s.md.
- Regu bekerja 102 hari kerja di jadwal ini (versi full 105). RAB hemat menghitung ±82 hari untuk pekerjaan tukang saja; selisihnya persiapan, selongsong AC, kedap air KM, bagian septic tank yang bukan pekerjaan tukang, dan pembulatan tiap pekerjaan ke hari penuh.
- Regu tidak bekerja (dipulangkan atau dipakai di tempat lain, tidak dibayar) pada:
  - hari kerja ke-51 (minggu 9), menunggu 2e anti rayap di bawah lantai
  - hari kerja ke-98 s.d. 122 (minggu 17 s.d. 21), menunggu 6a pipa dan dus listrik, titik cadangan, arde

![Kurva S tahap 1 versi hemat](kurva-s-hemat.png)

### Jadwal pekerjaan

No = langkah di pegangan-tahapan.md; 2f dan 2g septic tank oleh regu. Hari kerja = lama pekerjaan dari volume, sebelum dibulatkan.

| No | Pekerjaan | Pelaksana | Hari kerja | Minggu ke | Harga swakelola | Bobot |
|---|---|---|---:|---|---:|---:|
| 0 | Persiapan, ukur ulang, bouwplank, gudang kerja | regu | 6,0 | 1 | Rp 6.000.000 | 1,67% |
| 1a | Galian pondasi, pasir bawah pondasi | regu | 7,1 | 2 s.d. 3 | Rp 2.560.607 | 0,71% |
| 1b | Pondasi batu kali | regu | 11,4 | 3 s.d. 5 | Rp 21.518.966 | 6,00% |
| 1c | Sloof dan selongsong di pondasi | regu | 5,3 | 5 s.d. 6 | Rp 12.550.676 | 3,50% |
| 1d | Urugan tanah kembali | regu | 1,5 | 6 | Rp 408.497 | 0,11% |
| 2a | Pipa air bawah lantai dan ujinya | tukang pipa | 5,0 | 6 s.d. 7 | Rp 3.500.000 | 0,98% |
| 2c | Bak pengendap, sumur resapan | tukang septic dan sumur | 11,0 | 6 s.d. 8 | Rp 16.700.000 | 4,66% |
| 2f | Septic tank ST-U1 oleh regu: galian, turap, lantai kerja, beton | regu | 10,9 | 6 s.d. 8 | Rp 16.326.875 | 4,55% |
| 2b | Pipa luar, lubang pembersih | tukang pipa | 4,8 | 7 | Rp 10.634.640 | 2,97% |
| 2d | Urugan lantai dari sisa tanah galian dan tanah beli, pasir bawah rabat | regu | 4,4 | 8 s.d. 9 | Rp 4.948.993 | 1,38% |
| 2e | Anti rayap di bawah lantai | aplikator anti rayap | 0,8 | 9 | Rp 4.459.612 | 1,24% |
| 3 | Rabat lantai | regu | 4,2 | 9 s.d. 10 | Rp 9.407.659 | 2,62% |
| 2g | Septic tank ST-U1 oleh regu: uji kedap, plester, coating, isi, tutup, pipa udara, urugan | regu | 5,1 | 10 s.d. 11 | Rp 5.228.104 | 1,46% |
| 4a | Bata, roster, kolom praktis, latei, selongsong AC | regu | 28,8 | 11 s.d. 16 | Rp 61.479.295 | 17,15% |
| 4b | Ring balok dan selongsong listrik | regu | 5,3 | 16 s.d. 17 | Rp 11.410.901 | 3,18% |
| 5 | Rangka atap, Rufingku, wuwungan | aplikator atap | 12,6 | 18 s.d. 20 | Rp 92.142.092 | 25,70% |
| 6b | Pipa air di dinding | tukang pipa | 5,0 | 20 s.d. 21 | Rp 3.500.000 | 0,98% |
| 7 | Kusen aluminium, jendela, pintu luar | aplikator kusen | 4,7 | 20 s.d. 21 | Rp 38.324.000 | 10,69% |
| 6a | Pipa dan dus listrik, titik cadangan, arde | tukang listrik | 5,8 | 20 s.d. 21 | Rp 6.375.000 | 1,78% |
| 8a | Plester KM belakang dan tepi teras, tanpa acian | regu | 1,0 | 21 | Rp 1.354.939 | 0,38% |
| 7b | Partisi gipsum ruang kerja dan dinding TV dengan dus listriknya | aplikator gipsum | 2,6 | 21 | Rp 5.166.525 | 1,44% |
| 8b | KM belakang: kedap air, keramik; keramik lantai ruang cuci | regu | 2,7 | 21 s.d. 22 | Rp 4.383.283 | 1,22% |
| 10a | Kabel, saklar, stop kontak, lampu, panel, uji listrik | tukang listrik | 7,7 | 21 s.d. 23 | Rp 10.410.000 | 2,90% |
| 8c | Isi KM belakang | tukang pipa | 1,0 | 22 | Rp 4.500.000 | 1,26% |
| 9 | Rabat teras dan anak tangga | regu | 0,7 | 22 | Rp 1.506.200 | 0,42% |
| 10b | Pompa, area cuci, uji air | tukang pipa | 2,0 | 22 | Rp 3.750.000 | 1,05% |
| 10c | Pembersihan akhir oleh pemilik, pindah masuk | pemilik | 0,0 | 23 | Rp 0 | 0,00% |
| | **Jumlah** | | | | **Rp 358.546.865** | **100,00%** |

### Bobot per minggu

Dalam persen.

| No | Pekerjaan | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | Persiapan, ukur ulang, bouwplank, gudang kerja | 1,67 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 1a | Galian pondasi, pasir bawah pondasi |  | 0,54 | 0,18 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 1b | Pondasi batu kali |  |  | 2,00 | 3,00 | 1,00 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 1c | Sloof dan selongsong di pondasi |  |  |  |  | 2,33 | 1,17 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 1d | Urugan tanah kembali |  |  |  |  |  | 0,11 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 2a | Pipa air bawah lantai dan ujinya |  |  |  |  |  | 0,78 | 0,20 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 2c | Bak pengendap, sumur resapan |  |  |  |  |  | 1,69 | 2,54 | 0,42 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 2f | Septic tank ST-U1 oleh regu: galian, turap, lantai kerja, beton |  |  |  |  |  | 0,83 | 2,48 | 1,24 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 2b | Pipa luar, lubang pembersih |  |  |  |  |  |  | 2,97 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 2d | Urugan lantai dari sisa tanah galian dan tanah beli, pasir bawah rabat |  |  |  |  |  |  |  | 0,83 | 0,55 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 2e | Anti rayap di bawah lantai |  |  |  |  |  |  |  |  | 1,24 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 3 | Rabat lantai |  |  |  |  |  |  |  |  | 1,57 | 1,05 |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 2g | Septic tank ST-U1 oleh regu: uji kedap, plester, coating, isi, tutup, pipa udara, urugan |  |  |  |  |  |  |  |  |  | 0,97 | 0,49 |  |  |  |  |  |  |  |  |  |  |  |  |
| 4a | Bata, roster, kolom praktis, latei, selongsong AC |  |  |  |  |  |  |  |  |  |  | 2,37 | 3,55 | 3,55 | 3,55 | 3,55 | 0,59 |  |  |  |  |  |  |  |
| 4b | Ring balok dan selongsong listrik |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 2,65 | 0,53 |  |  |  |  |  |  |
| 5 | Rangka atap, Rufingku, wuwungan |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 9,88 | 11,86 | 3,95 |  |  |  |
| 6b | Pipa air di dinding |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0,78 | 0,20 |  |  |
| 7 | Kusen aluminium, jendela, pintu luar |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 8,55 | 2,14 |  |  |
| 6a | Pipa dan dus listrik, titik cadangan, arde |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 1,19 | 0,59 |  |  |
| 8a | Plester KM belakang dan tepi teras, tanpa acian |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0,38 |  |  |
| 7b | Partisi gipsum ruang kerja dan dinding TV dengan dus listriknya |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 1,44 |  |  |
| 8b | KM belakang: kedap air, keramik; keramik lantai ruang cuci |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0,82 | 0,41 |  |
| 10a | Kabel, saklar, stop kontak, lampu, panel, uji listrik |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0,36 | 2,18 | 0,36 |
| 8c | Isi KM belakang |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 1,26 |  |
| 9 | Rabat teras dan anak tangga |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0,42 |  |
| 10b | Pompa, area cuci, uji air |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 1,05 |  |
| 10c | Pembersihan akhir oleh pemilik, pindah masuk |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| | **Rencana per minggu** | **1,67** | **0,54** | **2,18** | **3,00** | **3,33** | **4,58** | **8,19** | **2,49** | **3,37** | **2,02** | **2,85** | **3,55** | **3,55** | **3,55** | **3,55** | **3,24** | **0,53** | **9,88** | **11,86** | **14,47** | **5,92** | **5,31** | **0,36** |
| | **Rencana kumulatif** | **1,67** | **2,21** | **4,39** | **7,39** | **10,72** | **15,31** | **23,49** | **25,99** | **29,36** | **31,38** | **34,23** | **37,78** | **41,32** | **44,87** | **48,42** | **51,66** | **52,19** | **62,08** | **73,94** | **88,41** | **94,33** | **99,64** | **100,00** |

### Rencana biaya per minggu

Harga swakelola tanpa tak terduga 10%, dibagi rata ke hari kerja tiap pekerjaan. Bahan dibeli beberapa hari sebelum minggunya; uang muka aplikator atap dan kusen biasanya dibayar saat memesan, yaitu sesudah dinding jadi (minggu 17).

| Minggu | Bobot | Kumulatif | Biaya minggu ini | Biaya kumulatif |
|---:|---:|---:|---:|---:|
| 1 | 1,67% | 1,67% | Rp 6.000.000 | Rp 6.000.000 |
| 2 | 0,54% | 2,21% | Rp 1.920.455 | Rp 7.920.455 |
| 3 | 2,18% | 4,39% | Rp 7.813.140 | Rp 15.733.596 |
| 4 | 3,00% | 7,39% | Rp 10.759.483 | Rp 26.493.078 |
| 5 | 3,33% | 10,72% | Rp 11.953.612 | Rp 38.446.690 |
| 6 | 4,58% | 15,31% | Rp 16.433.306 | Rp 54.879.996 |
| 7 | 8,19% | 23,49% | Rp 29.349.299 | Rp 84.229.295 |
| 8 | 2,49% | 25,99% | Rp 8.940.362 | Rp 93.169.656 |
| 9 | 3,37% | 29,36% | Rp 12.083.805 | Rp 105.253.461 |
| 10 | 2,02% | 31,38% | Rp 7.248.466 | Rp 112.501.928 |
| 11 | 2,85% | 34,23% | Rp 10.222.604 | Rp 122.724.532 |
| 12 | 3,55% | 37,78% | Rp 12.719.854 | Rp 135.444.386 |
| 13 | 3,55% | 41,32% | Rp 12.719.854 | Rp 148.164.240 |
| 14 | 3,55% | 44,87% | Rp 12.719.854 | Rp 160.884.094 |
| 15 | 3,55% | 48,42% | Rp 12.719.854 | Rp 173.603.948 |
| 16 | 3,24% | 51,66% | Rp 11.629.060 | Rp 185.233.008 |
| 17 | 0,53% | 52,19% | Rp 1.901.817 | Rp 187.134.825 |
| 18 | 9,88% | 62,08% | Rp 35.439.266 | Rp 222.574.091 |
| 19 | 11,86% | 73,94% | Rp 42.527.120 | Rp 265.101.211 |
| 20 | 14,47% | 88,41% | Rp 51.884.907 | Rp 316.986.117 |
| 21 | 5,92% | 94,33% | Rp 21.234.703 | Rp 338.220.820 |
| 22 | 5,31% | 99,64% | Rp 19.024.794 | Rp 357.245.615 |
| 23 | 0,36% | 100,00% | Rp 1.301.250 | Rp 358.546.865 |

### Pos RAB di tiap pekerjaan

- 0 Persiapan, ukur ulang, bouwplank, gudang kerja: Pembersihan lahan, pengukuran, bouwplank, gudang kerja, air dan listrik kerja 1,00 ls.
- 1a Galian pondasi, pasir bawah pondasi: Galian tanah pondasi 41,06 m³; Pasir urug bawah pondasi dan bawah rabat t=5 cm 2,47 m³ (24% pos).
- 1b Pondasi batu kali: Pasangan pondasi batu kali 1:4 22,83 m³.
- 1c Sloof dan selongsong di pondasi: Sloof 150×200 (4D10, Ø8-150) di bawah semua dinding 87,67 m'.
- 1d Urugan tanah kembali: Urugan tanah kembali 15,41 m³.
- 2a Pipa air bawah lantai dan ujinya: Pipa air bersih, air bekas, air kotor, pipa tunggu 0,50 ls (50% pos).
- 2c Bak pengendap, sumur resapan: Bak pengendap air bekas BP-U1 beton bertulang, dalam 600 × 800, tutup kedap 1,00 unit; Sumur resapan RS-U1 buis beton Ø80 sedalam 4 m, untuk keluaran septic tank 1,00 unit; Sumur resapan RS-U2 buis beton Ø80 sedalam 6 m, untuk air bekas, tidak disambung ke RS-U1 1,00 unit.
- 2f Septic tank ST-U1 oleh regu: galian, turap, lantai kerja, beton: Galian septic tank ST-U1 oleh regu, sampai −2,54 13,10 m³; Turap galian dan pompa air septic tank ST-U1 1,00 ls; Pasir urug dan lantai kerja septic tank ST-U1 1,00 ls; Beton bertulang K-225 kedap air septic tank ST-U1 oleh regu 3,30 m³.
- 2b Pipa luar, lubang pembersih: Pipa PVC AW Ø4" air kotor dan air bekas di luar rumah, terpasang dengan sambungan (AR-102) 41,38 m'; Lubang pembersih 1,00 ls.
- 2d Urugan lantai dari sisa tanah galian dan tanah beli, pasir bawah rabat: Urugan tanah peninggian lantai, teras, selasar, dipadatkan 13,08 m³; Pasir urug bawah pondasi dan bawah rabat t=5 cm 7,74 m³ (76% pos); Urugan peninggian dari sisa tanah galian pondasi, dipadatkan per lapis 200 23,08 m³.
- 2e Anti rayap di bawah lantai: Anti rayap di bawah lantai 127,42 m².
- 3 Rabat lantai: Rabat beton t=7 cm bawah lantai, teras, selasar 127,42 m² (86% pos).
- 2g Septic tank ST-U1 oleh regu: uji kedap, plester, coating, isi, tutup, pipa udara, urugan: Plester dalam septic tank ST-U1 oleh regu 14,20 m²; Coating kedap air dalam septic tank ST-U1 1,00 ls; Isi septic tank ST-U1 1,00 ls; Tutup beton pracetak septic tank ST-U1, 3 buah 1,00 ls; Pipa udara Ø2½" dan tiang galvanis septic tank ST-U1 1,00 ls; Urugan kembali septic tank ST-U1 oleh regu 11,67 m³.
- 4a Bata, roster, kolom praktis, latei, selongsong AC: Pasangan bata merah ½ bata 1:4, dikurangi bukaan, kolom, balok 288,15 m²; Roster beton 6,46 m²; Kolom praktis 150×150 (43 titik STR-102, di gunungan dan dinding halaman sumur sampai balok miring) 195,42 m'; Balok latei 110×150 di atas bukaan (110×100 di bawah roster pintu), balok miring dan balok atas dinding di atas ring balok, dan balok sabuk atap teras 150×150 (STR-102) 84,52 m'; Selongsong di dinding luar 4,00 buah.
- 4b Ring balok dan selongsong listrik: Ring balok 150×200 di semua dinding 87,67 m'.
- 5 Rangka atap, Rufingku, wuwungan: Rangka baja ringan C75 + reng 201,07 m²; Penutup uPVC dua lapis (twinwall), sekrup, aksesoris, pasang 201,07 m²; Wuwungan pelat metal ditekuk mengikuti atap 25°, sekrup, sealant 16,60 m'.
- 6b Pipa air di dinding: Pipa air bersih, air bekas, air kotor, pipa tunggu 0,50 ls (50% pos).
- 7 Kusen aluminium, jendela, pintu luar: Jendela J-1 s.d. J-3 aluminium hitam + kaca 5 mm 9,90 m²; Jalusi J-5 aluminium hitam + kaca nako, KM 0,72 m²; Pintu kaca geser PG-1 dan PG-2 aluminium hitam, kaca tempered 6 mm bening dengan kasa nyamuk ke halaman sumur 10,80 m²; Pintu utama P-1 baja 1,5 daun 1.200 × 2.400 (daun 2/3 dan 1/3 lebar bersih 1.100) 1,00 unit; Pintu P-2 baja 900 × 2.400 1,00 unit; Pintu KM P-3 aluminium 800 1,00 unit.
- 6a Pipa dan dus listrik, titik cadangan, arde: Titik lampu dan saklar 9,50 titik (50% pos); Titik stop kontak 9,50 titik (50% pos); Titik cadangan daya, alat menyusul 1,00 titik; Pipa cadangan dengan dus dan tali penarik 3,00 titik.
- 8a Plester KM belakang dan tepi teras, tanpa acian: Plester 1:4 tanpa acian (acian menyusul ke tahap 2) 26,80 m².
- 7b Partisi gipsum ruang kerja dan dinding TV dengan dus listriknya: Partisi gipsum 9 mm dua muka + rangka hollow galvanis, tanpa pondasi (ruang kerja setinggi plafon, dinding TV +2,50) 26,49 m².
- 8b KM belakang: kedap air, keramik; keramik lantai ruang cuci: Lapisan kedap air semen dua lapis KM 12,84 m²; Keramik dinding KM s.d. +1,80 6,39 m²; Keramik kasar 30×30 lantai KM 4,92 m²; Keramik 60×60 ruang cuci, sejak tahap 1 karena floor drain −0,01 (PL-105) 7,54 m².
- 10a Kabel, saklar, stop kontak, lampu, panel, uji listrik: Titik lampu dan saklar 9,50 titik (50% pos); Titik stop kontak 9,50 titik (50% pos); Lampu LED 19,00 buah; Panel MCB 24 modul 1,00 ls.
- 8c Isi KM belakang: Isi KM 1,00 set.
- 9 Rabat teras dan anak tangga: Rabat beton t=7 cm bawah lantai, teras, selasar 20,40 m² (14% pos).
- 10b Pompa, area cuci, uji air: Pengatur tekanan otomatis dan kotak pompa di samping sumur bor untuk kontrol boks pompa, sambungan T dan stop kran untuk pipa ke toren 1,00 ls; Area cuci 1,00 ls.
- 10c Pembersihan akhir oleh pemilik, pindah masuk: tanpa pos RAB.

### Yang berubah dari jadwal versi full

- 1b: pondasi tiang teras menyusul ke tahap 2.
- 2c: tukang septic dan sumur hanya membuat bak pengendap dan sumur resapan.
- 2f dan 2g: septic tank ST-U1 oleh regu. 2g mulai paling cepat 7 hari kerja sesudah 2f selesai: beton dirawat basah 7 hari, lalu uji kedap 24 jam (RKS B.X), baru plester dan coating; selesai sebelum dinding naik.
- 2d: urugan lantai dari sisa tanah galian pondasi, kekurangannya dibeli.
- 5: aplikator atap tanpa lisplang dan tanpa atap teras dengan tiangnya.
- 8a: plester hanya KM belakang (muka dalam dan muka luarnya) dan tepi teras, tanpa acian; 8d acian muka luar tidak ada di tahap 1.
- 10b: bak lemak menyusul. 10c: pembersihan akhir oleh pemilik, tanpa biaya, sehari sesudah pekerjaan lain selesai.

### Anggapan jadwal

- Sama dengan kurva-s.md: 6 hari kerja seminggu, sebulan 26 hari kerja, regu 2 tukang + 2 kenek, produktivitas rab.py dan jadwal.py, atap 6 hari kerja sesudah ring balok dicor, pipa listrik, pipa air di dinding, dan kusen sejajar sesudah atap.
- Septic tank oleh regu: galian setengah hari kenek per m³, beton bertulang 3 hari tukang + 4 hari kenek per m³ seperti beton rumah, plester seperti pos plester; turap dan pompa, pasir dan lantai kerja, tutup pracetak, dan pipa udara setengah hari masing-masing, coating dan isi sehari masing-masing (anggapan).
- Hujan, hari libur, dan keterlambatan bahan atau aplikator belum dihitung; tambahkan cadangan waktu.

## Tahap 2 ringkas

Urutan tahap 2 kurva-s.md ditambah pekerjaan yang pindah dari tahap 1 (rab-hemat-tahap-1.md): roster dinding dalam, 6 stop kontak, dan pondasi tiang teras di awal, sebelum plester dalam; plester dan acian muka luar bersama muka dalam; atap teras, tiang, dan lisplang sebelum plafon tritisan; keramik dinding KM belakang bersama KM dalam; bak lemak bersama meja dapur. Dikerjakan berurutan bila dananya ada sekaligus; minggu ke- dihitung sejak tahap 2 dimulai.

| No | Pekerjaan | Pelaksana | Hari kerja | Minggu ke |
|---|---|---|---:|---|
| 1 | Titik listrik cadangan dan 6 stop kontak di dinding dalam | tukang listrik | 5,2 | 1 |
| 1b | Roster dinding dalam | regu | 0,2 | 1 |
| 3a | Pondasi tiang teras: bongkar rabat, cor pondasi dan angkur | regu | 1,5 | 1 |
| 2 | Plester muka dalam dan muka luar | regu | 22,5 | 2 s.d. 5 |
| 3b | Atap teras, tiang teras, lisplang | aplikator atap | 7,1 | 2 s.d. 3 |
| 3 | Plafon ruang, KM, tritisan, lubang periksa | aplikator plafon | 11,3 | 5 s.d. 7 |
| 4 | Acian dalam dan luar | regu | 15,0 | 8 s.d. 11 |
| 5 | KM dalam: kedap air, keramik, isi, pintu; keramik dinding KM belakang di luar zona shower | regu | 5,6 | 11 s.d. 12 |
| 6 | Keramik lantai dan plint | regu | 8,0 | 12 s.d. 13 |
| 7 | Meja dapur cor, bak lemak | tukang dapur | 6,5 | 13 s.d. 14 |
| 8 | Kusen dan pintu kamar dan gudang | aplikator kusen | 1,5 | 15 |
| 9 | Batu alam, andesit, saluran koral, paving, taman | regu | 14,5 | 15 s.d. 17 |
| 10 | Cat dalam, cat luar, cat plafon | regu | 17,6 | 17 s.d. 20 |
| 11 | Menara toren, toren, pipa menara, saklar pelampung | tukang menara | 20,0 | 20 s.d. 24 |

Jumlah ±139 hari kerja, ±24 minggu (±5,3 bulan), termasuk tunggu acian 18 hari kerja sesudah plester dan cat 6 hari kerja sesudah acian; versi full ±121 hari kerja.
