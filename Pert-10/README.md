# LAPORAN PRAKTIKUM PEMROGRAMAN BERBASIS OBJEK

| Informasi Praktikan | Keterangan |
| :--- | :--- |
| **Nama** | Qowiyul Amin |
| **NPM** | 4525210135 |
| **Kelas** | A |
| **Mata Kuliah** | Pemrograman Berbasis Objek (PBO) |
| **Pertemuan** | 10 - Exception Handling |
| **Tanggal** | 5 November 2026 |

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

### Output
Belum ada kode PHP yang bisa dijalankan pada folder ini.

---

## 3. Kesimpulan
> Isi folder ini masih sama dengan hasil pertemuan 9: validasi sudah memakai exception bawaan seperti `IllegalArgumentException` dan `IllegalStateException`, tetapi exception khusus perpustakaan belum dibuat di pertemuan ini. Kelas exception khusus baru tampak pada pertemuan 12.
