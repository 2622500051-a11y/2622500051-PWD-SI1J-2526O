# Pertemuan 12 - CRUD CREATE: Penyimpanan Data dengan MySQLi Prepared Statement

Mata Kuliah : Pemrograman Web Dasar (IS205)
Repositori  : 2622500051-PWD-SI1J-2526O

## Progres Pengerjaan

| Tahap | Bagian Modul | Status |
|---|---|---|
| 1 | B.1 Baseline | Selesai |
| 2 | B.2 Direktori dan lingkungan | Selesai |
| 3 | B.3 Basis data dan tabel kontak | Selesai |
| 4 | D. Session, POST, validasi | Belum dikerjakan |
| 5 | E. INSERT Prepared Statement | Belum dikerjakan |
| 6 | F. PRG, flash message, old input | Belum dikerjakan |

---

## B.1 Kondisi Awal dan Verifikasi Baseline

- Seluruh berkas dan direktori `pertemuan-11` disalin ke `pertemuan-12`.
- Direktori `pertemuan-11` tidak diubah.
- Aplikasi dibuka melalui peramban dan diperiksa:
  - Tampilan profil tampil.
  - Navigasi berfungsi.
  - Formulir Kontak tampil.
  - Data kontak dari tabel kontak tampil (READ dari P11).
- Hasil: baseline P12 berfungsi seperti P11.

Commit: `menyalin artefak pertemuan-11 ke pertemuan-12 sebagai baseline`

## B.2 Direktori dan Lingkungan Pengembangan

- Lingkungan: Laragon (Apache dan MySQL dijalankan dengan Start All).
- Lokasi proyek: `[ISI: path folder pertemuan-12 di komputer Anda]`
- Alamat aplikasi: `[ISI: URL localhost yang Anda buka]`
- Hasil: Apache dan MySQL berjalan, aplikasi P12 dapat diakses, dan kelengkapan berkas sesuai struktur.

Commit: `menyiapkan direktori dan lingkungan pengembangan pertemuan-12`

## B.3 Pemeriksaan Basis Data dan Tabel Kontak

- Pemeriksaan melalui phpMyAdmin.
- Basis data: `[ISI: nama basis data]`
- Tabel: `[ISI: nama tabel]`
- Struktur tabel (9 atribut):

| No. | Atribut | Tipe Data |
|---|---|---|
| 1 | id | int |
| 2 | nama | varchar(50) |
| 3 | email | varchar(255) |
| 4 | semester | tinyint |
| 5 | tanggal | date |
| 6 | jenis_pesan | varchar(20) |
| 7 | minat | varchar(50) |
| 8 | prodi | varchar(2) |
| 9 | pesan | varchar(300) |

- `id` berfungsi sebagai primary key dengan AUTO_INCREMENT.
- Data kontak tampil pada tab Browse.
- Hasil: `[ISI: sesuai / sebutkan jika ada perbedaan]`

Commit: `memeriksa kesiapan basis data dan tabel kontak P12`# pertemuan-12

## D.1 Session
- session_start() ditambahkan di bagian awal index.php, sebelum require_once dan keluaran HTML.
- Halaman tampil normal tanpa error.

## D.2 Pemeriksaan metode POST
- Ditambahkan $errors = [] dan kondisi $_SERVER["REQUEST_METHOD"] === "POST".
- Akses halaman biasa (GET) tidak menjalankan pemrosesan formulir.
- Pengiriman formulir dengan tombol Kirim terkirim sebagai POST.

## D.3 Pengambilan dan normalisasi data formulir
- Data teks diambil dari $_POST dengan ?? null, is_string(), dan trim().
- Pengujian: nama "   Budi   " diproses menjadi "Budi" (spasi di awal/akhir hilang).
- var_dump sementara sudah dihapus dan data-validation dikembalikan ke "contact".

## D.3 Pengambilan dan normalisasi data formulir
- Data teks diambil dari $_POST dengan ?? null, is_string(), dan trim().
- Pengujian: (tulis hasil var_dump Anda, misalnya nama "   Budi   " menjadi "Budi").

## D.4 Validasi sisi peladen

| No | Data | Aturan |
|---|---|---|
| 1 | nama | 3 sampai 50 karakter |
| 2 | email | format valid (filter_var) |
| 3 | semester | bilangan bulat 1 sampai 14 |
| 4 | tanggal | format YYYY-MM-DD dan checkdate() |
| 5 | jenis pesan | pertanyaan atau saran |
| 6 | prodi | SI atau TI |
| 7 | pesan | wajib diisi, maksimal 300 karakter |

- Pengujian: (tulis masukan yang Anda coba dan isi $errors yang muncul).
- var_dump sementara sudah dihapus dan data-validation dikembalikan ke "contact".

## D.5 Pengolahan pilihan checkbox
- Nilai minat[] diterima sebagai larik, diperiksa dengan is_array(), foreach, dan in_array().
- Hanya nilai HTML atau CSS yang diterima, lalu digabung dengan implode().
- Pengujian: (tulis hasil untuk satu topik, dua topik, dan tanpa topik).
- var_dump sementara sudah dihapus dan data-validation dikembalikan ke "contact".

## D.6 Pengujian validasi dan normalisasi
- Validasi JavaScript dinonaktifkan sementara (data-validation="nonaktif") agar data sampai ke PHP.
- Data valid: (tulis hasil $errors).
- Data tidak valid: (tulis masukan dan pesan yang muncul untuk tiap kasus).
- var_dump sementara dihapus dan data-validation dikembalikan ke "contact".

## E. Penyimpanan data dengan MySQLi Prepared Statement
- Kueri INSERT 8 kolom dengan 8 placeholder (id tidak disertakan karena AUTO_INCREMENT).
- Menggunakan mysqli_prepare, mysqli_stmt_bind_param ("ssisssss"), mysqli_stmt_execute, mysqli_stmt_close.
- Pengujian data valid: (tulis hasil, misalnya satu record baru muncul di phpMyAdmin dengan id ...).
- Penanganan kegagalan INSERT: diperiksa pada kode (blok else), tidak dipaksakan dengan merusak tabel.

## F. PRG, Flash Message, dan Old Input
1. Penerapan PRG: setelah POST, header("Location: index.php#contact") mengalihkan ke halaman GET.
2. Session menyimpan flash message (status_validasi dan form_errors) lalu dihapus setelah ditampilkan.
3. Old input disimpan di $_SESSION["old_input"] dan ditampilkan kembali dengan htmlspecialchars().
4. Hasil pengujian: (tulis hasil data valid, F5 tidak kirim ulang, data tidak valid, nilai formulir pulih).