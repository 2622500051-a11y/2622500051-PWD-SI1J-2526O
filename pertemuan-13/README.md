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

**Hasil pemeriksaan tautan Edit:**

| ID Record | Tautan Edit | Parameter ID pada URL | Hasil |
| --- | --- | --- | --- |
| 1 | Dipilih | `id=1` | Sesuai |
| 8 | Dipilih | `id=8` | Sesuai |

**Contoh URL yang dihasilkan:**

- Record ID 1: `index.php?id=1#contact`
- Record ID 8: `index.php?id=8#contact`

**Catatan hasil pengujian:**
(tulis hasil Anda: parameter id sesuai ID record dan tampilan diarahkan ke bagian Kontak)

**Status pengujian:** Berhasil

**Catatan kendala:**
Tidak ada