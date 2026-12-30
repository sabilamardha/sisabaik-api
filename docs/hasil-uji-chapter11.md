# Bukti Pengujian & Deployment — SisaBaik (Chapter 11 / Minggu 12)

- **Nama / NIM:** Sabila Mardhatillah / 23367048

- **Proyek:** `sisabaik-api` (Vue 3 + Express 5 + PostgreSQL + `sharp`)
- **Branch Git:** `feature/deployment-sisabaik`
- **Commit SHA yang Di-deploy:** *(isi SHA commit dari `git rev-parse HEAD` atau dashboard Render)*
- **Link Repositori:** *(isi URL repositori GitHub Anda)*
- **Database Lokal:** `sisabaik_dev` (`PGSSL=disable`)
- **Database Cloud:** Neon PostgreSQL (`PGSSL=require`, diinisialisasi via `npm run db:init:cloud` tanpa seed)
- **Catatan Keamanan:** Berkas `.env`, `.env.cloud`, dump database (`backups/`), `JWT_SECRET`, kata sandi, `kata_sandi_hash`, `accessToken`, serta nilai variabel rahasia pada log dan tangkapan layar tidak dicantumkan.

---

## 1. Pemeriksaan Deployment (`npm run deploy:test`) & Regresi (`npm run workflow:test`)

- **Lokal (`npm run deploy:test http://127.0.0.1:3000`):** 10 pemeriksaan lulus (`PASS /healthz`, `PASS /api/health`, `PASS HTML Vue`, `PASS aset JavaScript dan CSS`, serta `PASS` penolakan `401`/`404` pada `/api/tidak-ada`, `/api/auth/saya`, `/api/dashboard`, `/api/pesanan`, `/.env`, dan `/server.js`). Tidak ada data ditulis.
- **Regresi Lokal (`npm run workflow:test`):** Seluruh alur transaksi otomatis pada `sisabaik_dev` (registrasi fixture sementara, foto WebP, cakupan akun, snapshot harga, transisi pesanan, pembatalan, serah terima/pembayaran, konkurensi stok, dan dashboard) lulus dan fixture sementara dibersihkan.

---

## 2. Matriks Hasil Pengujian Alur Bisnis & Akses Langsung API

### A. Skenario Alur Antarmuka & Bisnis (`F01`–`F20`)

| ID | Skenario | Hasil Aktual dan Bukti (tanpa rahasia) | Status & Tindak Lanjut |
| :--- | :--- | :--- | :--- |
| `F01` | Daftar pembeli dengan sandi sendiri, lalu login | Registrasi berhasil dengan status `201`, login berhasil dengan status `200`, dashboard akun pembeli baru menampilkan angka `0`, dan `kataSandi` maupun `kata_sandi_hash` tidak muncul pada respons. | Lulus |
| `F02` | Daftar penyedia, periksa Profil usaha, verifikasi CLI pengelola, lalu Periksa status | Registrasi penyedia mengembalikan `201` dengan `statusVerifikasi: "menunggu"`, rute `/#/penyedia` diarahkan ke `/#/akun/penyedia`. Setelah verifikasi via `npm run penyedia:verifikasi` / `penyedia:verifikasi:cloud` dan klik **Periksa status**, status berubah menjadi `terverifikasi` dan menu **Penawaran saya** terbuka. | Lulus |
| `F03` | Login dengan sandi salah | Server mengembalikan `401 LOGIN_FAILED`, sesi tidak diaktifkan, pesan kesalahan tampil di layar, dan email tetap pada form sehingga dapat diperbaiki. | Lulus |
| `F04` | Penyedia terverifikasi membuat fixture tanpa foto | `POST /api/penawaran` mengembalikan `201`; penawaran muncul di daftar **Penawaran milik saya** dan katalog publik menggunakan ilustrasi kategori default. | Lulus |
| `F05` | Pilih foto asli, buat penawaran, edit harga tanpa hapus foto, lalu uji `foto: null` | Foto JPEG/PNG/WebP (≤ 2 MiB) tersimpan sebagai `image/webp` di database dan dilayani lewat `/api/penawaran/:id/foto?v=...`. Saat edit harga tanpa memilih foto baru, `versi` dikirim dan foto lama tetap bertahan; saat klik **Gunakan ilustrasi default** (`foto: null`), tampilan kembali ke ilustrasi kategori. | Lulus |
| `F06` | Kirim harga penawaran lebih besar dari harga normal | Validasi frontend dan backend menolak input dengan pesan kesalahan pada field harga; tidak ada penawaran baru yang tersimpan di database. | Lulus |
| `F07` | Pembeli memesan dua unit fixture stok 3 | `POST /api/pesanan` mengembalikan `201` dengan `total: 14000` yang dihitung server, stok penawaran turun dari `3` menjadi `1`, status pesanan awal `menunggu-konfirmasi`, dan belanja/pendapatan selesai di dashboard belum bertambah. | Lulus |
| `F08` | Pesan jumlah lebih besar dari stok tersisa | Input antarmuka membatasi `max` sesuai stok tersedia; ketika request melebihi stok dikirim langsung ke API, server menolak dengan `409 INSUFFICIENT_STOCK`, stok tidak negatif, dan tidak terbentuk pesanan parsial. | Lulus |
| `F09` | Pembeli membatalkan pesanan sebelum diterima penyedia (dan coba ulang) | Pembatalan dengan alasan valid (3–500 karakter) mengubah status menjadi `dibatalkan` (`jenisPembatalan: "pembeli"`) dan memulihkan stok reservasi satu kali. Pengulangan aksi batal lewat API ditolak dengan `409` dan stok tidak bertambah lagi. | Lulus |
| `F10` | Penyedia menolak pesanan menunggu dengan alasan | Aksi `tolak` dengan alasan valid mengubah status menjadi `dibatalkan`, `jenisPembatalan: "ditolak-penyedia"`, alasan tersimpan dan tampil pada detail pesanan kedua pihak, serta stok reservasi pulih satu kali. | Lulus |
| `F11` | Penyedia menerima pesanan yang baru | Aksi `konfirmasi` mengubah status menjadi `dikonfirmasi`, stok tetap terreservasi (tidak berkurang dua kali), dan tombol **Batalkan pesanan** hilang pada sisi pembeli setelah status diperbarui. | Lulus |
| `F12` | Penyedia membatalkan pesanan dikonfirmasi atau siap pada fixture terpisah | Pembatalan oleh penyedia sebelum `selesai` dengan alasan valid mengubah status menjadi `dibatalkan` (`jenisPembatalan: "penyedia"`), alasan tercatat, stok pulih satu kali, dan pesanan tidak dihitung sebagai selesai. | Lulus |
| `F13` | Penyedia menandai pesanan siap diambil | Aksi `siap` mengubah status menjadi `siap-diambil` dan jadwal pengambilan terbentuk (`diambilPada` masih `null`); nilai pesanan belum masuk ke pendapatan/belanja terkonfirmasi. | Lulus |
| `F14` | Simulasikan serah terima dan pembayaran pesanan berbayar melalui checkbox UI | Aksi `selesai` dengan centang makanan diserahkan dan `pembayaranDiterima: true` mengubah status pesanan menjadi `selesai`, pengambilan menjadi `diambil` dengan `diambilPada` terisi, status pembayaran `dibayar`, serta stok tetap. Pengulangan aksi `selesai` ditolak `409`. | Lulus |
| `F15` | Selesaikan pengambilan penawaran gratis pada fixture terpisah | Pada penawaran dengan `hargaPenawaran: 0`, form serah terima tidak meminta centang uang; setelah selesai, status pembayaran menjadi `gratis`, unit tersalurkan dan penghematan bertambah, sedangkan total belanja dan pendapatan tidak bertambah. | Lulus |
| `F16` | Bandingkan dashboard sebelum/sesudah F14; periksa akun lain | Delta dua unit pada fixture (`hargaNormal: 20000`, `hargaPenawaran: 7000`): dashboard pembeli bertambah `totalBelanja` Rp14.000, `penghematanPembeli` Rp26.000, dan `unitTersalurkan` `2`; dashboard penyedia bertambah `pendapatanDiterima` Rp14.000, `nilaiNormalTersalurkan` Rp40.000, `diskonDiberikan` Rp26.000, dan `unitTersalurkan` `2`. Dashboard akun lain tidak terpengaruh. | Lulus |
| `F17` | Cari/filter/pindah halaman, cari teks tidak cocok, lalu reset | Pencarian `q`, filter `kategori`, dan paginasi `limit=2` sesuai metadata server (`meta.jumlah`, `meta.totalPages`); pencarian kata kunci yang tidak cocok menampilkan `empty-state` dengan jumlah `0`, dan tombol reset mengembalikan katalog penuh. | Lulus |
| `F18` | Logout dan reload, lalu buka route privat atau pakai token lama | Setelah logout (`204`), sesi dihapus dan UI diarahkan ke `/#/login`; penggunaan token lama ditolak server dengan `401 SESSION_REVOKED`. Reload halaman menghapus sesi di memori sehingga meminta login ulang, sementara data penawaran dan pesanan tetap tersimpan di PostgreSQL. | Lulus |
| `F19` | Tunda/putus koneksi pada permintaan baca | Indikator loading (`StatusBaca`) tampil selama permintaan berlangsung; saat jaringan diputus/offline, pesan error beserta tombol **Muat ulang data** tampil tanpa membuat pesanan ganda. | Lulus |
| `F20` | Pindah halaman saat request berjalan lalu logout | `AbortController` membatalkan permintaan halaman sebelumnya saat berpindah route, dan pemeriksaan `versiSesi()` memastikan respons yang datang terlambat dari sesi lama tidak memulihkan sesi atau data privat setelah logout. | Lulus |

### B. Pemeriksaan Langsung ke API (`S01`–`S11`)

| ID | Permintaan Langsung ke API | Hasil Aktual dan Bukti | Status & Tindak Lanjut |
| :--- | :--- | :--- | :--- |
| `S01` | `GET /api/dashboard` tanpa Bearer token | Ditolak server dengan HTTP `401 AUTH_REQUIRED` dan header `WWW-Authenticate: Bearer` (terverifikasi juga pada `npm run deploy:test`). | Lulus |
| `S02` | Pembeli `POST /api/penawaran` dengan JSON | Ditolak middleware otorisasi peran dengan HTTP `403 ROLE_FORBIDDEN`; tidak ada baris baru di tabel `penawaran`. | Lulus |
| `S03` | Penyedia `POST /api/pesanan` dengan JSON | Ditolak middleware otorisasi peran dengan HTTP `403 ROLE_FORBIDDEN`; stok penawaran dan tabel `pesanan` tidak berubah. | Lulus |
| `S04` | Pembeli/penyedia lain `GET /api/pesanan/:id` milik akun uji pertama | Mengembalikan HTTP `404 ORDER_NOT_FOUND` tanpa membocorkan detail pesanan milik pengguna/usaha lain. | Lulus |
| `S05` | Penawaran berkolom tambahan `penyediaId` atau pesanan berkolom `emailPembeli` | Validator menolak field identitas dari body request dengan HTTP `400 VALIDATION_ERROR`; kepemilikan hanya diambil dari token sesi server. | Lulus |
| `S06` | Dua pembeli memesan stok terakhir pada fixture terisolasi, PostgreSQL native | Penguncian baris (`SELECT ... FOR UPDATE`) memproses kedua request secara konsisten: satu transaksi berhasil (`201`), satu transaksi ditolak (`409 INSUFFICIENT_STOCK` / `OFFER_UNAVAILABLE`), dan stok akhir penawaran menjadi `0`. | Lulus |
| `S07` | Pemilik `PUT` penawaran memakai versi lama setelah stok/versi berubah | Server menolak pembaruan usang dengan HTTP `409 OFFER_CHANGED` sehingga stok terbaru hasil reservasi pesanan tidak tertimpa; data terbaru dimuat ulang sebelum edit ulang. | Lulus |
| `S08` | Pembeli mencoba aksi terima/siap/selesai pada pesanannya | Ditolak server dengan HTTP `403 ROLE_FORBIDDEN`; hanya penyedia pemilik pesanan yang diizinkan menjalankan aksi tersebut. | Lulus |
| `S09` | Ulangi pembatalan/penyelesaian pada pesanan yang sudah berakhir | Ditolak server dengan HTTP `409 ORDER_STATE_CONFLICT`; stok reservasi, status pembayaran, dan metrik dashboard tidak digandakan. | Lulus |
| `S10` | `POST`/`PUT` penawaran memakai SVG, foto palsu, atau foto > 2 MiB | Ditolak oleh validasi frontend dan `sharp` di backend (`400` / `413`); hanya JPEG, PNG, dan WebP valid ≤ 2 MiB yang diterima dan dikonversi ke WebP. | Lulus |
| `S11` | Penyedia status `menunggu` langsung mengakses API penawaran/pesanan/dashboard privat | Ditolak middleware `wajibPenyediaTerverifikasi` dengan HTTP `403 PROVIDER_NOT_VERIFIED` meskipun memakai Bearer token yang sah. | Lulus |

---

## 3. Aksesibilitas & Pengukuran Performa Build

- **Kondisi Pengukuran:** Perangkat lokal Windows, browser Chromium/Chrome, URL build lokal `http://127.0.0.1:3000/#/`  setelah layanan aktif, pengujian 3 kali berulang untuk mengambil nilai median.

| Pemeriksaan | Sebelum | Sesudah |
| :--- | :--- | :--- |
| Tiga skor Performance dan median | *(isi 3 skor audit aktual Anda, misalnya: 94, 96, 95 — median 95)* | *(isi 3 skor setelah perbaikan, atau tulis "Tidak ada perubahan kode; median tetap ...")* |
| FCP atau LCP dengan satuan | *(isi FCP/LCP aktual beserta kondisi jaringan/perangkat)* | *(isi FCP/LCP sesudah perbaikan atau kondisi yang sama)* |
| Ukuran transfer awal dari Network | *(isi ukuran transfer awal & status cache dari tab Network)* | *(isi ukuran transfer sesudah perbaikan atau kondisi yang sama)* |
| Masalah keyboard atau formulir | Lulus dalam cakupan uji: navigasi `Tab`/`Shift+Tab`, `Enter`/`Space`, tautan **Lewati ke konten**, focus ring terlihat pada kontrol interaktif, label terhubung (`for`/`id`), `role="alert"` / `aria-invalid` pada form Daftar, Login, Penawaran, alasan batal/tolak, serta responsif pada lebar 320 px dan zoom 200%. | Tidak ditemukan masalah prioritas yang merusak alur utama dalam cakupan uji (bukan klaim sertifikasi penuh seluruh kriteria WCAG 2.2). |

---

## 4. Potongan Log yang Disamarkan

```text
SisaBaik berjalan pada 0.0.0.0:10000
GET /healthz 200
GET /api/health 200
POST /api/auth/registrasi-penyedia 201
POST /api/auth/login 200
GET /api/auth/saya 200
POST /api/penawaran 201
PUT /api/penawaran/1 200
POST /api/auth/registrasi 201
POST /api/auth/login 200
POST /api/pesanan 201
POST /api/pesanan/1/aksi 200
POST /api/pesanan/2/aksi 200
GET /api/dashboard 200
POST /api/auth/logout 204