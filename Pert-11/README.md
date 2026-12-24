# LAPORAN PRAKTIKUM PEMROGRAMAN BERBASIS OBJEK

| Informasi Praktikan | Keterangan |
| :--- | :--- |
| **Nama** | Qowiyul Amin |
| **NPM** | 4525210135 |
| **Kelas** | A |
| **Mata Kuliah** | Pemrograman Berbasis Objek (PBO) |
| **Pertemuan** | 11 - Collections, Generics, dan Operasi Fungsional |
| **Tanggal** | 12 November 2026 |

---

## 1. Implementasi Java

### 1.1. File: `Repository.java`
**Penjelasan Kode:**
> Penyimpanan generik `Repository<T>`. Fungsi pengambil kunci dikirim lewat constructor, sehingga satu kelas bisa dipakai untuk tipe data apa pun.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Repository.java](screenshot/java_Repository_java.png)

### 1.2. File: `pom-tambahan.xml`
**Penjelasan Kode:**
> Potongan konfigurasi JUnit dan Surefire yang harus disalin ke `pom.xml` agar pengujian bisa dijalankan.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![pom-tambahan.xml](screenshot/pom_tambahan_xml.png)

### 1.3. File: `RepositoryTest.java`
**Penjelasan Kode:**
> Kerangka pengujian JUnit untuk `Repository<T>`: simpan, cari, hapus, dan keamanan koleksi.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![RepositoryTest.java](screenshot/java_RepositoryTest_java.png)

### Output
`Repository.java` berhasil dikompilasi, tetapi belum punya `main` dan method-nya belum diisi.

---

## 2. Implementasi PHP

### 2.1. File: `KoleksiBuku.php`
**Penjelasan Kode:**
> Koleksi buku yang bisa di-`foreach` (`IteratorAggregate`) dan di-`count` (`Countable`), dengan rancangan operasi filter, map, jumlahkan, dan kelompokkan.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![KoleksiBuku.php](screenshot/php_KoleksiBuku_php.png)

### 2.2. File: `KoleksiBukuTest.php`
**Penjelasan Kode:**
> Kerangka pengujian PHPUnit untuk `KoleksiBuku`.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![KoleksiBukuTest.php](screenshot/php_KoleksiBukuTest_php.png)

### Output
`KoleksiBuku.php` lolos pemeriksaan sintaks, tetapi method-nya belum diisi.

---

## 3. Kesimpulan
> Berkas pertemuan ini masih berupa kerangka bertanda TODO. Rancangannya memperlihatkan manfaat generics (`Repository<T>`) dan operasi fungsional, namun implementasi serta pengujiannya belum selesai.
