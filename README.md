# SUMMERPETAL — Implementasi Java OOP + MySQL

**Tahap ini berisi kode inti Java dan koneksi database. Tidak ada Java Swing atau JavaFX di dalam project ini.** Setelah kode OOP dan MySQL berjalan, tampilan akan dibuat pada tahap berikutnya menggunakan JavaFX + Scene Builder di VS Code.

## Teknologi

- Java 17
- Maven
- MySQL 8.x
- JDBC / MySQL Connector/J 9.2.0

## Menjalankan project

1. Ekstrak ZIP dan buka folder `SummerPetal_Java_MySQL_Core` di VS Code.
2. Jalankan MySQL melalui Laragon atau XAMPP.
3. Buka phpMyAdmin, pilih **Import**, lalu import `database/schema.sql`.
4. Buka `src/main/resources/database.properties` dan sesuaikan username/password MySQL.
5. Buka terminal VS Code di folder yang berisi `pom.xml`, lalu jalankan:

```bash
mvn clean compile
mvn exec:java
```

Jika muncul `Koneksi MySQL berhasil`, koneksi sudah benar.

## Membuat akun Admin dan data contoh

Jalankan satu kali setelah database siap:

```bash
mvn exec:java -Dexec.mainClass="com.summerpetal.DemoDataSeeder"
```

Akun awal:

```text
Username: admin
Password: SummerPetal123!
```

Seeder aman dijalankan ulang: akun admin dibuat hanya jika belum ada, dan contoh produk/pelanggan tidak digandakan jika tabel sudah berisi data.

## Isi kode

```text
src/main/java/com/summerpetal/
├── Main.java                 # Memeriksa koneksi MySQL
├── DemoDataSeeder.java       # Membuat admin dan data contoh
├── model/                    # Class sesuai class diagram
├── enums/                    # Status dan metode sesuai class diagram
├── dao/                      # SELECT, INSERT, UPDATE, DELETE melalui JDBC
├── database/                 # DatabaseConnection
├── service/                  # Proses bisnis Admin dan Pembayaran
└── util/                     # Hash password dan generator kode pesanan
```

## Fungsi yang sudah diimplementasikan

- Login Admin dengan verifikasi password hash PBKDF2.
- CRUD pelanggan.
- CRUD kategori.
- CRUD produk.
- Pencatatan pesanan beserta detail produk dalam satu transaksi database.
- Pembuatan kode pesanan otomatis.
- Daftar dan pencarian pesanan.
- Perubahan status dan pembatalan pesanan.
- Pencatatan pembayaran DP/pelunasan.
- Perhitungan total pesanan, total terbayar, dan sisa pembayaran.
- Tanggal pembayaran dicatat otomatis oleh sistem.

## Catatan kesesuaian rancangan

- Class dan enum mengikuti class diagram SummerPetal.
- `Pesanan.detailPembayaran` memakai `List<Pembayaran>`, sesuai kode pada PDF halaman 32; tidak dibuat class `DetailPembayaran`.
- Operasi penyimpanan database dipisahkan ke DAO agar kode model tidak berisi SQL.
- Method use case Admin yang memerlukan database dijalankan melalui `AdminService`.
- Database dibuat dengan 7 tabel: `admin`, `pelanggan`, `kategori`, `produk`, `pesanan`, `detail_pesanan`, dan `pembayaran`.

## Pembagian membaca kode untuk 3 anggota

Pembagian ini untuk memahami kode yang sudah jadi, bukan pekerjaan coding terpisah:

1. **Anggota 1 — Data Master:** `model/Admin.java`, `model/Pelanggan.java`, `model/Produk.java`, `model/Kategori.java`, `dao/AdminDAO.java`, `dao/PelangganDAO.java`, `dao/ProdukDAO.java`, `dao/KategoriDAO.java`.
2. **Anggota 2 — Pesanan:** `model/Pesanan.java`, `model/DetailPesanan.java`, enum pesanan, `dao/PesananDAO.java`, dan bagian pesanan di `service/AdminService.java`.
3. **Anggota 3 — Pembayaran & koneksi:** `model/Pembayaran.java`, enum pembayaran, `dao/PembayaranDAO.java`, `service/PembayaranService.java`, `database/DatabaseConnection.java`, dan `Main.java`.

Semua anggota tetap perlu memahami alur umum: **Model → Service → DAO → MySQL**.

## Tahap selanjutnya

Setelah project ini berhasil dikompilasi dan terkoneksi ke MySQL, lanjutkan pembuatan UI JavaFX berdasarkan sembilan layar high-fidelity SummerPetal. UI belum termasuk dalam ZIP ini.
