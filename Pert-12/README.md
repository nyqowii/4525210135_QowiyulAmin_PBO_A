# LAPORAN PRAKTIKUM PEMROGRAMAN BERBASIS OBJEK

| Informasi Praktikan | Keterangan |
| :--- | :--- |
| **Nama** | Qowiyul Amin |
| **NPM** | 4525210135 |
| **Kelas** | A |
| **Mata Kuliah** | Pemrograman Berbasis Objek (PBO) |
| **Pertemuan** | 12 - Prinsip SOLID dan Design Pattern Dasar |
| **Tanggal** | 19 November 2026 |

---

## 1. Implementasi Java

### 1.1. File: `pom.xml`
**Penjelasan Kode:**
> Konfigurasi Maven: identitas proyek, versi Java, dependensi, dan plugin.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![pom.xml](screenshot/java_pom_xml.png)

### 1.2. File: `AturanDenda.java`
**Penjelasan Kode:**
> Interface Strategy: setiap aturan denda wajib punya `hitung()` dan `nama()`.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![AturanDenda.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_denda_AturanDenda_java.png)

### 1.3. File: `AturanDendaFactory.java`
**Penjelasan Kode:**
> Factory yang memilih objek aturan denda sesuai jenis anggota dan menolak jenis yang tidak dikenal.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![AturanDendaFactory.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_denda_AturanDendaFactory_java.png)

### 1.4. File: `DendaAlumni.java`
**Penjelasan Kode:**
> Denda alumni Rp750 per hari. Aturan baru ini cukup ditambahkan sebagai kelas tanpa mengubah `LibraryService` (Open-Closed).

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![DendaAlumni.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_denda_DendaAlumni_java.png)

### 1.5. File: `DendaBebas.java`
**Penjelasan Kode:**
> Aturan untuk anggota kehormatan: denda selalu nol.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![DendaBebas.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_denda_DendaBebas_java.png)

### 1.6. File: `DendaDosen.java`
**Penjelasan Kode:**
> Denda dosen Rp500 per hari.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![DendaDosen.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_denda_DendaDosen_java.png)

### 1.7. File: `DendaMahasiswa.java`
**Penjelasan Kode:**
> Denda mahasiswa Rp1.000 per hari; hari negatif dianggap nol.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![DendaMahasiswa.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_denda_DendaMahasiswa_java.png)

### 1.8. File: `AnggotaTidakDitemukanException.java`
**Penjelasan Kode:**
> Dilempar saat ID anggota belum terdaftar.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![AnggotaTidakDitemukanException.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_exception_AnggotaTidakDitemukanException_java.png)

### 1.9. File: `BatasPinjamTerlampauiException.java`
**Penjelasan Kode:**
> Dilempar saat anggota sudah mencapai batas pinjaman.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![BatasPinjamTerlampauiException.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_exception_BatasPinjamTerlampauiException_java.png)

### 1.10. File: `BukuSedangDipinjamException.java`
**Penjelasan Kode:**
> Dilempar saat stok buku tidak tersedia.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![BukuSedangDipinjamException.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_exception_BukuSedangDipinjamException_java.png)

### 1.11. File: `BukuTidakDitemukanException.java`
**Penjelasan Kode:**
> Dilempar saat ISBN tidak ada di koleksi.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![BukuTidakDitemukanException.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_exception_BukuTidakDitemukanException_java.png)

### 1.12. File: `PerpustakaanException.java`
**Penjelasan Kode:**
> Induk dari seluruh exception perpustakaan.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![PerpustakaanException.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_exception_PerpustakaanException_java.png)

### 1.13. File: `Anggota.java`
**Penjelasan Kode:**
> Data keanggotaan perpustakaan beserta pengecekan masa berlakunya.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Anggota.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_model_Anggota_java.png)

### 1.14. File: `Buku.java`
**Penjelasan Kode:**
> Kelas buku dengan atribut privat. Objek `Bab` hanya bisa dibuat lewat `tambahBab()`, dan `getBab()` memberi salinan yang tidak bisa diubah sehingga daftar asli aman.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Buku.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_model_Buku_java.png)

### 1.15. File: `Jurusan.java`
**Penjelasan Kode:**
> Menampung mahasiswa yang diciptakan di luar kelas ini. `keluarkan()` hanya menghapus dari daftar, objek mahasiswanya tetap ada.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Jurusan.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_model_Jurusan_java.png)

### 1.16. File: `BookRepository.java`
**Penjelasan Kode:**
> Interface penyimpanan buku. Layanan bergantung pada kontrak ini, bukan pada cara data disimpan (Dependency Inversion).

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![BookRepository.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_repository_BookRepository_java.png)

### 1.17. File: `InMemoryBookRepository.java`
**Penjelasan Kode:**
> Implementasi `BookRepository` memakai `LinkedHashMap` sehingga urutan buku sesuai urutan dimasukkan.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![InMemoryBookRepository.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_repository_InMemoryBookRepository_java.png)

### 1.18. File: `Repository.java`
**Penjelasan Kode:**
> Penyimpanan generik `Repository<T>`. Fungsi pengambil kunci dikirim lewat constructor, sehingga satu kelas bisa dipakai untuk tipe data apa pun.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Repository.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_repository_Repository_java.png)

### 1.19. File: `LibraryService.java`
**Penjelasan Kode:**
> Inti aturan peminjaman. Repository dan aturan denda disuntikkan lewat constructor; kegagalan dilaporkan dengan exception khusus, dan laporan dibuat dengan Stream.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![LibraryService.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_service_LibraryService_java.png)

### 1.20. File: `LibraryServiceKotor.java`
**Penjelasan Kode:**
> Contoh pembanding yang sengaja ditulis buruk: `if` bersarang dan hanya mengembalikan `false` tanpa alasan.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![LibraryServiceKotor.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_service_LibraryServiceKotor_java.png)

### 1.21. File: `PerpustakaanService.java`
**Penjelasan Kode:**
> Lapisan layanan yang mengatur koleksi, anggota, peminjaman, dan pengembalian, termasuk batas tiga buku per anggota.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![PerpustakaanService.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_service_PerpustakaanService_java.png)

### 1.22. File: `Repository.java`
**Penjelasan Kode:**
> Penyimpanan generik `Repository<T>`. Fungsi pengambil kunci dikirim lewat constructor, sehingga satu kelas bisa dipakai untuk tipe data apa pun.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Repository.java](screenshot/java_src_test_java_id_ac_univpancasila_perpustakaan_repository_Repository_java.png)

### 1.23. File: `RepositoryTest.java`
**Penjelasan Kode:**
> Kerangka pengujian JUnit untuk `Repository<T>`: simpan, cari, hapus, dan keamanan koleksi.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![RepositoryTest.java](screenshot/java_src_test_java_id_ac_univpancasila_perpustakaan_repository_RepositoryTest_java.png)

### 1.24. File: `LibraryServiceTest.java`
**Penjelasan Kode:**
> Pengujian JUnit untuk dependency injection, perhitungan denda, factory, dan repository palsu yang selalu gagal.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![LibraryServiceTest.java](screenshot/java_src_test_java_id_ac_univpancasila_perpustakaan_service_LibraryServiceTest_java.png)

### 1.25. File: `Main.java`
**Penjelasan Kode:**
> Titik masuk program Java. Di sini objek dibuat lalu dipanggil berurutan agar perilaku setiap kelas bisa dilihat di terminal.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Main.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_Main_java.png)

### Output
**Perintah:**
```bash
mvn clean compile exec:java -Dexec.mainClass=id.ac.univpancasila.perpustakaan.Main
```
Masukan yang diberikan: tambah buku, tambah anggota, pinjam, lihat laporan, lalu keluar.

**Output Program** *(gambar dibuat dari hasil menjalankan kode saat laporan disusun)*:

![Output Java](screenshot/output_java.png)


---

## 2. Implementasi PHP

### 2.1. File: `AturanDenda.php`
**Penjelasan Kode:**
> Interface Strategy: setiap aturan denda wajib punya `hitung()` dan `nama()`.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![AturanDenda.php](screenshot/php_src_Denda_AturanDenda_php.png)

### 2.2. File: `AturanDendaFactory.php`
**Penjelasan Kode:**
> Factory yang memilih objek aturan denda sesuai jenis anggota dan menolak jenis yang tidak dikenal.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![AturanDendaFactory.php](screenshot/php_src_Denda_AturanDendaFactory_php.png)

### 2.3. File: `DendaAlumni.php`
**Penjelasan Kode:**
> Denda alumni Rp750 per hari. Aturan baru ini cukup ditambahkan sebagai kelas tanpa mengubah `LibraryService` (Open-Closed).

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![DendaAlumni.php](screenshot/php_src_Denda_DendaAlumni_php.png)

### 2.4. File: `DendaBebas.php`
**Penjelasan Kode:**
> Aturan untuk anggota kehormatan: denda selalu nol.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![DendaBebas.php](screenshot/php_src_Denda_DendaBebas_php.png)

### 2.5. File: `DendaDosen.php`
**Penjelasan Kode:**
> Denda dosen Rp500 per hari.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![DendaDosen.php](screenshot/php_src_Denda_DendaDosen_php.png)

### 2.6. File: `DendaMahasiswa.php`
**Penjelasan Kode:**
> Denda mahasiswa Rp1.000 per hari; hari negatif dianggap nol.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![DendaMahasiswa.php](screenshot/php_src_Denda_DendaMahasiswa_php.png)

### 2.7. File: `AnggotaTidakDitemukanException.php`
**Penjelasan Kode:**
> Dilempar saat ID anggota belum terdaftar.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![AnggotaTidakDitemukanException.php](screenshot/php_src_Exception_AnggotaTidakDitemukanException_php.png)

### 2.8. File: `BatasPinjamTerlampauException.php`
**Penjelasan Kode:**
> Dilempar saat anggota sudah mencapai batas pinjaman.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![BatasPinjamTerlampauException.php](screenshot/php_src_Exception_BatasPinjamTerlampauException_php.png)

### 2.9. File: `BukuSedangDipinjamException.php`
**Penjelasan Kode:**
> Dilempar saat stok buku tidak tersedia.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![BukuSedangDipinjamException.php](screenshot/php_src_Exception_BukuSedangDipinjamException_php.png)

### 2.10. File: `BukuTidakDitemukanException.php`
**Penjelasan Kode:**
> Dilempar saat ISBN tidak ada di koleksi.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![BukuTidakDitemukanException.php](screenshot/php_src_Exception_BukuTidakDitemukanException_php.png)

### 2.11. File: `PerpustakaanException.php`
**Penjelasan Kode:**
> Induk dari seluruh exception perpustakaan.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![PerpustakaanException.php](screenshot/php_src_Exception_PerpustakaanException_php.png)

### 2.12. File: `Anggota.php`
**Penjelasan Kode:**
> Data keanggotaan perpustakaan beserta pengecekan masa berlakunya.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Anggota.php](screenshot/php_src_Model_Anggota_php.png)

### 2.13. File: `Buku.php`
**Penjelasan Kode:**
> Menyimpan identitas, stok, dan daftar bab sebuah buku. Bab dibuat dari dalam buku, jadi pemakai cukup mengirim nomor dan judul.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Buku.php](screenshot/php_src_Model_Buku_php.png)

### 2.14. File: `Jurusan.php`
**Penjelasan Kode:**
> Daftar mahasiswa milik sebuah jurusan. Mengeluarkan mahasiswa tidak memusnahkan objeknya.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Jurusan.php](screenshot/php_src_Model_Jurusan_php.png)

### 2.15. File: `Mahasiswa.php`
**Penjelasan Kode:**
> Objek data kecil berisi NIM dan nama yang bersifat `readonly`.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Mahasiswa.php](screenshot/php_src_Model_Mahasiswa_php.png)

### 2.16. File: `BookRepository.php`
**Penjelasan Kode:**
> Interface penyimpanan buku. Layanan bergantung pada kontrak ini, bukan pada cara data disimpan (Dependency Inversion).

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![BookRepository.php](screenshot/php_src_Repository_BookRepository_php.png)

### 2.17. File: `InMemoryBookRepository.php`
**Penjelasan Kode:**
> Penyimpanan buku di memori memakai array dengan nomor induk sebagai kunci.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![InMemoryBookRepository.php](screenshot/php_src_Repository_InMemoryBookRepository_php.png)

### 2.18. File: `repository.php`
**Penjelasan Kode:**
> Berkas kerangka asli dari modul yang menggabungkan contoh interface, repository, dan strategy. Implementasi yang dipakai sudah dipisah ke berkas masing-masing.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![repository.php](screenshot/php_src_Repository_repository_php.png)

### 2.19. File: `LibraryService.php`
**Penjelasan Kode:**
> Inti aturan peminjaman. Repository dan aturan denda disuntikkan lewat constructor; kegagalan dilaporkan dengan exception khusus, dan laporan dibuat dengan Stream.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![LibraryService.php](screenshot/php_src_Service_LibraryService_php.png)

### 2.20. File: `LibraryServiceTest.php`
**Penjelasan Kode:**
> Pengujian PHPUnit untuk `LibraryService`.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![LibraryServiceTest.php](screenshot/php_src_Test_LibraryServiceTest_php.png)

### 2.21. File: `main.php`
**Penjelasan Kode:**
> Skrip utama versi PHP yang memuat kelas, membuat objek, lalu mencetak hasil pengujian ke terminal.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![main.php](screenshot/php_src_main_php.png)

### Output
Belum bisa dijalankan: folder `php` belum memiliki `composer.json` dan `vendor/autoload.php`. Selain itu nama berkas `BatasPinjamTerlampauException.php` kurang huruf `i` dibanding nama kelasnya, sehingga autoload PSR-4 tidak akan menemukannya.

---

## 3. Kesimpulan
> Penyimpanan dipisah lewat interface `BookRepository`, aturan denda memakai Strategy, dan pembuatan objeknya diserahkan ke Factory. Dengan susunan ini, jenis denda baru atau penyimpanan baru bisa ditambahkan tanpa membongkar layanan. Lembar `REFACTORING-template.md` masih perlu diisi.
