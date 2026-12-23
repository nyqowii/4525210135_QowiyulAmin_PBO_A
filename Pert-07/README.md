# LAPORAN PRAKTIKUM PEMROGRAMAN BERBASIS OBJEK

| Informasi Praktikan | Keterangan |
| :--- | :--- |
| **Nama** | Qowiyul Amin |
| **NPM** | 4525210135 |
| **Kelas** | A |
| **Mata Kuliah** | Pemrograman Berbasis Objek (PBO) |
| **Pertemuan** | 07 - Relasi Objek dan UML Class Diagram |
| **Tanggal** | 15 Oktober 2026 |

---

## 1. Implementasi Java

### 1.1. File: `Buku.java`
**Penjelasan Kode:**
> Kelas buku dengan atribut privat. Objek `Bab` hanya bisa dibuat lewat `tambahBab()`, dan `getBab()` memberi salinan yang tidak bisa diubah sehingga daftar asli aman.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Buku.java](screenshot/java_model_Buku_java.png)

### 1.2. File: `Jurusan.java`
**Penjelasan Kode:**
> Menampung mahasiswa yang diciptakan di luar kelas ini. `keluarkan()` hanya menghapus dari daftar, objek mahasiswanya tetap ada.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Jurusan.java](screenshot/java_model_Jurusan_java.png)

### 1.3. File: `PerpustakaanService.java`
**Penjelasan Kode:**
> Lapisan layanan yang mengatur koleksi, anggota, peminjaman, dan pengembalian, termasuk batas tiga buku per anggota.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![PerpustakaanService.java](screenshot/java_service_PerpustakaanService_java.png)

### 1.4. File: `perpustakaan-kerangka.puml`
**Penjelasan Kode:**
> Class diagram PlantUML sistem perpustakaan: kelas `Koleksi` beserta turunannya, anggota, peminjaman, dan notasi komposisi, agregasi, serta asosiasi. Diagram ini rancangan, sehingga kelas seperti `Koleksi`, `Majalah`, dan `Peminjaman` belum ada di kode Java pertemuan 7.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![perpustakaan-kerangka.puml](screenshot/uml_perpustakaan_kerangka_puml.png)

### 1.5. File: `Main.java`
**Penjelasan Kode:**
> Titik masuk program Java. Di sini objek dibuat lalu dipanggil berurutan agar perilaku setiap kelas bisa dilihat di terminal.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![Main.java](screenshot/java_Main_java.png)

### Output
**Perintah:**
```bash
javac -d out Main.java model/*.java service/*.java
java -cp out Main
```
**Output Program** *(gambar dibuat dari hasil menjalankan kode saat laporan disusun)*:

![Output Java](screenshot/output_java.png)


---

## 2. Implementasi PHP

### 2.1. File: `relasi.php`
**Penjelasan Kode:**
> Memuat empat kelas: `Bab`, `Buku`, `Mahasiswa`, dan `Jurusan`. `Buku` membuat `Bab` sendiri (komposisi), sedangkan `Jurusan` hanya menerima `Mahasiswa` yang sudah ada (agregasi).

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![relasi.php](screenshot/php_relasi_php.png)

### 2.2. File: `main.php`
**Penjelasan Kode:**
> Skrip utama versi PHP yang memuat kelas, membuat objek, lalu mencetak hasil pengujian ke terminal.

**Bukti Eksekusi (Screenshot):**
* **After** *(kode akhir)*:

![main.php](screenshot/php_main_php.png)

### Output
**Perintah:**
```bash
php main.php
```
**Output Program** *(gambar dibuat dari hasil menjalankan kode saat laporan disusun)*:

![Output PHP](screenshot/output_php.png)


---

## 3. Kesimpulan
> Pertemuan ini membedakan dua bentuk kepemilikan antarobjek. Pada komposisi, bab lahir dan hidup di dalam buku. Pada agregasi, mahasiswa berdiri sendiri dan hanya dicatat oleh jurusan. Perbedaan itu terlihat dari siapa yang menjalankan `new`.
