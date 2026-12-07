# pertemuan-13
 ## B.1 Pemeriksaan Artefak Baseline P12

- Direktori sumber: `pertemuan-12/`
- Status aplikasi: Dapat dijalankan
- Tampilan profil dan navigasi: Berfungsi
- Formulir Kontak: Dapat ditampilkan
- Fitur READ: Data kontak berhasil ditampilkan
- Fitur CREATE: Data kontak baru berhasil disimpan

Catatan hasil pemeriksaan:

Status pemeriksaan: Berhasil
Catatan kendala: Tidak ada

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan

**Lokasi direktori proyek:**
`C:\laragon\www\pwd\2622500051-PWD-SI1J\pertemuan-13\`

**Hasil pemeriksaan struktur direktori:**

- `index.php`: Sesuai
- `fungsi.php`: Tersedia
- `koneksi.php`: Tersedia
- `script.js`: Tersedia
- `style.css`: Tersedia
- `README.md`: Tersedia
- `db_pwd_nim.sql`: Tersedia
- Direktori `img/` dan berkas `foto-profil.jpg`: Tersedia

**Hasil pemeriksaan layanan:**

- Apache: Berjalan
- MySQL: Berjalan

**Alamat aplikasi P13:**
`## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan

**Lokasi direktori proyek:**
``C:\laragon\www\pwd\2622500051-PWD-SI1J\pertemuan-13\`

**Hasil pemeriksaan struktur direktori:**

- `index.php`: Sesuai
- `fungsi.php`: Tersedia
- `koneksi.php`: Tersedia
- `script.js`: Tersedia
- `style.css`: Tersedia
- `README.md`: Tersedia
- `db_pwd_nim.sql`: Tersedia
- Direktori `img/` dan berkas `foto-profil.jpg`: Tersedia

**Hasil pemeriksaan layanan:**

- Apache: Berjalan
- MySQL: Berjalan

**Alamat aplikasi P13:**
`http://localhost/pwd/2622500051-PWD-SI1J-2526O/pertemuan-13/index.php`

**Hasil pengujian aplikasi:**

- Halaman utama: Dapat diakses
- Tampilan profil dan navigasi: Sesuai
- Formulir Kontak: Dapat ditampilkan
- Penyajian data kontak: Data berhasil ditampilkan

**Catatan hasil pemeriksaan:**
Aplikasi P13 dapat diakses melalui localhost dan data kontak dapat ditampilkan.

**Status pemeriksaan:** Berhasil

**Catatan kendala:**
Tidak ada

**Hasil pengujian aplikasi:**

- Halaman utama: Dapat diakses
- Tampilan profil dan navigasi: Sesuai
- Formulir Kontak: Dapat ditampilkan
- Penyajian data kontak: Data berhasil ditampilkan

**Catatan hasil pemeriksaan:**
Aplikasi P13 dapat diakses melalui localhost dan data kontak dapat ditampilkan.

**Status pemeriksaan:** Berhasil

**Catatan kendala:**
Tidak ada
## B.3 Pemeriksaan Basis Data dan Tabel Kontak

- Nama basis data: db_pwd_2622500051
- Nama tabel: tbl_kontak_2622500051
- Atribut primary key: id
- Tipe data id: INT
- AUTO_INCREMENT: Ya
- Jumlah record saat pemeriksaan: 8
- Record yang tersedia untuk pengujian: ID 1 sampai 8

Hasil pemeriksaan:

- Basis data tersedia: Ya
- Tabel kontak tersedia: Ya
- Primary key dan AUTO_INCREMENT sesuai: Ya
- Record kontak tersedia: Ya

Catatan: Tidak ada

## D.3 Pengujian Tautan Edit dan Pengiriman Primary Key

| ID Record | Tautan Edit | Parameter ID pada URL | Hasil |
| --- | --- | --- | --- |
| 1 | Dipilih | `id=1` | Sesuai |
| 8 | Dipilih | `id=8` | Sesuai |

Catatan: Parameter id pada URL sesuai ID record dan tampilan diarahkan ke bagian Kontak melalui `#contact`.
Status pengujian: Berhasil
Catatan kendala: Tidak ada

## E.4 Pengujian Penerimaan dan Validasi Primary Key melalui GET

| Parameter ID | Kondisi yang Diuji | Hasil Aktual |
| --- | --- | --- |
| `1` | Bilangan bulat positif | Lolos validasi |
| `abc` | Bukan bilangan bulat | Ditolak |
| `0` | Di bawah batas minimal 1 | Ditolak |

Catatan: ID valid tidak menghasilkan pesan kesalahan validasi. Nilai `abc` dan `0` menampilkan pesan "ID data tidak valid."
Status pengujian: Berhasil
Catatan kendala: Tidak ada

## F.7 Pengujian Pengambilan Satu Record Menggunakan MySQLi Prepared Statement

### 1. Kueri SELECT
```sql
SELECT * FROM tbl_kontak_2622500051 WHERE id = ?
```

### 2. Fungsi MySQLi yang digunakan
- `mysqli_prepare()`: menyiapkan statement SELECT.
- `mysqli_stmt_bind_param()`: mengikat parameter ID dengan tipe `i` (integer).
- `mysqli_stmt_execute()`: menjalankan statement.
- `mysqli_stmt_get_result()`: mengambil hasil kueri.
- `mysqli_fetch_assoc()`: mengambil satu record berbentuk larik asosiatif.
- `mysqli_free_result()`: melepaskan hasil kueri.
- `mysqli_stmt_close()`: menutup statement.

### 3. Penanganan kondisi
| Kondisi | Pesan aplikasi |
| --- | --- |
| Persiapan statement gagal | Kueri pengambilan data gagal disiapkan. |
| Eksekusi kueri gagal | Kueri pengambilan data gagal dijalankan. |
| Hasil kueri gagal dibaca | Hasil pengambilan data gagal dibaca. |
| Record tidak ditemukan | Data dengan ID tersebut tidak ditemukan. |
| Record ditemukan | Data berhasil ditemukan. |

### 4. Hasil pengujian
| ID yang Diuji | Kondisi Record | Pesan Aktual | Hasil |
| --- | --- | --- | --- |
| 1 | Record tersedia | Data berhasil ditemukan. | Sesuai |
| 122 | Record tidak tersedia | Data dengan ID tersebut tidak ditemukan. | Sesuai |

### 5. Catatan
Aplikasi berhasil mengambil record berdasarkan ID dan menampilkan pesan yang sesuai ketika record tidak ditemukan.
Status pengujian: Berhasil
Catatan kendala: Tidak ada

## G.1 - G.2 Sumber Nilai Formulir dan Data Minat

| Variabel | Fungsi |
| --- | --- |
| `$modeEdit` | Menentukan apakah URL memuat parameter `id` |
| `$recordDitemukan` | Menentukan apakah record berhasil diperoleh melalui SELECT |
| `$nilaiForm` | Sumber nilai awal formulir (`$dataEdit` atau `$oldInput`) |
| `$minatForm` | Larik minat untuk prefill checkbox |

Kode `$oldInput = $_SESSION["old_input"] ?? [];` tetap tersedia. Data teks `HTML, CSS` diubah menjadi larik `["HTML", "CSS"]` memakai `explode()` dan `array_map("trim", ...)`.
Status pemeriksaan: Sesuai
Catatan kendala: Tidak ada

## G.3 - G.4 Prefill Input, Textarea, Radio, Checkbox, dan Select

Input nama, email, semester, tanggal, dan textarea pesan memakai `$nilaiForm` dengan `bersihkan()`. Radio, checkbox, dan select menampilkan pilihan sesuai data record.

| Elemen | Data pada record (ID 7) | Hasil tampilan |
| --- | --- | --- |
| Radio jenis pesan | pertanyaan | Sesuai |
| Checkbox HTML | Dipilih | Sesuai |
| Checkbox CSS | Dipilih | Sesuai |
| Select program studi | TI | Sesuai |

Formulir tambah tetap menggunakan old input dan masih berfungsi.
Status pengujian: Berhasil
Catatan kendala: Tidak ada

## G.5 Pengujian Mode Formulir Tambah dan Edit

### Mode Tambah
- Tombol Kirim: Ditampilkan
- Tombol Batal: Ditampilkan
- Validasi JavaScript: Berfungsi

### Mode Edit
- Data awal formulir: Sesuai
- Tombol Kirim: Tidak ditampilkan
- Tombol Batal: Tidak ditampilkan
- Keterangan penyimpanan perubahan P14: Ditampilkan
- Pengiriman formulir edit: Dicegah

Batas implementasi P13: formulir edit belum memiliki mekanisme penyimpanan perubahan. Operasi UPDATE akan dikembangkan pada P14.
Status pengujian: Berhasil
Catatan kendala: Tidak ada