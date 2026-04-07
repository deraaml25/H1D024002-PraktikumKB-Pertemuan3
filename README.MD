# H1D024002-PraktikumKB-Pertemuan3

Repositori ini berisi source code pengerjaan **Acara Praktikum 3 — Logika Fuzzy 2** mata kuliah Kecerdasan Buatan. Kedua studi kasus diselesaikan menggunakan metode **Fuzzy Mamdani** dengan library `scikit-fuzzy` di Python.

---

## Studi Kasus 1 — Toko Hewan (Udin Pet Shop)

### Deskripsi

Toko hewan peliharaan "Udin Pet Shop" ingin mengoptimalkan persediaan stok makanan hewan menggunakan logika fuzzy Mamdani. Sistem ini mempertimbangkan data penjualan, permintaan pasar, harga item, dan profit untuk menentukan jumlah stok makanan yang optimal — agar dapat memenuhi permintaan, memaksimalkan profit, dan meminimalkan overstock atau kekurangan stok.

### Variabel & Himpunan Fuzzy

**Input:**

| Variabel | Semesta Pembicaraan | Himpunan Fuzzy |
|---|---|---|
| Barang Terjual | [0 – 100] | Rendah, Sedang, Tinggi |
| Permintaan | [0 – 300] | Rendah, Sedang, Tinggi |
| Harga per Item | [0 – 100.000] | Murah, Sedang, Mahal |
| Profit | [0 – 4.000.000] | Rendah, Sedang, Banyak |

**Output:**

| Variabel | Semesta Pembicaraan | Himpunan Fuzzy |
|---|---|---|
| Stok Makanan | [0 – 1000] | Sedang, Banyak |

### Aturan Fuzzy

| No | Kondisi | Output |
|---|---|---|
| 1 | Barang Terjual **tinggi** AND Permintaan **tinggi** AND Harga **murah** AND Profit **banyak** | Stok Makanan **banyak** |
| 2 | Barang Terjual **tinggi** AND Permintaan **tinggi** AND Harga **murah** AND Profit **sedang** | Stok Makanan **sedang** |
| 3 | Barang Terjual **tinggi** AND Permintaan **sedang** AND Harga **murah** AND Profit **sedang** | Stok Makanan **sedang** |
| 4 | Barang Terjual **sedang** AND Permintaan **tinggi** AND Harga **murah** AND Profit **sedang** | Stok Makanan **sedang** |
| 5 | Barang Terjual **sedang** AND Permintaan **tinggi** AND Harga **murah** AND Profit **banyak** | Stok Makanan **banyak** |
| 6 | Barang Terjual **rendah** AND Permintaan **rendah** AND Harga **sedang** AND Profit **sedang** | Stok Makanan **sedang** |

### Soal

> Berapa jumlah persediaan stok makanan, jika:
> - Barang Terjual = **80**
> - Permintaan = **255**
> - Harga per Item = **Rp 25.000**
> - Profit = **Rp 3.500.000**

### File

```
studykasus1.py
```

---

## Studi Kasus 2 — Pelayanan Masyarakat (Kantor Kota Sejahtera)

### Deskripsi

Kantor Pelayanan Masyarakat Kota Sejahtera ingin menentukan tingkat kepuasan pelayanan pengaduan masyarakat menggunakan logika fuzzy. Sistem ini mempertimbangkan empat variabel penilaian untuk memberikan penilaian objektif mengenai tingkat kepuasan masyarakat terhadap pelayanan yang diberikan.

### Variabel & Himpunan Fuzzy

**Input:**

| Variabel | Semesta Pembicaraan | Himpunan Fuzzy |
|---|---|---|
| Kejelasan Informasi | [0 – 100] | Tidak Memuaskan, Cukup Memuaskan, Memuaskan |
| Kejelasan Persyaratan | [0 – 100] | Tidak Memuaskan, Cukup Memuaskan, Memuaskan |
| Kemampuan Petugas | [0 – 100] | Tidak Memuaskan, Cukup Memuaskan, Memuaskan |
| Ketersediaan Sarpras | [0 – 100] | Tidak Memuaskan, Cukup Memuaskan, Memuaskan |

**Output:**

| Variabel | Semesta Pembicaraan | Himpunan Fuzzy |
|---|---|---|
| Kepuasan Pelayanan | [0 – 400] | Tidak Memuaskan, Kurang Memuaskan, Cukup Memuaskan, Memuaskan, Sangat Memuaskan |

### Aturan Fuzzy

| No | Kondisi | Output |
|---|---|---|
| 1 | Info **TM** AND Syarat **TM** AND Petugas **TM** AND Sarpras **TM** | Kepuasan **Tidak Memuaskan** |
| 2 | Info **TM** AND Syarat **TM** AND Petugas **TM** AND Sarpras **CM** | Kepuasan **Tidak Memuaskan** |
| 3 | Info **TM** AND Syarat **TM** AND Petugas **TM** AND Sarpras **M** | Kepuasan **Tidak Memuaskan** |
| 4 | Info **TM** AND Syarat **TM** AND Petugas **CM** AND Sarpras **TM** | Kepuasan **Tidak Memuaskan** |
| 5 | Info **TM** AND Syarat **TM** AND Petugas **CM** AND Sarpras **CM** | Kepuasan **Tidak Memuaskan** |
| 6 | Info **TM** AND Syarat **TM** AND Petugas **CM** AND Sarpras **M** | Kepuasan **Cukup Memuaskan** |
| 7 | Info **TM** AND Syarat **TM** AND Petugas **M** AND Sarpras **TM** | Kepuasan **Tidak Memuaskan** |
| 8 | Info **TM** AND Syarat **TM** AND Petugas **M** AND Sarpras **CM** | Kepuasan **Cukup Memuaskan** |
| 9 | Info **TM** AND Syarat **TM** AND Petugas **M** AND Sarpras **M** | Kepuasan **Cukup Memuaskan** |
| 10 | Info **CM** AND Syarat **CM** AND Petugas **CM** AND Sarpras **M** | Kepuasan **Memuaskan** |
| 11 | Info **CM** AND Syarat **CM** AND Petugas **M** AND Sarpras **M** | Kepuasan **Memuaskan** |
| 12 | Info **CM** AND Syarat **M** AND Petugas **M** AND Sarpras **M** | Kepuasan **Sangat Memuaskan** |
| 13 | Info **M** AND Syarat **M** AND Petugas **M** AND Sarpras **M** | Kepuasan **Sangat Memuaskan** |

> **Keterangan:** TM = Tidak Memuaskan, CM = Cukup Memuaskan, M = Memuaskan

### Soal

> Berapa nilai tingkat kepuasan pelayanan, jika:
> - Kejelasan Informasi = **80**
> - Kejelasan Persyaratan = **60**
> - Kemampuan Petugas = **50**
> - Ketersediaan Sarpras = **90**

### File

```
studykasus2.py
```

---

## Cara Menjalankan

### Prasyarat

```bash
pip install numpy scikit-fuzzy matplotlib
```

### Studi Kasus 1

```bash
python studykasus1.py
```

### Studi Kasus 2

```bash
python studykasus2.py
```

---

## Struktur Repositori
```
NIM-PraktikumKB-Pertemuan3/
├── README.md
├── studykasus1.py
└── studykasus2.py
```

---

## Teknologi

- **Python 3.x**
- **NumPy** — pembentukan universe dan operasi numerik
- **scikit-fuzzy** — fuzzifikasi, inferensi Mamdani, dan defuzzifikasi
- **Matplotlib** — visualisasi fungsi keanggotaan dan hasil inferensi

---

## Referensi

Modul Praktikum Kecerdasan Buatan — Acara Praktikum 3: Logika Fuzzy 2