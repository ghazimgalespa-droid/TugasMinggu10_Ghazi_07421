# Minggu 10 – Buku Tamu Kampus

Praktikum Pemrograman Web Dasar (Modul Praktikum PWD Minggu 9–12), Sistem Informasi UDINUS.

**Tema:** Buku Tamu Rani — form berisi nama, email, dan pesan yang dikirim ke `proses.php` dengan metode POST.

## Isi folder

| Berkas | Fungsi |
|---|---|
| `index.php` | Form buku tamu (3 kolom berlabel, `action="proses.php"`, `method="post"`) |
| `style.css` | Tampilan form, fokus keyboard, dan responsif layar sempit |
| `latihan.php` | Latihan variabel, `echo` singkat (`<?= ?>`), dan percabangan `if/else` |
| `proses.php` | Halaman penerima sementara (belum membaca `$_POST`) |
| `cek-lingkungan.php` | Alat bantu: cek versi PHP dan ketersediaan mbstring |

## Cara menjalankan (macOS, tanpa XAMPP)

Memakai server bawaan PHP sebagai pengganti Apache/XAMPP.

```bash
# sekali saja jika PHP belum terpasang
brew install php

# dari dalam folder minggu10
cd minggu10
php -S localhost:8000
```

Buka di browser:

- Form: http://localhost:8000/index.php
- Latihan: http://localhost:8000/latihan.php
- Cek lingkungan: http://localhost:8000/cek-lingkungan.php

Hentikan server dengan `Ctrl + C`. Jangan membuka berkas lewat `file:///`, karena PHP tidak akan dijalankan.

## Hasil uji minggu 10

| ID | Perubahan | Prediksi | Hasil aktual | Status |
|---|---|---|---|---|
| W10-01 | jumlah 1, status aktif | Jumlah pesan: 1; Form siap | Jumlah pesan: 1; Form siap. | Berhasil |
| W10-02 | jumlah diubah jadi 3 | Jumlah pesan: 3; Form siap | Jumlah pesan: 3; Form siap. | Berhasil |
| W10-03 | jumlah 3, status `tutup` | Jumlah pesan: 3; Form ditutup | Jumlah pesan: 3; Form ditutup. | Berhasil |

**Jejak W10-03:** nilai `$status` adalah string `"tutup"`, sehingga `$status === "aktif"` bernilai `false` dan cabang `else` dijalankan (Form ditutup). Angka 3 berasal dari `$jumlah` yang dicetak di paragraf lain, jadi dua hasil itu punya penyebab berbeda.

Setelah percobaan, `latihan.php` dikembalikan ke `$jumlah = 1` dan `$status = "aktif"`.

**Diagnosis ringan (titik koma dihapus):** halaman kosong di browser, dan terminal server menampilkan
`PHP Parse error: syntax error, unexpected variable "$status" ... on line 3`. Titik koma lalu dipulihkan.

### Penerima dan lingkungan

| Uji | Hasil aktual |
|---|---|
| Kirim form (Rani, rani@example.com, Halo kampus) | Menuju `proses.php`, tampil "Halaman penerima sudah terbuka" |
| Tautan "Kembali ke form" | Kembali ke `index.php` |
| `cek-lingkungan.php` | Versi PHP: 8.x, mbstring: tersedia |

`proses.php` belum menampilkan nama Rani karena belum ada kode yang membaca `$_POST`. Itu baru dikerjakan di minggu 11.

## Hasil uji form (minggu 9)

| ID | Tindakan | Harapan | Status |
|---|---|---|---|
| W9-01 | Nama kosong, lainnya valid, Kirim | Browser menahan submit | |
| W9-02 | Email diisi `rani` | Browser menahan karena format email | |
| W9-03 | Klik label Nama, Email, Pesan | Fokus pindah ke kolom yang sesuai | |
| W9-04 | Tab sampai tombol Kirim | Urutan fokus wajar dan terlihat | |
| W9-05 | Lebar viewport ±360 px | Tidak ada gulir horizontal | |

*(Isi kolom Status sesuai hasil yang diamati di browser.)*
