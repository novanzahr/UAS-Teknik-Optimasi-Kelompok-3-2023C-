# UAS Teknik Optimasi – Kelompok 3

## Optimasi Biaya Transportasi Distribusi Polimer PVC Menggunakan Metode Linear Programming: Kajian terhadap Model Transportasi pada Industri Petrokimia Malaysia

Repository ini merupakan dokumentasi tugas **Ujian Akhir Semester (UAS) mata kuliah Teknik Optimasi, Kelas 2023 C, Kelompok 3**, Program Studi Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Surabaya.

Proyek ini berisi hasil *mini journal review* terhadap penelitian mengenai penerapan metode **Linear Programming** dalam mengoptimalkan biaya transportasi distribusi produk Polyvinyl Chloride (PVC) pada industri petrokimia di Malaysia.

## 📌 Deskripsi Proyek

Penelitian yang dikaji membahas permasalahan distribusi produk PVC dari empat pabrik petrokimia menuju empat wilayah tujuan ekspor, yaitu China, Middle East, Europe, dan South East Asia.

Permasalahan utama yang dibahas adalah bagaimana menentukan alokasi pengiriman produk dari masing-masing pabrik ke wilayah tujuan dengan mempertimbangkan kapasitas produksi, kebutuhan permintaan, serta biaya transportasi pada setiap jalur distribusi.

Melalui kajian ini, dilakukan analisis terhadap model optimasi transportasi untuk memperoleh alokasi pengiriman yang dapat meminimalkan total biaya transportasi tanpa melanggar kendala yang telah ditentukan.

## 🎯 Tujuan

1. Memahami penerapan Linear Programming dalam menyelesaikan permasalahan optimasi biaya transportasi.
2. Menganalisis model matematis Transportation Problem yang digunakan dalam artikel.
3. Memahami penggunaan North West Corner Method (NWCM), Vogel's Approximation Method (VAM), dan Simplex Method.
4. Mengevaluasi hasil optimasi dan analisis sensitivitas pada penelitian.
5. Mengimplementasikan kembali model optimasi menggunakan Python untuk memverifikasi hasil yang diperoleh dalam artikel.

## 📚 Artikel yang Direview

**Judul:** Optimizing Transportation Cost Using Linear Programming: A Malaysian Case Study.

**Penulis:** Uwarani Krishnan dan Maslin Masrom.

**Tahun:** 2022.

**Jurnal:** Open International Journal of Informatics, Volume 10, Nomor 1, halaman 1–12.

**Link Artikel:** https://oiji.utm.my/index.php/oiji/article/view/171
                 
                  https://drive.google.com/file/d/1I-_1ifyPD4CNr1if9fLeBuTJ6Dq14x-m/view?usp=sharing 

## ⚙️ Metode yang Digunakan

Beberapa metode optimasi yang dikaji dalam proyek ini meliputi:

- **Linear Programming:** Digunakan untuk merumuskan fungsi tujuan minimisasi biaya transportasi dengan mempertimbangkan kendala kapasitas produksi dan kebutuhan distribusi.
- **North West Corner Method (NWCM):** Digunakan untuk menentukan solusi awal dengan melakukan alokasi berdasarkan posisi sel pada tabel transportasi.
- **Vogel's Approximation Method (VAM):** Digunakan untuk memperoleh solusi awal dengan mempertimbangkan penalti berdasarkan selisih dua biaya transportasi terkecil.
- **Simplex Method:** Digunakan untuk menguji optimalitas dan memperoleh solusi biaya transportasi minimum melalui Microsoft Excel Solver.
- **Sensitivity Analysis:** Digunakan untuk menganalisis pengaruh perubahan parameter terhadap solusi optimal, meliputi Range of Optimality, Range of Feasibility, dan Shadow Price.

## 💻 Implementasi Komputasional

Selain melakukan kajian terhadap metode yang digunakan dalam artikel, proyek ini juga melakukan implementasi komputasional menggunakan bahasa pemrograman Python.

Library yang digunakan:

- **NumPy:** Untuk pengolahan data biaya transportasi, kapasitas produksi, dan permintaan.
- **SciPy:** Menggunakan fungsi `linprog` untuk menyelesaikan model Linear Programming.

Implementasi dilakukan dengan membangun fungsi tujuan minimisasi biaya transportasi serta kendala berdasarkan kapasitas produksi dan kebutuhan distribusi. Model juga mempertimbangkan penambahan tujuan dummy untuk menyeimbangkan total pasokan dan permintaan.

## 📊 Hasil dan Pembahasan

Berdasarkan hasil kajian, diketahui bahwa total kapasitas produksi dari empat pabrik sebesar 405.000 ton per tahun, sedangkan total permintaan dari empat wilayah tujuan sebesar 375.000 ton per tahun.

Oleh karena itu, ditambahkan satu tujuan dummy dengan kapasitas 30.000 ton dan biaya transportasi nol untuk menyeimbangkan model transportasi.

Hasil penyelesaian dalam artikel menunjukkan:

| Metode | Total Biaya |
|---|---:|
| North West Corner Method | RM120.000.000 |
| Vogel's Approximation Method | RM122.500.000 |
| Simplex Method (Excel Solver) | RM120.000.000 |

Implementasi menggunakan Python dan SciPy juga berhasil memperoleh total biaya transportasi minimum yang sama, yaitu **RM120.000.000**, meskipun terdapat perbedaan pada beberapa alokasi pengiriman.

Perbedaan tersebut menunjukkan bahwa terdapat alternatif kombinasi alokasi distribusi yang dapat menghasilkan nilai biaya minimum yang sama.

## 🔍 Kesimpulan

Berdasarkan hasil review dan implementasi yang dilakukan, Linear Programming dengan pendekatan Transportation Problem dapat digunakan untuk menyelesaikan permasalahan distribusi produk dengan tujuan meminimalkan biaya transportasi.

Penggunaan NWCM dan VAM membantu memperoleh solusi awal, sedangkan Simplex Method digunakan untuk memperoleh solusi optimal. Implementasi menggunakan Python dan SciPy juga menunjukkan hasil biaya minimum yang konsisten dengan penelitian yang dikaji.

Selain itu, kajian ini memberikan pemahaman mengenai pentingnya formulasi model matematis yang tepat, pemenuhan kendala, serta evaluasi hasil optimasi agar solusi yang diperoleh sesuai dengan permasalahan yang dihadapi.

## 👥 Identitas Kelompok

**Mata Kuliah:** Teknik Optimasi  
**Kelas:** 2023 C  
**Kelompok:** 3  
**Program Studi:** Sains Data  
**Fakultas:** Matematika dan Ilmu Pengetahuan Alam  
**Universitas:** Universitas Negeri Surabaya (UNESA)

### Anggota Kelompok

| No. | Nama | NIM |
|---|---|---|
| 1. | Raden Roro Azahra Tziziliani Foulin | 23031554003 |
| 2. | Fardaniyah Hazhiratul Dzauq | 23031554045 |
| 3. | Novanna Zahrah Zahrani | 23031554141 |
| 4. | Fherenilla Anandianus | 23031554205 |

---

*Dokumentasi ini disusun sebagai bagian dari pemenuhan Ujian Akhir Semester mata kuliah Teknik Optimasi, Kelas 2023 C, Kelompok 3, Program Studi Sains Data, Universitas Negeri Surabaya.*
