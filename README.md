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

Cek apakah root == null; jika ya, langsung kembalikan array kosong.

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

---

 ## 4. Cara Menjalankan Web

### Prasyarat
* Menggunakan bahasa HTML
* Menggunakan extensi live server
* Dibangun menggunakan Visual Studio Code

### Cara Menjalankan
1. **Buka file HTML di browser**
   Klik kanan file binaryTreeIteratif atau binaryTreeRekursif di file explorer dan pilih opsi buka dengan browser

2. **Upload file dataset**
   Berupa Excel atau CSV

3. **Pilih data yang diambil**
   Proses Semua Data: Memasukkan seluruh baris kategori dari file ke dalam struktur pohon biner.

Proses Sebagian Data: Memunculkan kolom input angka sehingga pengguna bisa memilih memproses sebagian data saja.
   
4. **Klik proses dan tampilkan hierarki**
   Menyusun data kategori dan sub-kategori ke dalam bentuk Balanced Binary Tree lengkap dengan levelnya, lalu menampilkan urutan kunjungan Preorder beserta waktu eksekusinya dalam milidetik (ms).

5. **Cari di kolom pencarian navigasi katalog**
   Menelusuri pohon biner menggunakan algoritma Preorder untuk mencari kategori atau sub-kategori tertentu, lalu menampilkan ID, level hierarki (ROOT atau Lv.1, Lv.2, dst.), dan nama kategorinya.

6. **Klik Benchmark**
   Menguji waktu eksekusi algoritma pada 6 skala ukuran masukan: n = 100, 1.000, 5.000, 10.000, 50.000, dan 100.000 node, lalu menampilkan hasilnya ke dalam tabel, kartu statistik (Waktu Tercepat & Waktu Terlama), serta grafik garis

7. **Klik Simulasi**
   Animasi pohon biner mini (7 node) yang menyala satu per satu secara berurutan mengikuti pola Node → Left → Right untuk memperlihatkan cara kerja traversal preorder secara visual.

8. **Ekspor hasil running time**
Mengunduh hasil tabel waktu eksekusi ke dalam file CSV

## 5. Screenshot

### 5.1 Membuka Aplikasi di Browser
Klik kanan file `binaryTreeIteratif.html` atau `binaryTreeRekursif.html` di File Explorer, lalu pilih **Open with** browser.

<p align="center">
  <img width="750" alt="Membuka file di browser" src="https://github.com/user-attachments/assets/430ff791-c004-4385-b167-ec11470b253f" />
</p>

---

### 5.2. Upload File Dataset (`amazon_categories.csv` / `.xlsx`)
Klik tombol **Upload Excel / CSV** dan pilih file dataset kategori Amazon.

<p align="center">
  <img width="600" alt="Upload file dataset" src="https://github.com/user-attachments/assets/1f8bb34e-93e3-48ad-8fbf-8f25bae868fd" />
</p>

---

### 5.3. Memilih Jumlah Data yang Diproses
Pilih mode **Proses Semua Data** untuk memproses seluruh baris dataset, atau **Proses Sebagian Data** untuk menentukan jumlah tertentu.

| Mode Proses Semua Data | Mode Proses Sebagian Data |
| :---: | :---: |
| <img width="420" alt="Proses semua data" src="https://github.com/user-attachments/assets/5495c7e8-60e8-423f-8d39-810e74b2062f" /> | <img width="420" alt="Proses sebagian data" src="https://github.com/user-attachments/assets/eee793b4-8980-4ec2-bd50-d445c05e8aa0" /> |

---

### 5.4. Menampilkan Hierarki Katalog Produk (Preorder Traversal)
Menampilkan urutan kunjungan Preorder (**Node → Left → Right**) beserta kedalaman level kategori dan waktu eksekusinya dalam milidetik (`ms`).

<p align="center">
  <img width="750" alt="Hierarki Katalog Produk" src="https://github.com/user-attachments/assets/94b289e8-a6e8-4380-8bba-c5330a21a369" />
</p>

---

### 5.5. Pengujian Benchmark & Simulasi Visual Pohon Biner
* **Benchmark:** Menguji waktu eksekusi pada skala $n = 100$ hingga $100.000$ node lengkap dengan kartu statistik dan grafik garis.
* **Simulasi:** Animasi pohon biner mini yang memperlihatkan alur penelusuran Preorder secara visual.

| Hasil Benchmark & Grafik | Simulasi Visualisasi Tree |
| :---: | :---: |
| <img width="420" alt="Benchmark dan Grafik" src="https://github.com/user-attachments/assets/ce43cbab-9963-46b7-ac2b-2e0efee1ae0c" /> | <img width="420" alt="Simulasi Pohon Biner" src="https://github.com/user-attachments/assets/17f75dc2-950e-44c6-a892-1a99076a994c" /> |

---

### 5.6. Export Hasil Benchmark ke CSV
Mengunduh tabel hasil pengujian waktu eksekusi ke dalam file `.csv`.

| Tombol Export CSV | File Hasil Unduhan |
| :---: | :---: |
| <img width="450" alt="Export CSV" src="https://github.com/user-attachments/assets/73a52fff-b7dc-4594-aca1-629822bf7335" /> | <img width="380" alt="File CSV Terunduh" src="https://github.com/user-attachments/assets/31b922ab-8839-49bf-afd3-8cc02d0c5cfd" /> |

## 6. Perbandingan Running Time

### Pendekatan Iteratif

<p align="center">
  <img width="748" alt="Tabel Benchmark Iteratif" src="https://github.com/user-attachments/assets/7f1cf1f8-eb41-4afb-a5e1-ba765fe942c1" />
</p>

<p align="center">
  <img width="734" alt="Grafik Benchmark Iteratif" src="https://github.com/user-attachments/assets/e833e4a5-98d8-4d5b-aa26-0ac2a7878fb2" />
</p>

---

### Pendekatan Rekursif

<p align="center">
  <img width="731" alt="Tabel Benchmark Rekursif" src="https://github.com/user-attachments/assets/896228a4-08aa-4ffd-8e57-6371a010d1aa" />
</p>

<p align="center">
  <img width="734" alt="Grafik Benchmark Rekursif" src="https://github.com/user-attachments/assets/df87b5f2-a28f-42c7-982e-64873056f33d" />
</p>

#Tabel kelas kompleksitas masing masing algoritma
| Algoritma | Kompleksitas Waktu | Kompleksitas Ruang | Keterangan Mekanisme |
| :--- | :---: | :---: | :--- |
| Preorder Rekursif | O(n) | O(h) (Worst Case: O(n)) | Menggunakan call stack bawaan sistem untuk melacak simpul yang belum dikunjungi. |
| Preorder Iteratif | O(n) | O(h) (Worst Case: O(n)) | Menggunakan struktur data stack eksplisit yang dikelola secara manual di memori heap. |

# Analisis perbandingan kedua algoritma
Kedua algoritma sama sama memiliki kompleksitas waktu O(n)(karena wajib mengunjungi seluruh simpul tepat satu kali) dan kompleksitas ruang O(h) O(log n) pada pohon seimbang hingga O(n) pada pohon miring. Dengan demikian, teori memprediksi bahwa seiring bertambahnya ukuran masukan (n), waktu eksekusi kedua algoritma seharusnya meningkat secara bertahap dan proporsional tanpa lonjakan ekstrem.

performa kedua algoritma pada ukuran masukan kecil hingga menengah (n = 100 hingga n = 10.000) menunjukkan kesesuaian yang cukup baik dengan teori. Kedua metode berjalan sangat cepat di kisaran 0.0000 ms hingga 0.2000 ms. Pada rentang ini, versi iteratif terlihat sedikit lebih unggul dan stabil tetap tercatat 0.0000 ms hingga n = 5.000 dan baru naik menjadi 0.1000 ms pada n = 10.000 karena tidak terbebani oleh overhead pembuatan stack frame dari pemanggilan fungsi berulang seperti yang terjadi pada versi rekursif.

Namun, pada ukuran masukan besar (n = 50.000 dan n = 100.000), grafik hasil empiris mulai menyimpang dari garis linear murni yang diprediksi teori. Pada Preorder Rekursif, waktu eksekusi melonjak tajam ke 6.2000 ms di n = 50.000, namun justru turun drastis menjadi 1.7000 ms di n = 100.000. Sementara itu, pada Preorder Iteratif, waktu eksekusi masih sangat cepat di n = 50.000 (0.9000 ms), tetapi melonjak lebih dari enam kali lipat menjadi 6.1000 ms saat ukuran masukan hanya digandakan menjadi n = 100.000.

Secara keseluruhan, hasil empiris tetap selaras dengan teori bahwa kedua algoritma memiliki efisiensi dasar yang sangat tinggi, terbukti dari waktu eksekusi yang masih berada di bawah 10 milidetik bahkan hingga 100.000 data. Perbedaan utamanya terletak pada aspek keandalan memori: meskipun rekursif lebih ringkas secara penulisan, Preorder Iteratif tetap lebih direkomendasikan untuk skenario nyata berskala besar karena mampu menghindari risiko Stack Overflow akibat keterbatasan kapasitas call stack bawaan sistem.

#Referensi
kaggle.com/datasets/asaniczka/amazon-products-dataset-2023-1-4m-products
