# Tukang tahap 1 versi hemat Rumah Tropis 65 (layout 10 × 15)

Dibuat oleh `viewer/tools/rumah-tropis/tukang.py` dari paket hemat [rab-hemat-tahap-1.md](rab-hemat-tahap-1.md) dan jadwal [kurva-s-hemat.md](kurva-s-hemat.md); bahan yang dibeli pemilik di [belanja-tahap-1-hemat.md](belanja-tahap-1-hemat.md). Versi hemat dikesampingkan pemilik 15-12-2026 dan tetap disimpan tanpa diubah; prioritas versi full: [tukang-tahap-1.md](tukang-tahap-1.md). Tindak lanjut rapat 13-12-2026: pemilik mencari tukang dan kenek di lokasi, lalu minta harga harian dan borongan jasa memakai daftar volume RAB.

## Ringkasan

- Regu: 2 tukang + 2 kenek, salah satu tukang menjadi kepala tukang (tambahan Rp 25.000 sehari). Upah RAB: tukang Rp 150.000, kenek Rp 120.000 sehari.
- Hari kerja regu ±82 hari: 98 hari tukang dan 164 hari kenek; upah tukang, kenek, dan kepala tukang Rp 36.443.617 (rab-hemat-tahap-1.md).
- Jadwal tahap 1 134 hari kerja (23 minggu). Regu bekerja 102 hari kerja di jadwal; di sela itu menunggu pekerjaan tukang lain (di bawah).
- Upah RAB dihitung dari hari tukang dan hari kenek yang benar-benar dipakai tiap pekerjaan, bukan dari regu penuh setiap hari. Bila 2 tukang + 2 kenek + kepala tukang dibayar penuh setiap hari kerja jadwal (102 hari × Rp 565.000), upahnya Rp 57.630.000, Rp 21.186.383 di atas RAB, jauh melebihi selisih anggaran hemat. Jadi bayar per hari hadir dan panggil orang sesuai kebutuhan tiap pekerjaan (tabel bagian 1): galian dan urugan cukup kenek, tukang datang untuk pondasi, beton, dan bata.
- Tukang khusus dan aplikator dipanggil per pekerjaan (bagian 3). Tukang listrik sebaiknya instalatir yang bisa mengurus SLO: tambah daya PLN memerlukan SLO dari lembaga inspeksi (listrik-dan-arde.md).

Regu menunggu:

- hari kerja ke-51 (minggu 9), menunggu 2e anti rayap di bawah lantai
- hari kerja ke-98 s.d. 122 (minggu 17 s.d. 21), menunggu 6a pipa dan dus listrik, titik cadangan, arde

## 1. Jadwal regu dan orang yang dipanggil

Hari tukang dan hari kenek dari produktivitas RAB; rata-rata orang per hari = hari orang dibagi hari kerja pekerjaan itu, dibulatkan ke atas saat memanggil.

| Pekerjaan | Minggu | Hari kerja | Hari tukang | Hari kenek | Tukang/hari | Kenek/hari |
|---|---|---:|---:|---:|---:|---:|
| 0 Persiapan, ukur ulang, bouwplank, gudang kerja | 1 | 6 | 0,0 | 0,0 | 0,0 | 0,0 |
| 1a Galian pondasi, pasir bawah pondasi | 2 s.d. 3 | 8 | 0,0 | 14,2 | 0,0 | 1,8 |
| 1b Pondasi batu kali | 3 s.d. 5 | 12 | 11,4 | 22,8 | 1,0 | 1,9 |
| 1c Sloof dan selongsong di pondasi | 5 s.d. 6 | 6 | 7,9 | 10,5 | 1,3 | 1,8 |
| 1d Urugan tanah kembali | 6 | 2 | 0,0 | 3,1 | 0,0 | 1,5 |
| 2f Septic tank ST-U1 oleh regu: galian, turap, lantai kerja, beton | 6 s.d. 8 | 11 | 9,9 | 19,8 | 0,9 | 1,8 |
| 2d Urugan lantai dari sisa tanah galian dan tanah beli, pasir bawah rabat | 8 s.d. 9 | 5 | 0,0 | 8,8 | 0,0 | 1,8 |
| 3 Rabat lantai | 9 s.d. 10 | 5 | 4,2 | 8,5 | 0,8 | 1,7 |
| 2g Septic tank ST-U1 oleh regu: uji kedap, plester, coating, isi, tutup, pipa udara, urugan | 10 s.d. 11 | 6 | 1,8 | 4,1 | 0,3 | 0,7 |
| 4a Bata, roster, kolom praktis, latei, selongsong AC | 11 s.d. 16 | 29 | 49,3 | 55,6 | 1,7 | 1,9 |
| 4b Ring balok dan selongsong listrik | 16 s.d. 17 | 6 | 7,9 | 10,5 | 1,3 | 1,8 |
| 8a Plester KM belakang dan tepi teras, tanpa acian | 21 | 2 | 2,0 | 2,0 | 1,0 | 1,0 |
| 8b KM belakang: kedap air, keramik; keramik lantai ruang cuci | 21 s.d. 22 | 3 | 2,9 | 2,9 | 1,0 | 1,0 |
| 9 Rabat teras dan anak tangga | 22 | 1 | 0,7 | 1,4 | 0,7 | 1,4 |

Persiapan (bouwplank, gudang kerja) termasuk pos persiapan RAB, bukan upah regu.

## 2. Daftar volume pekerjaan regu (minta harga upah)

Volume dari pos tahap 1 versi hemat; hari tukang dan kenek per satuan dari produktivitas RAB (rab.py, regu 1 tukang + 1 kenek kecuali galian dan urugan). Upah setara = hari × upah harian RAB, tanpa kepala tukang. Pakai kolom Jumlah untuk membandingkan penawaran borongan upah (jasa saja, bahan dari pemilik) dengan cara harian.

| No | Pekerjaan | Volume | Sat | Hari tukang/sat | Hari kenek/sat | Upah setara/sat | Jumlah |
|---|---|---:|---|---:|---:|---:|---:|
| 1 | Galian tanah pondasi | 41,06 | m³ | 0,000 | 0,333 | Rp 40.000 | Rp 1.642.514 |
| 2 | Pasir urug bawah pondasi dan bawah rabat t=5 cm | 10,21 | m³ | 0,000 | 0,200 | Rp 24.000 | Rp 244.967 |
| 3 | Pasangan pondasi batu kali 1:4 | 22,83 | m³ | 0,500 | 1,000 | Rp 195.000 | Rp 4.452.200 |
| 4 | Urugan tanah kembali | 15,41 | m³ | 0,000 | 0,200 | Rp 24.000 | Rp 369.960 |
| 5 | Urugan tanah peninggian lantai, teras, selasar, dipadatkan | 13,08 | m³ | 0,000 | 0,200 | Rp 24.000 | Rp 313.831 |
| 6 | Urugan peninggian dari sisa tanah galian pondasi, dipadatkan per lapis 200 | 23,08 | m³ | 0,000 | 0,200 | Rp 24.000 | Rp 553.994 |
| 7 | Sloof 150×200 (4D10, Ø8-150) di bawah semua dinding | 87,67 | m' | 0,090 | 0,120 | Rp 27.900 | Rp 2.446.132 |
| 8 | Kolom praktis 150×150 (43 titik STR-102, di gunungan dan dinding halaman sumur sampai balok miring) | 195,42 | m' | 0,068 | 0,090 | Rp 20.925 | Rp 4.089.199 |
| 9 | Ring balok 150×200 di semua dinding | 87,67 | m' | 0,090 | 0,120 | Rp 27.900 | Rp 2.446.132 |
| 10 | Balok latei 110×150 di atas bukaan (110×100 di bawah roster pintu), balok miring dan balok atas dinding di atas ring balok, dan balok sabuk atap teras 150×150 (STR-102) | 84,52 | m' | 0,068 | 0,090 | Rp 20.925 | Rp 1.768.577 |
| 11 | Rabat beton t=7 cm bawah lantai, teras, selasar | 147,82 | m² | 0,033 | 0,067 | Rp 13.000 | Rp 1.921.628 |
| 12 | Pasangan bata merah ½ bata 1:4, dikurangi bukaan, kolom, balok | 288,15 | m² | 0,100 | 0,100 | Rp 27.000 | Rp 7.779.952 |
| 13 | Plester 1:4 tanpa acian (acian menyusul ke tahap 2) | 26,80 | m² | 0,075 | 0,075 | Rp 20.250 | Rp 542.656 |
| 14 | Roster beton: lubang angin, dinding teras | 6,46 | m² | 0,250 | 0,250 | Rp 67.500 | Rp 436.050 |
| 15 | Keramik 60×60 ruang cuci, sejak tahap 1 karena floor drain −0,01 (PL-105) | 7,54 | m² | 0,100 | 0,100 | Rp 27.000 | Rp 203.597 |
| 16 | Keramik kasar 30×30 lantai KM | 4,92 | m² | 0,167 | 0,167 | Rp 45.000 | Rp 221.456 |
| 17 | Keramik dinding KM s.d. +1,80 | 6,39 | m² | 0,200 | 0,200 | Rp 54.000 | Rp 345.060 |
| 18 | Galian septic tank ST-U1 oleh regu, sampai −2,54 | 13,10 | m³ | 0,000 | 0,500 | Rp 60.000 | Rp 786.000 |
| 19 | Beton bertulang K-225 kedap air septic tank ST-U1 oleh regu: dinding, dasar, sekat, pelat atas | 3,30 | m³ | 3,000 | 4,000 | Rp 930.000 | Rp 3.069.000 |
| 20 | Plester dalam septic tank ST-U1 oleh regu | 14,20 | m² | 0,125 | 0,125 | Rp 33.750 | Rp 479.250 |
| 21 | Urugan kembali septic tank ST-U1 oleh regu | 11,67 | m³ | 0,000 | 0,200 | Rp 24.000 | Rp 280.000 |
|  | **Jumlah** |  |  |  |  |  | **Rp 34.392.155** |

Ditambah kepala tukang Rp 2.051.462 (82 hari × Rp 25.000): upah regu Rp 36.443.617.

## 3. Tukang khusus dan aplikator

Dipanggil per pekerjaan. Harga RAB hemat = harga pasar terpasang (bahan dan jasa); bila pemilik membeli bahannya sendiri (belanja-tahap-1-hemat.md bagian 6 dan 7), minta harga jasa saja.

| Pelaksana | Pekerjaan | RAB hemat | Calon |
|---|---|---:|---|
| Tukang pipa | 2a Pipa air bawah lantai dan ujinya (minggu 6 s.d. 7); 2b Pipa luar, lubang pembersih (minggu 7); 6b Pipa air di dinding (minggu 20 s.d. 21); 8c Isi KM belakang (minggu 22); 10b Pompa, area cuci, uji air (minggu 22) | Rp 25.884.640 | belanja-tahap-1-hemat.md, kelompok pipa |
| Tukang septic dan sumur | 2c Bak pengendap, sumur resapan (minggu 6 s.d. 8) | Rp 16.700.000 | belanja-tahap-1-hemat.md, kelompok buis |
| Aplikator anti rayap | 2e Anti rayap di bawah lantai (minggu 9) | Rp 4.459.612 | belanja-tahap-1-hemat.md, kelompok rayap |
| Aplikator atap | 5 Rangka atap, Rufingku, wuwungan (minggu 18 s.d. 20) | Rp 92.142.092 | belanja-tahap-1-hemat.md, kelompok atap |
| Aplikator kusen | 7 Kusen aluminium, jendela, pintu luar (minggu 20 s.d. 21) | Rp 38.324.000 | belanja-tahap-1-hemat.md, kelompok aluminium |
| Tukang listrik | 6a Pipa dan dus listrik, titik cadangan, arde (minggu 20 s.d. 21); 10a Kabel, saklar, stop kontak, lampu, panel, uji listrik (minggu 21 s.d. 23) | Rp 16.785.000 | belanja-tahap-1-hemat.md, kelompok listrik |
| Aplikator gipsum | 7b Partisi gipsum ruang kerja dan dinding TV dengan dus listriknya (minggu 21) | Rp 5.166.525 |  |

Minta harga jasa saja:

- Tukang pipa: pipa air bersih dan buangan di bawah lantai dan di dinding, uji tekanan dan uji alir, pasang isi KM belakang, area cuci, dan pengatur tekanan pompa (titik di PL-101 s.d. PL-106).
- Tukang listrik: titik lampu dan saklar 19 titik, titik stop kontak 19 titik, titik cadangan daya 1 titik, pipa cadangan dengan dus dan tali penarik 3 titik; panel dan arde, uji isolasi dan arde, lembar hasil uji (listrik-dan-arde.md).

## 4. Calon tukang di sekitar lahan

Dari Bing Maps, dicek 15-12-2026; jarak garis lurus dari titik lahan. Tukang dari kenalan dan tetangga lahan tetap pilihan pertama; daftar ini cadangan bila belum ketemu. Kontraktor yang sudah dihubungi Desember 2026 ada di docs/survei-kontraktor.md.

### Tukang bangunan dan pemborong jasa

Untuk: regu bata, beton, plester, keramik.

| Nama | Alamat | Jarak | Telepon / WA | Sumber | Catatan |
|---|---|---:|---|---|---|
| Jasa Tukang Bangunan Partner Usaha | Jl. Lintas Tengah Sumatera, Pemanggilan, Natar | 3,6 km | 0813-1669-4761 | [Bing Maps](https://www.bing.com/maps?ss=ypid.YNC4248422994CD4F7) |  |
| Kontraktor Bangun Renovasi Tukang Rumah | Jl. Durian, Gedong Air | 9,8 km | 0821-7568-7777 | [Bing Maps](https://www.bing.com/maps?ss=ypid.YN15451E5D1D107198) |  |
| Tukang Bangunan Kang Yatno | Pesawaran | 10,2 km | 0852-1820-1238 | [Bing Maps](https://www.bing.com/maps?ss=ypid.YN41628E4AC55D60BF) |  |
| Tukang bangunan berpengalaman | Jl. Pulau Sebesi, Sukabumi Indah | 15,1 km | 0813-7315-8088 | [Bing Maps](https://www.bing.com/maps?ss=ypid.YN44F356E9F74DBC2E) |  |
| Pemborong jasa tukang bangunan | Jl. Raya Pemda, Bulurejo | 15,7 km | 0857-3887-7724 | [Bing Maps](https://www.bing.com/maps?ss=ypid.YNBFCE497D49131471) |  |

### Tukang listrik dan instalatir

Untuk: pipa, kabel, panel, arde, uji; pilih yang bisa mengurus SLO.

| Nama | Alamat | Jarak | Telepon / WA | Sumber | Catatan |
|---|---|---:|---|---|---|
| Instalatir Listrik | Jl. Bhayangkara, Labuhan Dalam | 8,3 km | 0822-4673-4532 | [Bing Maps](https://www.bing.com/maps?ss=ypid.YND400244C9B8946A2) |  |
| Teknisi Instalasi Listrik | Gg. Sendang, Jagabaya II | 11,7 km | 0812-7307-9575 | [Bing Maps](https://www.bing.com/maps?ss=ypid.YN377AC46EEFD8D676) |  |
| Jasa Perbaikan Instalasi Listrik Bandar Lampung | Jl. Mawar III, Way Kandis | 12,2 km | 0811-7911-971 | [Bing Maps](https://www.bing.com/maps?ss=ypid.YN682D8B7C2B2FCC08) |  |
| Herman Tolok Instalatir Listrik | Jl. Dusun 5, Fajar Baru | 16,1 km | 0853-8033-3392 | [Bing Maps](https://www.bing.com/maps?ss=ypid.YNF1CE8ABE17B8A7EB) |  |
| Instalatir Listrik PLN | Pesawaran | 21,9 km | 0821-9623-4320 | [Bing Maps](https://www.bing.com/maps?ss=ypid.YNA7D461C242CD1526) |  |

### Sewa alat

Untuk: molen untuk beton sloof dan septic, perancah untuk ring balok.

| Nama | Alamat | Jarak | Telepon / WA | Sumber | Catatan |
|---|---|---:|---|---|---|
| Lampung Sewa (rental alat) | Gg. Kelinci 40, Gedong Air | 10,0 km | 0812-3009-5544 | [Bing Maps](https://www.bing.com/maps?ss=ypid.YNBEAD6912FD38185) | sewa molen dan alat |
| Sewa Scaffolding Lampung | Jl. Morotai Dalam I, Jagabaya III | 13,0 km | 0811-793-825 | [Bing Maps](https://www.bing.com/maps?ss=ypid.YNAE6FBCEB110D12C1) |  |
| Bengkel Sewa Molen | Jl. Yasir Hadi Broto, Sidodadi | 14,5 km | 0812-7185-3996 | [Bing Maps](https://www.bing.com/maps?ss=ypid.YNDE155B1C45F1E43B) | sewa, servis, jual beli molen |
| Erhassa Scaffolding 99 | Jl. Nangka 4, Harapan Jaya | 14,5 km | 0811-726-393 | [Bing Maps](https://www.bing.com/maps?ss=ypid.YNA45E48FE38BC5721) |  |

## 5. Wawancara calon tukang

- Pernah membangun rumah bata dengan kolom praktis, latei, dan ring balok; minta alamat satu rumah yang sudah jadi untuk dilihat.
- Bisa membaca gambar kerja: denah, gambar struktur STR, dan gambar pipa PL; mau mengikuti urutan pegangan-tahapan.md (selongsong sebelum cor, pipa difoto sebelum ditimbun, atap sebelum plester).
- Alat yang dibawa sendiri: waterpass, selang ukur, meteran, gerinda, bor, alat besi; molen dan perancah sewa atau milik tukang.
- Harian atau borongan jasa per satuan (tabel bagian 2), hari kerja seminggu, jam kerja, bayar tiap Sabtu sesuai hari hadir.
- Kepala tukang: siapa yang memimpin regu dan menghitung kebutuhan bahan seminggu ke depan.
- Menginap di lokasi atau pulang: perlu gudang kerja, air, dan listrik kerja (pos persiapan).

## Contoh pesan WA ke tukang

```text
Selamat pagi Pak. Saya Hasya, akan membangun rumah 1 lantai 10 × 15 m (luas lantai ±136 m²) di Desa Sukabanjar, Gedong Tataan
(lokasi: https://maps.app.goo.gl/pVcdeGEDsgXqC1P4A). Bahan dari saya, gambar kerja sudah ada.
Saya mencari regu 2 tukang + 2 kenek untuk ±4 bulan kerja dalam ±5 bulan jadwal (ada jeda menunggu tukang lain): pondasi batu kali, sloof, septic tank beton, dinding bata dengan kolom praktis dan ring balok, rabat, plester KM, keramik.
Mohon info harga harian tukang dan kenek, atau harga borongan jasa per m² / m³ (daftar volume saya kirim).
Kapan Bapak bisa melihat lokasi? Terima kasih.
```
