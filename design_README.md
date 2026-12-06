# SummerPetal — JavaFX + MySQL

Project ini melanjutkan kode inti OOP dan MySQL SummerPetal dengan **UI JavaFX** berdasarkan 9 file desain revisi yang dikirim. Tampilan dibuat memakai FXML dan CSS agar dapat dibuka serta diedit melalui Gluon Scene Builder. Logo revisi disimpan di `src/main/resources/images/summerpetal-logo.png`.

## 1. Teknologi yang dipakai

- Java 17
- JavaFX 17.0.10
- FXML + CSS
- Gluon Scene Builder 17
- Maven
- MySQL + JDBC
- VS Code + Extension Pack for Java (Microsoft)

Tidak ada Java Swing di project ini.

## 2. Software yang perlu tersedia di Windows

1. **JDK 17** — pastikan `java -version` menampilkan versi 17.
2. **Apache Maven 3.9 atau lebih baru** — pastikan `mvn -version` dapat dijalankan.
3. **Visual Studio Code**.
4. **Extension Pack for Java** dari Microsoft di VS Code. Buka Extensions dengan `Ctrl+Shift+X`, cari `Extension Pack for Java`, lalu Install.
5. **Gluon Scene Builder 17** — sudah dipasang terpisah sebagai aplikasi Windows.
6. **MySQL** — gunakan MySQL dari Laragon yang sudah dipakai pada tahap database. phpMyAdmin hanya untuk mengelola database; aplikasi Java terhubung langsung ke MySQL melalui JDBC.

Maven akan mengunduh dependency JavaFX dan MySQL Connector/J saat pertama kali project dibangun. Pastikan koneksi internet tersedia pada build pertama.

## 3. Buka project yang benar

1. Ekstrak ZIP `SummerPetal_JavaFX_MySQL.zip`.
2. Buka VS Code.
3. Pilih **File → Open Folder...**.
4. Pilih folder hasil ekstrak `SummerPetal_JavaFX_MySQL`.
5. Pastikan folder terpilih adalah folder yang langsung memiliki `pom.xml`, `src`, dan `database`.

Struktur root:

```text
SummerPetal_JavaFX_MySQL/
├── pom.xml
├── database/
├── docs/reference-svg/
└── src/
    └── main/
        ├── java/com/summerpetal/
        └── resources/
            ├── css/
            ├── database.properties
            ├── images/
            └── view/
```

Gunakan folder project baru ini sebagai versi UI. Project ini sudah membawa seluruh source OOP, DAO, Service, dan SQL dari versi inti sebelumnya; jangan mencampur file satu per satu dengan folder project lama.

## 4. Database MySQL

Jika database `summerpetal` yang sudah dibuat pada tahap sebelumnya masih ada, **jangan import ulang schema dan jangan buat database kedua**. Project ini memakai database yang sama.

Jika database belum dibuat:

1. Jalankan MySQL dari Laragon (`Start All`).
2. Buka `http://localhost/phpmyadmin`.
3. Klik **Import**.
4. Pilih `database/schema.sql`.
5. Jalankan Import/Go.

Atur koneksi pada file:

```text
src/main/resources/database.properties
```

Isi default:

```properties
db.url=jdbc:mysql://localhost:3306/summerpetal?useSSL=false&serverTimezone=Asia/Jakarta&allowPublicKeyRetrieval=true&characterEncoding=UTF-8
db.username=root
db.password=
```

Jika MySQL kalian memakai password, isi setelah `db.password=`. Jika pengaturan MySQL kalian sama seperti project sebelumnya, gunakan konfigurasi yang sudah berhasil dipakai.

## 5. Jalankan aplikasi

1. Di VS Code pilih **Terminal → New Terminal**.
2. Pastikan terminal berada di folder yang berisi `pom.xml`.
3. Jalankan:

```powershell
Get-Location
dir
```

Di daftar file harus terlihat `pom.xml`. Jika terminal belum berada di folder project, gunakan `cd` dengan lokasi hasil ekstrak kalian. Contoh:

```powershell
cd "D:\Projects\SummerPetal_JavaFX_MySQL"
```

Sesuaikan alamat contoh di atas dengan lokasi folder project milik kalian.

4. Build project:

```powershell
mvn clean compile
```

5. Jalankan aplikasi desktop:

```powershell
mvn javafx:run
```

Pada build pertama, Maven akan mengunduh dependency JavaFX. Tunggu sampai aplikasi membuka jendela login SummerPetal.

### Perbedaan perintah

- `mvn clean compile` — memeriksa dan mengompilasi kode.
- `mvn exec:java` — menjalankan `com.summerpetal.Main` untuk **tes koneksi MySQL saja**, bukan membuka UI.
- `mvn javafx:run` — menjalankan aplikasi desktop JavaFX.

## 6. Akun Admin

Jika seeder sudah dijalankan pada project sebelumnya dan data Admin ada di database yang sama, gunakan akun tersebut. Untuk membuat akun/data contoh ketika database masih kosong, jalankan dari terminal pada folder `pom.xml`:

```powershell
mvn exec:java '-Dexec.mainClass=com.summerpetal.DemoDataSeeder'
```

Akun contoh yang dibuat seeder:

```text
Username : admin
Password : SummerPetal123!
```

Seeder aman dijalankan ulang untuk data awal karena memeriksa akun Admin dan data contoh yang sudah ada sebelum menambahkan ulang.

## 7. Membuka desain di Scene Builder (drag and drop)

**Jangan pilih template Empty, Desktop Basic, atau Desktop Complex untuk membuat ulang halaman.** File FXML yang sudah disiapkan dapat langsung dibuka.

1. Buka aplikasi **Scene Builder**.
2. Pilih **File → Open**.
3. Arahkan ke folder project `src/main/resources/view/`.
4. Pilih file FXML yang ingin dilihat, misalnya `app-shell.fxml` atau `catat-pesanan.fxml`.
5. Scene Builder akan menampilkan struktur layout yang sudah dibuat. Pilih komponen di Hierarchy atau Canvas, lalu ubah properti melalui Inspector.
6. Untuk menambah/memindahkan komponen, gunakan Library/Palette dan drag komponen ke layout.
7. Simpan dengan `Ctrl+S`.

`app-shell.fxml` menampilkan kerangka aplikasi lengkap dengan logo revisi, header, sidebar, dan halaman Daftar Pesanan sebagai halaman awal. Logo juga digunakan pada halaman Login. File halaman seperti `catat-pesanan.fxml` berisi area konten tengah; header dan sidebar dipakai bersama dari `app-shell.fxml` saat aplikasi dijalankan.

Form modal yang juga dapat diedit melalui Scene Builder:

- `customer-form.fxml` — formulir Tambah/Ubah Pelanggan.
- `product-form.fxml` — formulir Tambah/Ubah Produk, termasuk tombol pilih gambar.
- `category-form.fxml` — formulir Tambah/Ubah Kategori.
- `order-product-form.fxml` — pemilih produk dan jumlah saat membuat pesanan.

**Jangan menghapus atau mengganti `fx:id`, `fx:controller`, dan `onAction` tanpa menyesuaikan Controller Java**, karena properti tersebut menghubungkan elemen tampilan dengan kode fungsional. Untuk memindahkan komponen, gunakan Hierarchy/Canvas dan Inspector. Drag komponen baru dari Library ke container yang sesuai; jangan mengganti root layout tanpa menyesuaikan isi FXML.

## 8. Daftar layar yang tersedia

| Desain | File FXML | Fungsi utama |
|---|---|---|
| 01 Login | `login.fxml` | Autentikasi Admin melalui AdminService dan AdminDAO |
| 02 Daftar Pesanan | `pesanan.fxml` | Tabel pesanan, filter kode/nama/status, pagination, buka detail |
| 03 Catat Pesanan | `catat-pesanan.fxml` | Pilih pelanggan, tanggal/jam, metode pengambilan, detail produk, total |
| 04 Detail Pesanan | `detail-pesanan.fxml` | Informasi pesanan, produk, riwayat pembayaran, ubah status, batalkan |
| 05 Catat Pembayaran | `catat-pembayaran.fxml` | Pilih pesanan, metode, nominal, bukti, tanggal otomatis, status DP/Lunas otomatis |
| 06 Data Pelanggan | `pelanggan.fxml` | Cari, tambah, ubah, hapus pelanggan |
| 07 Daftar Produk | `produk.fxml` | Cari/filter, tambah, ubah, hapus produk dan gambar |
| 08 Kategori Produk | `kategori.fxml` | Cari, tambah, ubah, hapus kategori |
| 09 Dialog & Konfirmasi | `dialogs.fxml` | Preview interaktif dialog ubah status, pembatalan, dan logout |

File `app-shell.fxml` adalah kerangka bersama (header, logo, sidebar, content host), bukan layar tambahan. Dialog konfirmasi yang sebenarnya juga dipanggil dari tombol pada halaman terkait.

## 9. Struktur UI dan alur pemanggilan

```text
FXML
  ↓ onAction
Controller
  ↓
Service
  ↓
DAO
  ↓ JDBC
MySQL
```

- `model/` mempertahankan class domain sesuai class diagram.
- `dao/` menangani query MySQL.
- `service/` mengoordinasikan proses login, pesanan, pelanggan, produk, kategori, dan pembayaran.
- `ui/controller/` menangani event tombol dan menghubungkan layar dengan Service.
- `ui/navigation/` mengatur sesi Admin dan perpindahan halaman.
- `resources/view/` berisi FXML.
- `resources/css/summerpetal.css` mengatur warna dan komponen.
- `resources/images/summerpetal-logo.png` berisi logo revisi.

## 10. Batasan yang perlu diketahui

- Project ini adalah implementasi awal UI dan alur CRUD/ transaksi utama, bukan aplikasi produksi final.
- Kolom gambar produk menyimpan lokasi/URL gambar; file gambar harus tetap dapat diakses dari komputer yang menjalankan aplikasi.
- Pembayaran hanya menerima metode `TRANSFER_BANK` dan `TUNAI`, sesuai enum pada rancangan.
- Status pembayaran dihitung oleh `PembayaranService` berdasarkan akumulasi pembayaran; tanggal pembayaran memakai waktu sistem dan ditampilkan read-only.
- Desain `dialogs.fxml` merupakan halaman preview komponen dialog. Dialog aktual juga tersedia melalui tombol aksi pada halaman Detail Pesanan dan sidebar.
- Lakukan pengujian CRUD pada database lokal sebelum presentasi, terutama untuk kondisi data kosong dan data yang sudah memiliki relasi transaksi.
