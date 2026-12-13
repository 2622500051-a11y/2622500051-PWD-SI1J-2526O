# PWD - Pertemuan 14 (UPDATE II)

## Identitas Pengembangan

- Mata kuliah: Pemrograman Web Dasar
- NIM: 2622500051
- Pertemuan: 14
- Topik: CRUD UPDATE II: Validasi dan Penyimpanan Perubahan Data
- Direktori pengembangan: `pertemuan-14/`
- Baseline: Kode final P13

## Ruang Lingkup P14

P14 melanjutkan P13 dengan menyimpan perubahan data ke tabel `tbl_kontak_2622500051`.

1. Memproses formulir edit dengan metode POST.
2. Memvalidasi primary key dan data masukan di server.
3. Menormalisasi masukan sebelum disimpan.
4. Menyimpan perubahan dengan MySQLi Prepared Statement.
5. Menerapkan PRG dan flash message berbasis session.
6. Mempertahankan nilai masukan saat proses gagal.
7. Menguji UPDATE dan memverifikasi hasilnya lewat READ.
8. Mendokumentasikan pekerjaan dengan Git/GitHub.

CREATE dan READ tetap dipertahankan. DELETE tidak dibahas di P14.

## Catatan Tahapan Pengembangan

**Tahap A - Pendahuluan**

- Posisi P14: lanjutan pemilihan data dan formulir edit dari P13.
- Fokus: validasi dan penyimpanan perubahan data.
- Status: ruang lingkup sudah dipahami.
- Perubahan kode: belum ada.


## B.1 Pemeriksaan Artefak P13

- Direktori sumber: `pertemuan-13/`
- Status aplikasi: Dapat dijalankan
- Tampilan profil dan navigasi: Berfungsi
- Fitur READ: Data berhasil ditampilkan
- Formulir edit: Data record berhasil ditampilkan
- Fitur CREATE: Berhasil

**Catatan hasil pemeriksaan:**
Aplikasi P13 dapat dijalankan melalui localhost. Daftar data kontak tampil, formulir edit terisi sesuai data yang dipilih, dan formulir tambah dapat menyimpan data baru.

**Status pemeriksaan:** Berhasil

**Catatan kendala:**
Tidak ada