![Poster Analisis Efisiensi Insertion Sort vs Merge Sort](screenshots/poster.png)

# Urutkan Lowongan Kerja berdasarkan Gaji: Insertion Sort (Iteratif) vs Merge Sort (Rekursif)

Tugas Besar Mata Kuliah **Analisis Kompleksitas Algoritma (AKA)** — **Kasus Nomor 66**

Dataset: [LinkedIn Job Postings (2023–2024) — Kaggle](https://www.kaggle.com/datasets/arshkon/linkedin-job-postings)

## 1. Anggota Kelompok (Kelompok 12)

| No | NIM | Nama Lengkap | 
| ----- | ----- | ----- | 
| 1 | 109092500035 | Dimas Naufal Nurfajri | 
| 2 | 109092500006 | Moch. Farhan Alfarizki A. S. | 
| 3 | 109092500018 | Fredlyna Fausta A. W. | 

## 2. Deskripsi Studi Kasus Permasalahan

> **User Story:** *"Sebagai pengguna aplikasi pencari kerja, saya ingin mengurutkan daftar lowongan kerja berdasarkan gaji, sehingga saya bisa menemukan lowongan dengan penawaran gaji terbaik."*

Atribut utama yang diurutkan adalah **`max_salary`**, dengan kolom pendukung **`title`** dan **`company_name`** dari dataset asli **LinkedIn Job Postings 2023–2024** (`postings.csv`, **29.793 baris data valid** setelah *parsing* RFC-4180 dan memfilter nilai `max_salary` kosong/tidak valid).

## 3. Deskripsi Algoritma & Relevansinya

Kedua algoritma diimplementasikan secara manual di `src/script.js` (tanpa fungsi `sort()` bawaan) dan diakses melalui **Strategy Pattern** (`SortStrategy`, `InsertionSort`, `MergeSort`, `SortContext`) agar strategi dapat saling ditukar tanpa mengubah kode pemanggil.

* **Insertion Sort (Iteratif):** Menggeser elemen satu per satu ke posisi yang tepat pada bagian array yang sudah terurut. Sangat relevan untuk data kecil, **hampir terurut** (*best case*), atau pembaruan inkremental (`O(n)`, ruang `O(1)`).

* **Merge Sort (Rekursif):** Menggunakan pendekatan *divide and conquer* (membagi array menjadi dua secara rekursif lalu menggabungkannya kembali secara terurut). Stabil `O(n log n)` pada data acak maupun terurut terbalik berskala besar (ruang tambahan `O(n)`).

## 4. Cara Menjalankan Aplikasi Secara Lokal

1. Unduh dataset `postings.csv` dari [Kaggle — LinkedIn Job Postings](https://www.kaggle.com/datasets/arshkon/linkedin-job-postings).

2. Buka `src/index.html` langsung di browser

3. Impor file `postings.csv`, uji fitur **00. Job Portal** dengan memilih algoritma dan urutan gaji, lalu jalankan **Execute Test** untuk skenario *Best*, *Average*, dan *Worst Case*.

## 5. Screenshot Aplikasi

### Tampilan Import CSV & Job Portal (`max_salary`)
<img src="screenshots/1_app_job_portal.png" width="750" />

Aplikasi berhasil memuat **29.793 baris data valid** dari `postings.csv` asli tanpa peringatan data sementara. Pada contoh di atas, **Insertion Sort (Iteratif)** mengurutkan 200 data lowongan secara *descending* (`$700,000` di posisi teratas) dengan waktu `1.8000 ms` dan `10,369` perbandingan.

### Tabel Raw Data (Skenario Average Case)
<img src="screenshots/2_app_raw_data.png" width="750" />

Tabel menampilkan perbandingan waktu eksekusi (`ms`) dan jumlah perbandingan (*comparisons*) untuk 6 ukuran data (`n = 100, 300, 500, 700, 900, 1000`).

## 6. Grafik Perbandingan Running Time & Jumlah Perbandingan

<table>
  <tr>
    <th>Skenario</th>
    <th>Running Time (ms)</th>
    <th>Jumlah Perbandingan (Comparisons)</th>
  </tr>
  <tr>
    <td><b>Hampir Terurut (Best Case)</b></td>
    <td><img src="screenshots/7_run_time_best.png" width="380" /></td>
    <td><img src="screenshots/8_com_best_case.png" width="380" /></td>
  </tr>
  <tr>
    <td><b>Acak (Average Case)</b></td>
    <td><img src="screenshots/5_run_time_avg.png" width="380" /></td>
    <td><img src="screenshots/6_com_avg_case.png" width="380" /></td>
  </tr>
  <tr>
    <td><b>Terurut Terbalik (Worst Case)</b></td>
    <td><img src="screenshots/3_run_time_worst.png" width="380" /></td>
    <td><img src="screenshots/4_com_worst_case.png" width="380" /></td>
  </tr>
</table>

## 7. Ringkasan Kelas Kompleksitas

| Algoritma | Pendekatan | Best Case | Average Case | Worst Case | Kompleksitas Ruang | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **Insertion Sort** | Iteratif | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | 
| **Merge Sort** | Rekursif | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(n)$ | 

## 8. Hasil Pengujian & Analisis Perbandingan (Empiris vs Teori)

### Data Empiris — Average Case (Acak)

| Ukuran Data (`n`) | Insertion Sort (ms) | Merge Sort (ms) | Perbandingan Insertion | Perbandingan Merge | Rasio (Ins / Mrg) | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| 100 | 0.2000 | 0.1800 | 2,689 | 540 | \~5.0× | 
| 300 | 0.2600 | 0.2600 | 21,679 | 2,104 | \~10.3× | 
| 500 | 0.4800 | 0.1600 | 60,696 | 3,874 | \~15.7× | 
| 700 | 0.9600 | 0.3400 | 114,635 | 5,735 | \~20.0× | 
| 900 | 1.2200 | 0.1600 | 199,101 | 7,715 | \~25.8× | 
| **1.000** | **1.1800** | **0.2400** | **246,916** | **8,731** | **\~28.3×** | 

### Analisis Naratif

* **Best Case (Hampir Terurut):** Jumlah perbandingan Insertion Sort turun drastis (maksimum sumbu Y `46,950` pada grafik `8_com_best_case.png`, sekitar \~36 ribu di `n = 1.000` karena sebagian kecil elemen ditukar secara acak). Pada grafik waktu (`7_run_time_best.png`, maks `0.3380 ms`), Insertion Sort bahkan mampu lebih cepat dari Merge Sort pada ukuran kecil–menengah karena minim pergeseran dan tanpa *overhead* alokasi array bantu.

* **Average Case (Acak):** Pertumbuhan jumlah perbandingan Insertion Sort naik kuadratik ($O(n^2)$) mencapai **`246,916`** di `n = 1.000` — sangat mendekati estimasi teori $n^2/4 = 250.000$. Sebaliknya, Merge Sort hanya membutuhkan **`8,731`** perbandingan (\~28,3× lebih sedikit) sesuai pola $O(n \log n)$.

* **Worst Case (Terurut Terbalik):** Insertion Sort melakukan perbandingan dan pergeseran maksimum (sumbu Y maks `644,393`, sekitar \~495 ribu di `n = 1.000`, mendekati $\frac{n(n-1)}{2} = 499.500$; selisih tipis terjadi karena beberapa nilai `max_salary` kembar). Sementara itu, Merge Sort tetap stabil di $O(n \log n)$ sehingga menjadi selisih performa terbesar (`3_run_time_worst.png`, maks `3.8740 ms`).

* **Catatan Fluktuasi Waktu Empiris:** Pada ukuran data kecil, waktu eksekusi dalam sub-milidetik dipengaruhi *overhead* JIT *engine* dan *garbage collection* browser, sehingga metrik **jumlah perbandingan (*comparisons*)** menjadi bukti deterministik utama kesesuaian kurva teoretis.

## 9. Mini ADR (Architecture Decision Record)

* **Konteks:** Aplikasi *job portal* perlu mengurutkan lowongan kerja berdasarkan `max_salary` pada dua pola penggunaan: pengurutan ulang dataset besar dari nol (*batch import*) dan pembaruan inkremental saat sedikit lowongan baru masuk ke daftar yang sudah terurut.

* **Keputusan:** Membungkus `InsertionSort` (iteratif) dan `MergeSort` (rekursif) dalam satu kontrak antarmuka `SortStrategy` (**Strategy Pattern**) melalui `SortContext`, sehingga kedua algoritma dapat saling ditukar tanpa mengubah kode pemanggil.

* **Kapan Insertion Sort lebih menguntungkan?** Saat ukuran data kecil, data **hampir terurut**, atau saat melakukan **pembaruan inkremental** — kompleksitas waktunya mendekati $O(n)$ dengan ruang memori konstan $O(1)$ tanpa *overhead* rekursi.

* **Kapan Merge Sort lebih menguntungkan?** Saat mengurutkan ulang data besar yang acak maupun terurut terbalik dari nol — menjamin kompleksitas $O(n \log n)$ secara stabil dengan konsekuensi ruang tambahan $O(n)$.

* **Kesimpulan:** Gunakan **Merge Sort** sebagai strategi *default* untuk pengurutan ulang data besar dari nol, dan **Insertion Sort** untuk pembaruan inkremental pada daftar lowongan yang sudah hampir terurut.

## 10. Referensi

1. Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2022). *Introduction to Algorithms* (4th ed.). MIT Press.

2. Arshkon. (2024). *LinkedIn Job Postings (2023–2024)* \[Dataset\]. Kaggle. https://www.kaggle.com/datasets/arshkon/linkedin-job-postings

3. Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1994). *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley. (Strategy Pattern).

4. MDN Web Docs. *Performance: `now()` method*. https://developer.mozilla.org/en-US/docs/Web/API/Performance/now