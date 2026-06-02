# Binary Search Lab Iteratif vs Rekursif

Proyek ini adalah **lab interaktif berbasis web** untuk membandingkan performa algoritma Binary Search secara **iteratif** dan **rekursif** mulai dari generate dataset hingga analisis waktu eksekusi dan penggunaan memori.

## Struktur Proyek

```
Binary Search/
├── Binary Search.ipynb # Generate dataset CSV (1 juta & 10 juta baris)
└── Binary Search.html # Lab interaktif perbandingan Binary Search
```
## Cara Penggunaan

### Step 1 = Generate Dataset

Jalankan notebook `Binary Search.ipynb` di Google Colab atau Jupyter Notebook.

Notebook akan menghasilkan dua file CSV:

| File | Jumlah Data | Kolom |
|------|-------------|-------|
| `data_1juta.csv` | 1.000.000 baris | `ID`, `Nilai` |
| `data_10juta.csv` | 10.000.000 baris | `ID`, `Nilai` |

Data `Nilai` di-generate secara **acak tanpa duplikat** menggunakan `random.sample`.

### Step 2 = Buka Lab Interaktif

Buka file `Binary Search.html` langsung di browser (tidak perlu server).

### Step 3 = Upload & Jalankan

1. **Upload** file CSV hasil generate (bisa sampai 2 file sekaligus untuk perbandingan)
2. Atau klik **"+ Tambah Data Manual"** untuk input data sendiri
3. Masukkan **nilai target** yang ingin dicari
4. Klik **Jalankan** hasil langsung muncul


## Fitur Lab

### Hasil Pencarian

Setiap pencarian menampilkan perbandingan side-by-side antara dua pendekatan:

| Metrik | Iteratif | Rekursif |
|--------|-------------|-------------|
| Indeks ditemukan | ✅ | ✅ |
| ID Asli | ✅ | ✅ |
| Jumlah langkah | ✅ | ✅ |
| Waktu eksekusi (avg) | ✅ | ✅ |
| Memori stack | ✅ | ✅ |
| Kedalaman rekursi | ❌ | ✅ |

### Visualisasi (Perbandingan Lintas Dataset)

Ketika 2 dataset diupload, lab menampilkan grafik:
- **Waktu Eksekusi vs Ukuran Data**
- **Penggunaan Memori vs Ukuran Data**

### Analisa & Kesimpulan

Lab secara otomatis menghasilkan ringkasan analisis:

| Aspek | Iteratif | Rekursif |
|-------|----------|----------|
| Kompleksitas Waktu | O(log n) | O(log n) |
| Kompleksitas Memori | O(1) | O(log n) |
| Risiko Stack Overflow | Tidak ada | Ada (n sangat besar) |

## Dependensi

### Notebook
- Python 3.x
- Library standar: `csv`, `random` (tidak perlu install tambahan)

### HTML Lab
- Tidak perlu install apapun
- Berjalan langsung di browser modern (Chrome, Firefox, Edge)

---

## Catatan

- Format CSV yang diterima harus memiliki kolom **`ID`** dan **`Nilai`**
- Binary search hanya bekerja pada data **terurut** lab secara otomatis melakukan sorting sebelum pencarian
- Untuk dataset sangat besar (≥10 juta), pastikan browser memiliki memori yang cukup
