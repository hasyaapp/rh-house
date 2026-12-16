# Versi full tahap 1 Rumah Tropis 65 (layout 10 × 15): urutan dokumen

Prioritas pemilik sejak 15-12-2026 (diskusi 15-12-2026, rekaman [YouTube](https://youtube.com/live/CHNclRcv1Yk)): tahap 1 dikerjakan menurut versi full, yaitu isi tahap 1 [rab.md](rab.md) dengan gambar kerja yang sama. Versi hemat dikesampingkan dan tetap disimpan ([versi-hemat.md](versi-hemat.md)).

Revisi denah dari diskusi Geo Arsitek 15-12-2026 sudah masuk model, gambar kerja, RAB, dan dokumen: dinding bata as 3 dan pintu geser gantung PG-3 dapur dihapus, pintu dapur ke halaman sumur dihapus, pintu gudang di ujung timur, kulkas di sudut barat laut, KM belakang berpintu dari dapur, ruang kerja selebar sisi utara dengan partisi gipsum dan bukaan 900 ke foyer (pintu P-2 dan kaca mati J-4 dihapus), foyer terbuka, kepala tempat tidur kamar anak di samping pintu, dan pipa cabang ke titik air ½".

Revisi pemilik 16-12-2026 di atasnya, tetap memakai sistem yang disarankan Geo Arsitek (partisi tanpa pondasi, bukaan tanpa daun, batas ruang dengan tanaman): dinding TV partisi gipsum +2,50 di as 3 dengan bukaan 1.000 tanpa daun di ujung selatan, TV di muka timurnya menghadap pintu utama dan lesehan di depannya, sekat rak tanaman F-29 berpanel belakang di batas foyer dan ruang keluarga, sehingga meja dapur tidak terlihat dari pintu utama dan pintu geser halaman sumur; tanpa ruang tamu (tamu satu dua orang di ruang kerja); tanpa kipas plafon (kipas berdiri di stop kontak KB); partisi ruang kerja segaris dinding halaman sumur selatan (as C), jadi ruang kerja 375 lebih dalam (12,7 m² menjadi 14,9 m²) dan muka utara ruang keluarga dan foyer lurus tanpa tekukan. Halaman sumur, kolom, dan jendela J-2 tidak diubah. Sisa tahap 1 yang perlu disiapkan Rp 408.097.699 menjadi Rp 391.606.101 sesudah revisi 15-12-2026 dan Rp 392.780.488 sesudah revisi 16-12-2026 ([rab.md](rab.md)).

Versi full di atas batas anggaran Rp 350.000.000. Selisihnya ada di ringkasan [belanja-tahap-1.md](belanja-tahap-1.md); minggu ketika uang keluar kumulatif melewati batas, sehingga dana tambahan harus sudah ada, ada di ringkasan [arus-kas-tahap-1.md](arus-kas-tahap-1.md). Bila dana tambahan tidak ada, langkah di tabel Paket hemat [rab-hemat-tahap-1.md](rab-hemat-tahap-1.md) bisa dipakai lagi satu per satu.

Dibaca berurutan:

1. [rab.md](rab.md) dan [boq.md](boq.md): RAB rumah lengkap, isi tahap 1, sisa yang perlu disiapkan, dan volume.
2. [kurva-s.md](kurva-s.md): jadwal tahap 1 per minggu dan kurva S.
3. [rks.md](rks.md), [pegangan-tahapan.md](pegangan-tahapan.md), dan [listrik-dan-arde.md](listrik-dan-arde.md): syarat tiap pekerjaan, urutan langkah di lapangan, dan instalasi listrik.
4. [pbg-dan-insinyur.md](pbg-dan-insinyur.md) dan [paket-kirim.md](paket-kirim.md): langkah 0, PBG di SIMBG, retribusi, pertanyaan untuk insinyur, dan PDF untuk Geo Arsitek dan insinyur struktur.
5. [tukang-tahap-1.md](tukang-tahap-1.md): regu, orang per pekerjaan, daftar volume untuk harga upah, tukang khusus, aplikator, dan calon tukang.
6. [kesepakatan-kerja-tahap-1.md](kesepakatan-kerja-tahap-1.md): contoh kesepakatan regu harian dan pekerjaan borongan dengan syarat terimanya.
7. [belanja-tahap-1.md](belanja-tahap-1.md): daftar belanja bahan, kapan beli, toko terdekat, pesan WA.
8. [arus-kas-tahap-1.md](arus-kas-tahap-1.md): uang keluar per minggu dan dana per blok 4 minggu.

Yang dikerjakan di tahap 1 versi full tetapi tidak di versi hemat:

- septic tank ST-U1 dipesan ke tukang septic (bahan dan pasang), tidak dicor regu;
- pondasi tiang teras (dicor bersama pondasi), tiang teras, atap teras, dan lisplang;
- plester dengan acian, termasuk muka luar;
- keramik dinding KM belakang penuh, roster dinding dalam, 6 stop kontak dinding dalam, bak penangkap lemak;
- urugan peninggian lantai seluruhnya dengan tanah urug yang dibeli (versi hemat memakai sisa tanah galian pondasi lebih dulu), dan pembersihan akhir oleh regu.

Bila model, gambar, atau RAB berubah, jalankan ulang dari folder `viewer/tools/rumah-tropis` dengan `RT_MODEL=model_10x15`: `rab.py`, `jadwal.py`, `hemat.py`, `jadwal_hemat.py`, `belanja.py`, `tukang.py`, `arus_kas.py`, `pbg.py`, `kesepakatan.py`, `paket.py`, lalu `cek_silang.py`. Skrip persiapan menulis kedua versi sekaligus; berkas versi full tanpa akhiran, versi hemat berakhiran `-hemat`.

## Acuan tahap 3

Desain akhir rumah yang dibangun belakangan, di luar batas Rp 350.000.000, supaya kerangka tahap 1 dan 2 tidak salah tempat:

- [desain-interior.md](desain-interior.md), ID-101 s.d. ID-204: perabot, bahan, lampu, AC, gorden, isi KM, titipan kerangka per tahap, dan perkiraan biaya.
- [pagar-dan-gerbang.md](pagar-dan-gerbang.md), AR-801 dan AR-802: pagar depan, gerbang geser G-1, pintu orang G-2, pipa per tahap, dan perkiraan biaya.
- Folder `visual` (15 gambar 3D), `visual-acuan.pdf`, dan model SketchUp `rumah-tropis-65-10x15-acuan.skp`; PDF dan model tidak masuk git.
- `paket-kirim/acuan-tahap-3.pdf`: semua acuan di atas dalam satu PDF (pengantar dengan biaya dan titipan, visual, lembar, dan dokumen) untuk dikirim ke aplikator interior dan tukang pagar; tidak masuk git.

Titipan tahap 1 dari acuan ini sudah masuk gambar kerja dan RAB: pipa wastafel KM dalam dan pipa cadangan gerbang. Bila model berubah, jalankan ulang `interior.py`, `gerbang.py`, `visual.py`, dan `sketchup_c.py --acuan`, lalu `sampul.py`, `paket.py`, dan `acuan.py`.
