# LAPORAN PRAKTIKUM PEMROGRAMAN BERBASIS OBJEK

| Informasi Praktikan | Keterangan |
| :--- | :--- |
| **Nama** | Qowiyul Amin |
| **NPM** | 4525210135 |
| **Kelas** | A |
| **Mata Kuliah** | Pemrograman Berbasis Objek (PBO) |
| **Pertemuan** | 09 - Package, Namespace, dan Build Tool |
| **Tanggal** | 29 Oktober 2026 |

---

## 1. Implementasi Java

### 1.1. File: `pom.xml`
**Penjelasan Kode:**
> Konfigurasi Maven: identitas proyek, versi Java, dependensi, dan plugin.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![pom.xml](screenshot/java_pom_xml.png)

### 1.2. File: `Anggota.java`
**Penjelasan Kode:**
> Data keanggotaan perpustakaan beserta pengecekan masa berlakunya.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Anggota.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_model_Anggota_java.png)

### 1.3. File: `Buku.java`
**Penjelasan Kode:**
> Kelas buku dengan atribut privat. Objek `Bab` hanya bisa dibuat lewat `tambahBab()`, dan `getBab()` memberi salinan yang tidak bisa diubah sehingga daftar asli aman.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Buku.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_model_Buku_java.png)

### 1.4. File: `Jurusan.java`
**Penjelasan Kode:**
> Menampung mahasiswa yang diciptakan di luar kelas ini. `keluarkan()` hanya menghapus dari daftar, objek mahasiswanya tetap ada.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Jurusan.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_model_Jurusan_java.png)

### 1.5. File: `PerpustakaanService.java`
**Penjelasan Kode:**
> Lapisan layanan yang mengatur koleksi, anggota, peminjaman, dan pengembalian, termasuk batas tiga buku per anggota.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![PerpustakaanService.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_service_PerpustakaanService_java.png)

### 1.6. File: `Format.java`
**Penjelasan Kode:**
> Kelas utilitas di package `util`. Saat ini masih kosong, disiapkan untuk fungsi pemformatan.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Format.java](screenshot/java_src_main_java_id_ac_univpancasila_perpustakaan_util_Format_java.png)

### 1.7. File: `Main.java`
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
**Output Program** *(gambar dibuat dari hasil menjalankan kode saat laporan disusun)*:

![Output Java](screenshot/output_java.png)

> **Catatan:** program Java berhenti dengan `Anggota belum terdaftar` karena `Main.java` memanggil `pinjam()` sebelum anggota didaftarkan. Perbaikannya: tambahkan `perpus.daftarkanAnggota("IT-4554");` sebelum baris `perpus.pinjam(...)`.
> Baris nama dari Datafaker diganti teks penanda saat output ini dibuat.

---

## 2. Implementasi PHP

### 2.1. File: `composer.json`
**Penjelasan Kode:**
> Konfigurasi Composer: nama proyek, versi PHP, dependensi, dan pemetaan autoload.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![composer.json](screenshot/php_composer_json.png)

### 2.2. File: `Anggota.php`
**Penjelasan Kode:**
> Data keanggotaan perpustakaan beserta pengecekan masa berlakunya.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Anggota.php](screenshot/php_src_Model_Anggota_php.png)

### 2.3. File: `Buku.php`
**Penjelasan Kode:**
> Menyimpan identitas, stok, dan daftar bab sebuah buku. Bab dibuat dari dalam buku, jadi pemakai cukup mengirim nomor dan judul.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Buku.php](screenshot/php_src_Model_Buku_php.png)

### 2.4. File: `Jurusan.php`
**Penjelasan Kode:**
> Daftar mahasiswa milik sebuah jurusan. Mengeluarkan mahasiswa tidak memusnahkan objeknya.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Jurusan.php](screenshot/php_src_Model_Jurusan_php.png)

### 2.5. File: `Mahasiswa.php`
**Penjelasan Kode:**
> Objek data kecil berisi NIM dan nama yang bersifat `readonly`.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Mahasiswa.php](screenshot/php_src_Model_Mahasiswa_php.png)

### 2.6. File: `PerpustakaanService.php`
**Penjelasan Kode:**
> Lapisan layanan untuk menambah dan mencari buku serta memproses pinjam dan kembali.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![PerpustakaanService.php](screenshot/php_src_Service_PerpustakaanService_php.png)

### 2.7. File: `main.php`
**Penjelasan Kode:**
> Skrip utama versi PHP yang memuat kelas, membuat objek, lalu mencetak hasil pengujian ke terminal.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![main.php](screenshot/php_main_php.png)

### Output
**Perintah:**
```bash
composer install
php main.php
```
**Output Program** *(gambar dibuat dari hasil menjalankan kode saat laporan disusun)*:

![Output PHP](screenshot/output_php.png)


---

## 3. Kesimpulan
> Kode dipecah menurut tanggung jawabnya (`model`, `service`, `util`). Java memakai package dengan Maven, PHP memakai namespace dengan Composer (PSR-4). Versi PHP berjalan sampai selesai, sedangkan versi Java masih perlu satu baris perbaikan pada `Main.java`.
