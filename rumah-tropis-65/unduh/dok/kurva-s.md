# Jadwal dan kurva S Rumah Tropis 65 (layout 10 × 15)

Dibuat oleh `viewer/tools/rumah-tropis/jadwal.py` dari `rab.py`: pos, volume, harga, dan hari kerja tukang sama dengan [rab.md](rab.md); urutan dari [pegangan-tahapan.md](pegangan-tahapan.md). Bila RAB berubah, jalankan ulang `rab.py` lalu `jadwal.py`. Daftar volume tanpa harga: [boq.md](boq.md).

## Tahap 1

- Lama rencana 155 hari kerja, 26 minggu (6 hari kerja seminggu), ±6,0 bulan, dari persiapan sampai pindah masuk.
- Bobot tiap pekerjaan = harga swakelola tahap 1 pos RAB di dalamnya, dari tabel "Perkiraan kasar swakelola dengan kepala tukang" di rab.md: jumlah Rp 412.960.276, sama dengan baris **Jumlah** tabel itu (sebelum tak terduga 10%, yang tidak dijadwalkan). Pos pekerjaan tukang = bahan (harga pasar dikurangi porsi upah) + upah tukang dan kenek + bagian upah kepala tukang menurut hari keneknya; pos aplikator dan barang terpasang = harga pasar.
- Regu bekerja 105 hari kerja di jadwal ini. RAB menghitung ±85 hari untuk pekerjaan tukang saja; selisihnya persiapan, pondasi tiang teras, selongsong AC, kedap air KM, pembersihan akhir, dan pembulatan tiap pekerjaan ke hari penuh.
- Regu tidak bekerja (dipulangkan atau dipakai di tempat lain, tidak dibayar) pada:
  - hari kerja ke-36 s.d. 38 (minggu 6 s.d. 7), menunggu 2a pipa air bawah lantai dan ujinya
  - hari kerja ke-44 (minggu 8), menunggu 2e anti rayap di bawah lantai
  - hari kerja ke-85 s.d. 117 (minggu 15 s.d. 20), menunggu 6a pipa dan dus listrik, titik cadangan, arde
  - hari kerja ke-133 s.d. 145 (minggu 23 s.d. 25), menunggu 8a plester muka luar dan KM belakang + 18 hari kerja

![Kurva S tahap 1](kurva-s.png)

### Jadwal pekerjaan

No = langkah di pegangan-tahapan.md. Hari kerja = lama pekerjaan dari volume, sebelum dibulatkan.

| No | Pekerjaan | Pelaksana | Hari kerja | Minggu ke | Harga swakelola | Bobot |
|---|---|---|---:|---|---:|---:|
| 0 | Persiapan, ukur ulang, bouwplank, gudang kerja | regu | 6,0 | 1 | Rp 6.000.000 | 1,45% |
| 1a | Galian pondasi, pasir bawah pondasi | regu | 7,1 | 2 s.d. 3 | Rp 2.560.607 | 0,62% |
| 1b | Pondasi batu kali, pondasi tiang teras | regu | 12,9 | 3 s.d. 5 | Rp 23.918.966 | 5,79% |
| 1c | Sloof dan selongsong di pondasi | regu | 5,3 | 5 s.d. 6 | Rp 12.550.676 | 3,04% |
| 1d | Urugan tanah kembali | regu | 1,5 | 6 | Rp 408.497 | 0,10% |
| 2a | Pipa air bawah lantai dan ujinya | tukang pipa | 5,0 | 6 s.d. 7 | Rp 3.500.000 | 0,85% |
| 2c | Septic tank, bak pengendap, sumur resapan | tukang septic dan sumur | 29,0 | 6 s.d. 11 | Rp 41.800.000 | 10,12% |
| 2b | Pipa luar, lubang pembersih | tukang pipa | 4,8 | 7 s.d. 8 | Rp 10.634.640 | 2,58% |
| 2d | Urugan lantai dan pasir bawah rabat | regu | 4,4 | 7 s.d. 8 | Rp 7.857.461 | 1,90% |
| 2e | Anti rayap di bawah lantai | aplikator anti rayap | 0,8 | 8 | Rp 4.459.612 | 1,08% |
| 3 | Rabat lantai | regu | 4,2 | 8 s.d. 9 | Rp 9.407.659 | 2,28% |
| 4a | Bata, roster, kolom praktis, latei, selongsong AC | regu | 29,0 | 9 s.d. 13 | Rp 61.957.401 | 15,00% |
| 4b | Ring balok dan selongsong listrik | regu | 5,3 | 14 | Rp 11.410.901 | 2,76% |
| 5 | Rangka atap, Rufingku, wuwungan, lisplang, tiang teras | aplikator atap | 19,7 | 16 s.d. 19 | Rp 115.172.462 | 27,89% |
| 6b | Pipa air di dinding | tukang pipa | 5,0 | 19 s.d. 20 | Rp 3.500.000 | 0,85% |
| 7 | Kusen aluminium, jendela, pintu luar | aplikator kusen | 4,7 | 19 s.d. 20 | Rp 38.324.000 | 9,28% |
| 6a | Pipa dan dus listrik, titik cadangan, arde | tukang listrik | 6,5 | 19 s.d. 20 | Rp 7.350.000 | 1,78% |
| 7b | Partisi gipsum ruang kerja dan dinding TV dengan dus listriknya | aplikator gipsum | 2,6 | 20 | Rp 5.166.525 | 1,25% |
| 8a | Plester muka luar dan KM belakang | regu | 9,0 | 20 s.d. 22 | Rp 10.540.065 | 2,55% |
| 8b | KM belakang: kedap air, keramik; keramik lantai ruang cuci | regu | 3,6 | 22 | Rp 6.122.893 | 1,48% |
| 10a | Kabel, saklar, stop kontak, lampu, panel, uji listrik | tukang listrik | 8,4 | 22 s.d. 23 | Rp 11.385.000 | 2,76% |
| 8c | Isi KM belakang | tukang pipa | 1,0 | 22 | Rp 4.500.000 | 1,09% |
| 9 | Rabat teras dan anak tangga | regu | 0,7 | 22 | Rp 1.506.200 | 0,36% |
| 10b | Pompa, area cuci, bak lemak, uji air | tukang pipa | 2,5 | 23 | Rp 4.400.000 | 1,07% |
| 8d | Acian muka luar | regu | 6,0 | 25 s.d. 26 | Rp 7.026.710 | 1,70% |
| 10c | Pembersihan akhir, pindah masuk | regu | 3,0 | 26 | Rp 1.500.000 | 0,36% |
| | **Jumlah** | | | | **Rp 412.960.276** | **100,00%** |

### Bobot per minggu

Dalam persen.

| No | Pekerjaan | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | Persiapan, ukur ulang, bouwplank, gudang kerja | 1,45 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 1a | Galian pondasi, pasir bawah pondasi |  | 0,47 | 0,16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 1b | Pondasi batu kali, pondasi tiang teras |  |  | 1,78 | 2,67 | 1,34 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 1c | Sloof dan selongsong di pondasi |  |  |  |  | 1,52 | 1,52 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 1d | Urugan tanah kembali |  |  |  |  |  | 0,10 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 2a | Pipa air bawah lantai dan ujinya |  |  |  |  |  | 0,51 | 0,34 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 2c | Septic tank, bak pengendap, sumur resapan |  |  |  |  |  | 1,05 | 2,09 | 2,09 | 2,09 | 2,09 | 0,70 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 2b | Pipa luar, lubang pembersih |  |  |  |  |  |  | 2,06 | 0,52 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 2d | Urugan lantai dan pasir bawah rabat |  |  |  |  |  |  | 1,52 | 0,38 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 2e | Anti rayap di bawah lantai |  |  |  |  |  |  |  | 1,08 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 3 | Rabat lantai |  |  |  |  |  |  |  | 1,82 | 0,46 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 4a | Bata, roster, kolom praktis, latei, selongsong AC |  |  |  |  |  |  |  |  | 2,59 | 3,10 | 3,10 | 3,10 | 3,10 |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 4b | Ring balok dan selongsong listrik |  |  |  |  |  |  |  |  |  |  |  |  |  | 2,76 |  |  |  |  |  |  |  |  |  |  |  |  |
| 5 | Rangka atap, Rufingku, wuwungan, lisplang, tiang teras |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 8,37 | 8,37 | 8,37 | 2,79 |  |  |  |  |  |  |  |
| 6b | Pipa air di dinding |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0,68 | 0,17 |  |  |  |  |  |  |
| 7 | Kusen aluminium, jendela, pintu luar |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 7,42 | 1,86 |  |  |  |  |  |  |
| 6a | Pipa dan dus listrik, titik cadangan, arde |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 1,02 | 0,76 |  |  |  |  |  |  |
| 7b | Partisi gipsum ruang kerja dan dinding TV dengan dus listriknya |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 1,25 |  |  |  |  |  |  |
| 8a | Plester muka luar dan KM belakang |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0,77 | 1,53 | 0,26 |  |  |  |  |
| 8b | KM belakang: kedap air, keramik; keramik lantai ruang cuci |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 1,48 |  |  |  |  |
| 10a | Kabel, saklar, stop kontak, lampu, panel, uji listrik |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 1,53 | 1,23 |  |  |  |
| 8c | Isi KM belakang |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 1,09 |  |  |  |  |
| 9 | Rabat teras dan anak tangga |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0,36 |  |  |  |  |
| 10b | Pompa, area cuci, bak lemak, uji air |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 1,07 |  |  |  |
| 8d | Acian muka luar |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 1,22 | 0,49 |
| 10c | Pembersihan akhir, pindah masuk |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0,36 |
| | **Rencana per minggu** | **1,45** | **0,47** | **1,94** | **2,67** | **2,86** | **3,17** | **6,02** | **5,89** | **5,14** | **5,20** | **3,80** | **3,10** | **3,10** | **2,76** | **0,00** | **8,37** | **8,37** | **8,37** | **11,91** | **4,81** | **1,53** | **4,72** | **2,29** | **0,00** | **1,22** | **0,85** |
| | **Rencana kumulatif** | **1,45** | **1,92** | **3,86** | **6,53** | **9,38** | **12,56** | **18,57** | **24,47** | **29,60** | **34,80** | **38,60** | **41,71** | **44,81** | **47,58** | **47,58** | **55,94** | **64,31** | **72,68** | **84,58** | **89,39** | **90,92** | **95,64** | **97,94** | **97,94** | **99,15** | **100,00** |

### Rencana biaya per minggu

Harga swakelola tanpa tak terduga 10%, dibagi rata ke hari kerja tiap pekerjaan. Bahan dibeli beberapa hari sebelum minggunya; uang muka aplikator atap dan kusen biasanya dibayar saat memesan, yaitu sesudah dinding jadi (minggu 14), jadi sebagian biaya minggu atap dan kusen keluar lebih awal.

| Minggu | Bobot | Kumulatif | Biaya minggu ini | Biaya kumulatif |
|---:|---:|---:|---:|---:|
| 1 | 1,45% | 1,45% | Rp 6.000.000 | Rp 6.000.000 |
| 2 | 0,47% | 1,92% | Rp 1.920.455 | Rp 7.920.455 |
| 3 | 1,94% | 3,86% | Rp 7.999.833 | Rp 15.920.289 |
| 4 | 2,67% | 6,53% | Rp 11.039.523 | Rp 26.959.811 |
| 5 | 2,86% | 9,38% | Rp 11.795.099 | Rp 38.754.911 |
| 6 | 3,17% | 12,56% | Rp 13.107.973 | Rp 51.862.884 |
| 7 | 6,02% | 18,57% | Rp 24.841.957 | Rp 76.704.840 |
| 8 | 5,89% | 24,47% | Rp 24.332.436 | Rp 101.037.276 |
| 9 | 5,14% | 29,60% | Rp 21.212.118 | Rp 122.249.394 |
| 10 | 5,20% | 34,80% | Rp 21.467.048 | Rp 143.716.443 |
| 11 | 3,80% | 38,60% | Rp 15.701.531 | Rp 159.417.974 |
| 12 | 3,10% | 41,71% | Rp 12.818.773 | Rp 172.236.746 |
| 13 | 3,10% | 44,81% | Rp 12.818.773 | Rp 185.055.519 |
| 14 | 2,76% | 47,58% | Rp 11.410.901 | Rp 196.466.420 |
| 15 | 0,00% | 47,58% | Rp 0 | Rp 196.466.420 |
| 16 | 8,37% | 55,94% | Rp 34.551.739 | Rp 231.018.159 |
| 17 | 8,37% | 64,31% | Rp 34.551.739 | Rp 265.569.898 |
| 18 | 8,37% | 72,68% | Rp 34.551.739 | Rp 300.121.636 |
| 19 | 11,91% | 84,58% | Rp 49.176.446 | Rp 349.298.082 |
| 20 | 4,81% | 89,39% | Rp 19.843.345 | Rp 369.141.427 |
| 21 | 1,53% | 90,92% | Rp 6.324.039 | Rp 375.465.466 |
| 22 | 4,72% | 95,64% | Rp 19.508.100 | Rp 394.973.566 |
| 23 | 2,29% | 97,94% | Rp 9.460.000 | Rp 404.433.566 |
| 24 | 0,00% | 97,94% | Rp 0 | Rp 404.433.566 |
| 25 | 1,22% | 99,15% | Rp 5.019.079 | Rp 409.452.645 |
| 26 | 0,85% | 100,00% | Rp 3.507.631 | Rp 412.960.276 |

### Pos RAB di tiap pekerjaan

- 0 Persiapan, ukur ulang, bouwplank, gudang kerja: Pembersihan lahan, pengukuran, bouwplank, gudang kerja, air dan listrik kerja 1,00 ls.
- 1a Galian pondasi, pasir bawah pondasi: Galian tanah pondasi 41,06 m³; Pasir urug bawah pondasi dan bawah rabat t=5 cm 2,47 m³ (24% pos).
- 1b Pondasi batu kali, pondasi tiang teras: Pasangan pondasi batu kali 1:4 22,83 m³; Pondasi tiang teras 3,00 buah.
- 1c Sloof dan selongsong di pondasi: Sloof 150×200 (4D10, Ø8-150) di bawah semua dinding 87,67 m'.
- 1d Urugan tanah kembali: Urugan tanah kembali 15,41 m³.
- 2a Pipa air bawah lantai dan ujinya: Pipa air bersih, air bekas, air kotor, pipa tunggu 0,50 ls (50% pos).
- 2c Septic tank, bak pengendap, sumur resapan: Septic tank ST-U1 beton bertulang 3 ruang khusus air kloset 1,00 unit; Bak pengendap air bekas BP-U1 beton bertulang, dalam 600 × 800, tutup kedap 1,00 unit; Sumur resapan RS-U1 buis beton Ø80 sedalam 4 m, untuk keluaran septic tank 1,00 unit; Sumur resapan RS-U2 buis beton Ø80 sedalam 6 m, untuk air bekas, tidak disambung ke RS-U1 1,00 unit.
- 2b Pipa luar, lubang pembersih: Pipa PVC AW Ø4" air kotor dan air bekas di luar rumah, terpasang dengan sambungan (AR-102) 41,38 m'; Lubang pembersih 1,00 ls.
- 2d Urugan lantai dan pasir bawah rabat: Urugan tanah peninggian lantai, teras, selasar, dipadatkan 36,16 m³; Pasir urug bawah pondasi dan bawah rabat t=5 cm 7,74 m³ (76% pos).
- 2e Anti rayap di bawah lantai: Anti rayap di bawah lantai 127,42 m².
- 3 Rabat lantai: Rabat beton t=7 cm bawah lantai, teras, selasar 127,42 m² (86% pos).
- 4a Bata, roster, kolom praktis, latei, selongsong AC: Pasangan bata merah ½ bata 1:4, dikurangi bukaan, kolom, balok 288,15 m²; Roster beton 7,75 m²; Kolom praktis 150×150 (43 titik STR-102, di gunungan dan dinding halaman sumur sampai balok miring) 195,42 m'; Balok latei 110×150 di atas bukaan (110×100 di bawah roster pintu), balok miring dan balok atas dinding di atas ring balok, dan balok sabuk atap teras 150×150 (STR-102) 84,52 m'; Selongsong di dinding luar 4,00 buah.
- 4b Ring balok dan selongsong listrik: Ring balok 150×200 di semua dinding 87,67 m'.
- 5 Rangka atap, Rufingku, wuwungan, lisplang, tiang teras: Tiang teras besi hollow 100×100 + plat dasar 3,00 buah; Rangka baja ringan C75 + reng 222,52 m²; Penutup uPVC dua lapis (twinwall), sekrup, aksesoris, pasang 222,52 m²; Wuwungan pelat metal ditekuk mengikuti atap 25°, sekrup, sealant 16,60 m'; Lisplang GRC dua lapis + rangka hollow 65,20 m'.
- 6b Pipa air di dinding: Pipa air bersih, air bekas, air kotor, pipa tunggu 0,50 ls (50% pos).
- 7 Kusen aluminium, jendela, pintu luar: Jendela J-1 s.d. J-3 aluminium hitam + kaca 5 mm 9,90 m²; Jalusi J-5 aluminium hitam + kaca nako, KM 0,72 m²; Pintu kaca geser PG-1 dan PG-2 aluminium hitam, kaca tempered 6 mm bening dengan kasa nyamuk ke halaman sumur 10,80 m²; Pintu utama P-1 baja 1,5 daun 1.200 × 2.400 (daun 2/3 dan 1/3 lebar bersih 1.100) 1,00 unit; Pintu P-2 baja 900 × 2.400 1,00 unit; Pintu KM P-3 aluminium 800 1,00 unit.
- 6a Pipa dan dus listrik, titik cadangan, arde: Titik lampu dan saklar 9,50 titik (50% pos); Titik stop kontak 12,50 titik (50% pos); Titik cadangan daya, alat menyusul 1,00 titik; Pipa cadangan dengan dus dan tali penarik 3,00 titik.
- 7b Partisi gipsum ruang kerja dan dinding TV dengan dus listriknya: Partisi gipsum 9 mm dua muka + rangka hollow galvanis, tanpa pondasi (ruang kerja setinggi plafon, dinding TV +2,50) 26,49 m².
- 8a Plester muka luar dan KM belakang: Plester 1:4 + acian 144,76 m² (60% pos).
- 8b KM belakang: kedap air, keramik; keramik lantai ruang cuci: Lapisan kedap air semen dua lapis KM 12,84 m²; Keramik dinding KM s.d. +1,80 15,57 m²; Keramik kasar 30×30 lantai KM 4,92 m²; Keramik 60×60 ruang cuci, sejak tahap 1 karena floor drain −0,01 (PL-105) 7,54 m².
- 10a Kabel, saklar, stop kontak, lampu, panel, uji listrik: Titik lampu dan saklar 9,50 titik (50% pos); Titik stop kontak 12,50 titik (50% pos); Lampu LED 19,00 buah; Panel MCB 24 modul 1,00 ls.
- 8c Isi KM belakang: Isi KM 1,00 set.
- 9 Rabat teras dan anak tangga: Rabat beton t=7 cm bawah lantai, teras, selasar 20,40 m² (14% pos).
- 10b Pompa, area cuci, bak lemak, uji air: Pengatur tekanan otomatis dan kotak pompa di samping sumur bor untuk kontrol boks pompa, sambungan T dan stop kran untuk pipa ke toren 1,00 ls; Area cuci 1,00 ls; Bak penangkap lemak di bawah bak cuci dapur 1,00 unit.
- 8d Acian muka luar: Plester 1:4 + acian 96,50 m² (40% pos).
- 10c Pembersihan akhir, pindah masuk: Pembersihan akhir 1,00 ls.

### Anggapan jadwal

- Satu minggu 6 hari kerja, sebulan 26 hari kerja. Satu regu 2 tukang + 2 kenek seperti RAB, mengerjakan pekerjaan tukang berurutan menurut langkah pegangan. Lama pekerjaan tukang = hari tukang atau hari kenek (yang lebih banyak) dari volume dan produktivitas di rab.py, dibagi regu.
- Pekerjaan aplikator dan tukang khusus (pipa, septic dan sumur, anti rayap, atap, listrik, kusen) berjalan sejajar dengan regu sesudah pekerjaan yang mendahuluinya. Produktivitas anggapan: rangka baja ringan 30 m² sehari, Rufingku 40 m², lisplang 15 m', kusen 8 m² dan pintu baja setengah hari, listrik 4 titik sehari, pipa air dalam rumah 10 hari, septic tank 18 hari termasuk perawatan beton, sumur resapan 3 s.d. 4 hari.
- Urutan pegangan: pipa bawah lantai sebelum urugan; septic dan sumur resapan sejajar dengan urugan, rabat, dan dinding; atap 6 hari kerja (7 hari) sesudah ring balok dicor; pipa listrik, pipa air di dinding, dan kusen sejajar sesudah atap; plester sesudah ketiganya; acian 18 hari kerja (21 hari) sesudah plester; pasang alat dan uji sejajar dengan masa tunggu acian.
- Pos yang dibagi ke dua langkah: plester + acian 60% plester dan 40% acian (koefisien tukang SNI 2837); pipa air dalam rumah 50% bawah lantai; titik lampu dan stop kontak 50% pipa dan dus; pasir urug dan rabat menurut volume pondasi, lantai, dan teras di RAB. Badan tangga teras batu kali ikut pos pondasi batu kali (langkah 1) karena RAB tidak memisahkannya.
- Hujan, hari libur, dan keterlambatan bahan atau aplikator belum dihitung; tambahkan cadangan waktu.

## Tahap 2 ringkas

Urutan pegangan-tahapan.md tahap 2, dikerjakan berurutan bila dananya ada sekaligus; langkah 12 (AC, water heater, kompor induksi, kamera CCTV) di luar RAB. Lama dari volume rumah lengkap dikurangi tahap 1 dengan produktivitas yang sama. Minggu ke- dihitung sejak tahap 2 dimulai.

| No | Pekerjaan | Pelaksana | Hari kerja | Minggu ke |
|---|---|---|---:|---|
| 1 | Titik listrik cadangan di dinding dalam | tukang listrik | 3,8 | 1 |
| 2 | Plester muka dalam | regu | 14,4 | 1 s.d. 4 |
| 3 | Plafon ruang, KM, tritisan, lubang periksa | aplikator plafon | 11,3 | 4 s.d. 6 |
| 4 | Acian dalam | regu | 9,6 | 7 s.d. 8 |
| 5 | KM dalam: kedap air, keramik, isi, pintu | regu | 4,7 | 8 s.d. 9 |
| 6 | Keramik lantai dan plint | regu | 8,0 | 9 s.d. 10 |
| 7 | Meja dapur cor | tukang dapur | 6,0 | 11 |
| 8 | Kusen dan pintu kamar dan gudang | aplikator kusen | 1,5 | 12 |
| 9 | Batu alam, andesit, saluran koral, paving, taman | regu | 14,5 | 12 s.d. 14 |
| 10 | Cat dalam, cat luar, cat plafon | regu | 17,6 | 14 s.d. 17 |
| 11 | Menara toren, toren, pipa menara, saklar pelampung | tukang menara | 20,0 | 17 s.d. 21 |

Jumlah ±121 hari kerja, ±21 minggu (±4,7 bulan), termasuk tunggu acian 18 hari kerja sesudah plester dalam dan cat 6 hari kerja sesudah acian. Plafon dikerjakan selama tunggu acian; pekerjaan luar dan menara toren bisa dimajukan sejajar dengan pekerjaan dalam bila ada dua regu.
