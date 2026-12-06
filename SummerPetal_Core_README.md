# SUMMERPETAL — Panduan Menjalankan Project Java + MySQL

Project ini adalah **tahap kode inti OOP dan database**. Belum ada tampilan Swing/JavaFX. Targetnya adalah memastikan class Java, proses bisnis, DAO, dan koneksi MySQL siap sebelum UI dibuat.

## A. Yang harus tersedia di laptop Windows

### 1. Visual Studio Code

Install VS Code jika belum ada: https://code.visualstudio.com/

### 2. JDK 17

Project dikonfigurasi untuk Java 17.

1. Buka https://adoptium.net/temurin/releases/?version=17
2. Pilih **Windows**, **x64**, **JDK**, dan paket **MSI**.
3. Unduh dan jalankan installer.
4. Selesaikan instalasi. Tutup dan buka kembali VS Code setelah instalasi.

Periksa melalui terminal:

```powershell
java -version
```

Pastikan versi yang tampil adalah Java 17. JDK 21 juga kompatibel dengan target kompilasi Java 17, tetapi untuk menyamakan lingkungan kelompok gunakan JDK 17.

### 3. Apache Maven

Maven diperlukan untuk mengunduh MySQL Connector/J dan menjalankan perintah project `mvn`.

1. Buka https://maven.apache.org/download.cgi
2. Unduh **Binary zip archive** Apache Maven (bukan source archive).
3. Ekstrak, misalnya ke `C:\Tools\apache-maven-3.10.2`.
4. Buka Start Windows, cari **Edit the system environment variables**, lalu klik **Environment Variables**.
5. Pada bagian **System variables**, klik **New**:
   - Variable name: `MAVEN_HOME`
   - Variable value: `C:\Tools\apache-maven-3.10.2` (sesuaikan dengan lokasi hasil ekstrak).
6. Pada **System variables**, pilih `Path` → **Edit** → **New**, lalu masukkan:

```text
%MAVEN_HOME%\bin
```

7. Klik OK sampai semua jendela tertutup. Tutup seluruh terminal dan buka kembali VS Code.
8. Periksa:

```powershell
mvn -version
```

Jika muncul `mvn is not recognized`, periksa kembali lokasi `MAVEN_HOME` dan isi `Path`. Jika Maven mengeluhkan `JAVA_HOME`, buat variable `JAVA_HOME` yang menunjuk ke folder instalasi JDK 17, lalu tambahkan `%JAVA_HOME%\bin` ke `Path`.

### 4. MySQL melalui Laragon

Gunakan MySQL dari **Laragon** jika Laragon sudah terpasang. Jangan memasang server MySQL kedua jika MySQL Laragon sudah tersedia.

1. Buka Laragon.
2. Klik **Start All** agar MySQL dan Apache berjalan.
3. Buka browser ke http://localhost/phpmyadmin
4. Pastikan halaman phpMyAdmin terbuka.

Jika Laragon belum terpasang, instal Laragon dengan komponen MySQL dan phpMyAdmin. phpMyAdmin hanya dipakai untuk mengimpor dan melihat tabel; aplikasi Java terhubung langsung ke server MySQL melalui JDBC.

## B. Extension VS Code yang harus dipasang

Pasang **satu extension pack ini**:

1. Buka VS Code.
2. Tekan `Ctrl + Shift + X` untuk membuka Extensions.
3. Cari `Extension Pack for Java`.
4. Pastikan Publisher-nya **Microsoft**.
5. Klik **Install**.
6. Setelah selesai, jika diminta, klik **Reload**.

Extension Pack tersebut memasang dukungan Java, debugging, testing, Maven project, dan pengelolaan project. Tidak perlu memasang extension Java satu per satu.

**Catatan:** extension `Maven for Java` membantu VS Code mengenali project Maven, tetapi tidak menggantikan instalasi Apache Maven di Windows. Perintah `mvn` di terminal tetap membutuhkan Apache Maven dan PATH yang benar.

Tidak perlu memasang extension MySQL. Database dikelola melalui phpMyAdmin pada tahap ini.

## C. Ekstrak dan buka folder project dengan benar

1. Unduh `SummerPetal_Java_MySQL_Core.zip`.
2. Klik kanan ZIP → **Extract All...** → **Extract**.
3. Buka VS Code.
4. Pilih **File → Open Folder...**.
5. Pilih folder hasil ekstrak bernama `SummerPetal_Java_MySQL_Core`.
6. Pastikan folder yang dibuka adalah folder yang langsung berisi `pom.xml`, `src`, dan `database`.

Struktur root yang benar terlihat seperti ini:

```text
SummerPetal_Java_MySQL_Core/
├── pom.xml
├── README.md
├── database/
└── src/
```

Jangan membuka folder `src` saja. Jangan membuka file ZIP tanpa mengekstraknya.

## D. Buka terminal pada folder project

1. Di VS Code, pilih **Terminal → New Terminal**.
2. Terminal PowerShell biasanya otomatis terbuka pada folder project yang sedang dibuka.
3. Jalankan:

```powershell
Get-Location
 dir
```

Pastikan daftar file menampilkan `pom.xml`, `src`, dan `database`.

Jika belum berada di folder project, pindah dengan perintah `cd`. Contoh jika folder hasil ekstrak berada di Downloads:

```powershell
cd "$HOME\Downloads\SummerPetal_Java_MySQL_Core"
```

Jika disimpan di lokasi lain, ganti alamat tersebut dengan lokasi folder yang benar. Cara paling mudah mendapatkan alamatnya: buka folder project di File Explorer, klik address bar, lalu salin alamat folder.

**Semua perintah Maven pada panduan ini harus dijalankan dari folder yang berisi `pom.xml`.**

## E. Buat database MySQL

1. Pastikan Laragon berstatus berjalan dan MySQL aktif.
2. Buka http://localhost/phpmyadmin
3. Klik tab **Import**.
4. Klik **Choose File**.
5. Pilih file `database/schema.sql` dari folder project yang sudah diekstrak.
6. Gulir ke bawah dan klik **Import** atau **Go**.
7. Setelah berhasil, pastikan database bernama `summerpetal` muncul di panel kiri.
8. Buka database `summerpetal`; tabel yang seharusnya terlihat: `admin`, `pelanggan`, `kategori`, `produk`, `pesanan`, `detail_pesanan`, dan `pembayaran`.

File SQL sudah membuat database `summerpetal`; tidak perlu membuat database secara manual terlebih dahulu.

## F. Atur username dan password MySQL

Di VS Code, buka file:

```text
src/main/resources/database.properties
```

Isi default project:

```properties
db.url=jdbc:mysql://localhost:3306/summerpetal?useSSL=false&serverTimezone=Asia/Jakarta&allowPublicKeyRetrieval=true&characterEncoding=UTF-8
db.username=root
db.password=
```

- Jika MySQL Laragon menggunakan username `root` tanpa password, biarkan seperti contoh.
- Jika MySQL kalian memakai password, tulis password setelah `db.password=` tanpa tanda kutip.
- Jika username berbeda, sesuaikan `db.username` juga.
- Jangan mengubah bagian URL jika MySQL berjalan di port default `3306`.

Simpan file dengan `Ctrl + S`.

## G. Compile dan jalankan pemeriksaan koneksi

Pastikan terminal masih berada di folder yang berisi `pom.xml`. Jalankan satu per satu:

**1. Kompilasi seluruh source Java:**

```powershell
mvn clean compile
```

Tunggu hingga muncul:

```text
BUILD SUCCESS
```

**2. Periksa koneksi aplikasi ke MySQL:**

```powershell
mvn exec:java
```

Output yang diharapkan:

```text
SUMMERPETAL - Pemeriksaan koneksi database
Koneksi MySQL berhasil.
Database: summerpetal
Tahap OOP dan DAO siap digunakan.
```

Perintah kedua belum membuka jendela aplikasi karena UI memang belum dibuat. Perintah tersebut hanya memverifikasi bahwa Java dapat terhubung ke database.

## H. Buat akun Admin dan data contoh

Setelah koneksi berhasil, jalankan perintah ini dari folder project:

```powershell
mvn exec:java -Dexec.mainClass="com.summerpetal.DemoDataSeeder"
```

Seeder membuat akun Admin dan data contoh jika belum tersedia.

Akun awal yang dibuat:

```text
Username : admin
Password : SummerPetal123!
```

Akun tersebut disimpan sebagai data Admin di database. Belum ada halaman login visual pada tahap kode inti ini.

## I. Jika muncul error

| Pesan error | Yang harus diperiksa |
|---|---|
| `mvn is not recognized` | Maven belum dipasang atau `%MAVEN_HOME%\bin` belum masuk `Path`. Tutup dan buka kembali VS Code. |
| `java is not recognized` | JDK belum terpasang atau folder `bin` JDK belum masuk `Path`. |
| `The goal you specified requires a project` / `pom.xml` tidak ditemukan | Terminal tidak berada di root project. Jalankan `cd` ke folder yang berisi `pom.xml`. |
| `Unknown database 'summerpetal'` | `database/schema.sql` belum diimpor. Ulangi bagian E. |
| `Access denied for user` | Username/password pada `database.properties` tidak sesuai dengan MySQL. |
| `Communications link failure` | MySQL belum berjalan atau port pada URL tidak sesuai. Pastikan MySQL Laragon aktif. |

## J. Pembagian membaca kode (bukan pembagian implementasi)

Semua kode inti sudah disediakan. Pembagian berikut hanya agar tiga anggota memahami bagian masing-masing:

- **Anggota 1 — Data master:** `model/Admin.java`, `model/Pelanggan.java`, `model/Produk.java`, `model/Kategori.java`, serta DAO terkait.
- **Anggota 2 — Pesanan:** `model/Pesanan.java`, `model/DetailPesanan.java`, enum pesanan, `dao/PesananDAO.java`, dan bagian pesanan pada `service/AdminService.java`.
- **Anggota 3 — Pembayaran dan koneksi:** `model/Pembayaran.java`, enum pembayaran, `dao/PembayaranDAO.java`, `service/PembayaranService.java`, `database/DatabaseConnection.java`, `Main.java`.

Ketiganya perlu memahami alur umum:

```text
Model → Service → DAO → MySQL
```

## K. Batas tahap project ini

Project ini berisi implementasi kode inti OOP dan MySQL. Belum termasuk JavaFX, Scene Builder, Swing, maupun sembilan halaman UI. Setelah tahap ini berhasil dijalankan, tampilan akan dibuat pada tahap terpisah sesuai high-fidelity design SummerPetal.
