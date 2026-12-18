# [Judul Proyek: Studi Kasus / Fitur — Algoritma Iteratif vs. Algoritma Rekursif]

> **Mata Kuliah:** Analisis Kompleksitas Algoritma (CAK2BAB2)  
> **Semester:** Genap 2026/2027  
> **Nomor Soal / Studi Kasus:** 30 — Traversal Pohon Biner Preorder

---

## 1. Anggota Kelompok
| NIM | Nama Lengkap |
| :--- | :--- |
| `103022500080` | `[Muhammad Rayhan Auliaurrahman Nugroho]` |
| `103022500062` | `[Ziyad Althaf Fayyadh]` |
| `103022530023` | `[Ravael Imanuel Herman]` |

---

## 2. Deskripsi Studi Kasus Permasalahan
Menyusun struktur hierarki kategori dan sub-kategori produk sebagai pohon biner berdasarkan Amazon Products Dataset 2023, lalu menelusurinya untuk navigasi katalog produk.

* **Sumber / Karakteristik Dataset:** kaggle.com/datasets/asaniczka/amazon-products-dataset-2023-1-4m-products
* **Skenario / Fitur yang Dibahas:** Pembangunan Hierarki Binary Tree & Traversal Preorder, Import Dataset (CSV / Excel) & Sampel Bawaan, pilihan Proses Semua Data atau Proses Sebagian Data, Tampilan Hierarki & Pencarian Katalog, Benchmark & Metrik Ringkas, Grafik, Simulasi & Ekspor
* **Strategi Persiapan Data Uji:** 
  * Ukuran input kecil 100, diambil menggunakan *sampling* dari dataset asli.
  * Ukuran input besar 1000, 5.000, 10.000, 50.000, 100.000 menggunakan duplikasi/*bootstrap* dari data asli karena ukuran dataset awal lebih kecil.

---

## 3. Deskripsi Algoritma & Relevansi terhadap Studi Kasus

### 3.1 Algoritma Iteratif: `binaryTreeIteratif`
* **Alur Kerja:** 

Cek apakah root === null; jika ya, langsung kembalikan array kosong [].

Inisialisasi array result untuk menampung urutan node yang dikunjungi, serta struktur data Stack eksplisit (const stack = [root]) yang diisi node akar (root).

Selama stack masih berisi node, keluarkan elemen paling atas dengan stack.pop() lalu simpan ke dalam result (Node).

Periksa anak kanan (current.right); jika ada, dorong ke dalam stack lebih dahulu.

Periksa anak kiri (current.left); jika ada, dorong ke dalam stack setelahnya.

Karena stack menggunakan prinsip LIFO (Last In, First Out), memasukkan right lebih dulu memastikan left selalu berada di posisi paling atas sehingga diproses terlebih dahulu (Node → Left → Right).

Setelah stack kosong, kembalikan result.
Perulangan yang Digunakan:
Menggunakan perulangan while (stack.length > 0) (kondisional). Perulangan ini dipilih karena jumlah node dalam pohon tidak langsung diketahui
* **Relevansi dengan Studi Kasus:** 
Aman untuk Katalog Skala Besar: Pada dataset produk Amazon yang dapat berkembang hingga puluhan atau ratusan ribu kategori/sub-kategori, seperti uji hingga n = 100.000, versi iteratif tidak bergantung pada call stack bawaan html, sehingga bebas dari risiko Maximum Call Stack Size Exceeded (stack overflow) meskipun kedalaman pohon sangat tinggi atau tidak seimbang.

Stabilitas Performa Navigasi: Cocok untuk mesin pencari atau fitur penelusuran katalog e-commerce di sisi backend/browser karena penggunaan memorinya terkontrol secara eksplisit melalui array stack.

### 3.2 Algoritma Rekursif: `binaryTreeRekursif`
* **Cara Kerja Singkat:** 
Base Case:
Rekursi berhenti saat penelusuran mencapai cabang kosong (null), misalnya setelah melewati leaf node (sub-kategori paling ujung). Base case ini mencegah pemanggilan fungsi tanpa akhir.
Recursive case:
Pada setiap node, fungsi langsung mencatat node saat ini (Node), lalu memanggil dirinya sendiri untuk menelusuri seluruh subtree kiri (Left) terlebih dahulu sebelum berpindah ke subtree kanan (Right).
Pemecahan dan penggabungan masalah:
Pemecahan (Divide): Masalah besar (menelusuri seluruh pohon kategori Amazon berukuran n) dipecah secara alami menjadi dua submasalah yang lebih kecil dengan struktur pohon biner yang sama, yakni menelusuri subtree kiri (root.left) dan subtree kanan (root.right).

Penggabungan (Combine): Seluruh panggilan rekursif berbagi satu referensi array result yang sama. Setiap kali sebuah node dikunjungi, nilainya langsung ditambahkan (push) ke result. Karena eksekusinya mengikuti urutan Node → Left → Right, gabungan seluruh kunjungan tersebut otomatis membentuk daftar navigasi Preorder yang utuh tanpa memerlukan tahap merge tambahan.
* **Relevansi dengan Studi Kasus:** Representasi Hierarki yang Alami: Struktur kategori dan sub-kategori Amazon (amazon_categories.csv) bersifat hierarkis—sebuah kategori memiliki sub-kategori yang bentuknya serupa dengan pohon induknya. Pendekatan rekursif mencerminkan sifat hierarki tersebut secara langsung sehingga kode jauh lebih ringkas, mudah dibaca, dan mudah dirawat untuk keperluan pencetakan struktur katalog maupun export hierarki top-down.Efisien pada Pohon Seimbang: Ketika pohon dibangun secara seimbang (balanced binary tree), tinggi pohon hanya $O(\log n)$, sehingga kedalaman call stack tetap sangat kecil dan aman bahkan pada skala n = 100.000.

*(Catatan: Kedua algoritma diimplementasikan secara mandiri di folder `src/` tanpa menggunakan fungsi bawaan bahasa pemrograman atau pustaka pihak ketiga untuk proses inti algoritma.)*

---

## 4. Cara Menjalankan Aplikasi
Aplikasi ini berjalan secara lokal (*localhost*) dan tidak mewajibkan *deployment* ke server publik.

### Prasyarat
* [Sebutkan bahasa/runtime/framework yang digunakan, contoh: Python 3.x / Node.js / Browser modern]
* [Sebutkan dependensi tambahan jika ada, atau tulis "Tidak ada dependensi eksternal" jika memakai HTML/CSS/JS murni]

### Langkah Instalasi & Menjalankan Secara Lokal
1. **Clone repositori:**
   ```bash
   git clone [URL_REPOSITORI_GITHUB_KALIAN]
   cd [NAMA_REPO]
