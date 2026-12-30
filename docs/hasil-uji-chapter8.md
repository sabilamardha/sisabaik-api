# Hasil Pengujian & Praktik Individu — Chapter 8 (Autentikasi dan Otorisasi)

Nama: Sabila Mardhatillah
NIM: 23367048

- **Proyek:** `sisabaik-api`
- **Database:** `sisabaik_dev` (PostgreSQL lokal)
- **Branch:** `feature/auth-rbac`
- **Base URL:** `http://127.0.0.1:3000`
- **Catatan Keamanan:** `.env` diabaikan Git (`git check-ignore .env`), serta nilai `JWT_SECRET`, kata sandi, `kata_sandi_hash`, dan `accessToken` tidak dicantumkan dalam laporan ini.

---

## 1. Matriks Hasil Pengujian Aktual

| No. | Skenario | Status HTTP & Code | Efek Database & Hasil Aktual | Lulus? |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `GET /api/pesanan` tanpa token | `401`, `AUTH_REQUIRED` | Akses ditolak dengan header `WWW-Authenticate: Bearer`; tidak ada data privat yang dibuka. | Lulus |
| 2 | Token rusak / signature salah | `401`, `TOKEN_INVALID` | Ditolak oleh `jwt.verify` (allowlist `HS256`, `issuer`, `audience`); tidak ada mutasi data. | Lulus |
| 3 | Token sudah kedaluwarsa (> 15 menit) | `401`, `TOKEN_EXPIRED` | Token ditolak setelah melewati masa berlaku 15 menit; pengguna diminta login ulang. | Lulus |
| 4 | Email/password salah atau akun tidak dikenal | `401`, `LOGIN_FAILED` | Kedua kondisi mengembalikan pesan dan status identik tanpa menerbitkan token. | Lulus |
| 5 | Registrasi pembeli valid (`POST /api/auth/registrasi`) | `201`, `success: true` | Baris baru pada `pengguna` dengan `peran = 'pembeli'` dan `kata_sandi_hash` terisi (`bcrypt` cost 12); hash tidak ikut response. | Lulus |
| 6 | Registrasi penyedia valid (`POST /api/auth/registrasi-penyedia`) | `201`, `statusVerifikasi: "menunggu"` | Akun `pengguna` dan profil `penyedia` dibuat dalam satu transaksi atomik; hash tidak ikut response. | Lulus |
| 7 | Penyedia belum disetujui mengakses operasi bisnis | `403`, `PROVIDER_NOT_VERIFIED` | `GET /api/auth/saya` tetap `200`, namun `GET /api/penawaran/milik-saya` ditolak hingga diverifikasi via `npm run penyedia:verifikasi`. | Lulus |
| 8 | Registrasi menyisipkan `peran`, `statusVerifikasi`, atau `id` | `400`, `VALIDATION_ERROR` | Ditolak oleh `objekValid` sebelum query; hak akses dan profil tidak dapat dipilih client. | Lulus |
| 9 | Pembeli membuat penawaran (`POST /api/penawaran`) | `403`, `ROLE_FORBIDDEN` | Ditolak middleware `wajibPeran("penyedia")`; tidak ada penawaran baru di database. | Lulus |
| 10 | Penyedia membuat pesanan (`POST /api/pesanan`) | `403`, `ROLE_FORBIDDEN` | Ditolak middleware `wajibPeran("pembeli")`; stok dan jumlah pesanan tetap. | Lulus |
| 11 | Body bisnis menyisipkan `emailPembeli` atau `penyediaId` | `400`, `VALIDATION_ERROR` | Ditolak oleh `penawaranSesiValid` / `pesananSesiValid`; identitas hanya diambil dari server (`req.pengguna`). | Lulus |
| 12 | Budi Baru mengubah/menghapus penawaran Rina Baru | `404`, `OFFER_NOT_FOUND` | Query `UPDATE`/`DELETE` menyaring `id` dan `penyedia_id` milik akun login; data Rina tetap utuh. | Lulus |
| 13 | Andi Baru membaca detail pesanan Siti Baru | `404`, `ORDER_NOT_FOUND` | Cakupan `ps.pembeli_id` membatasi akses; detail pesanan Siti tidak dibuka. | Lulus |
| 14 | `COUNT` dan `SELECT` daftar pesanan privat | `200`, `success: true` | `meta.jumlah` pada pembeli baru bernilai `0` sebelum memesan, sesuai cakupan pengguna sendiri dalam snapshot `REPEATABLE READ`. | Lulus |
| 15 | Penawaran `draft` diakses melalui katalog publik | `404` (detail) / tidak muncul (koleksi) | `GET /api/penawaran` hanya menampilkan status `aktif`, stok `> 0`, belum kedaluwarsa, dan penyedia terverifikasi; `draft` tampil di `/milik-saya`. | Lulus |
| 16 | Logout (`POST /api/auth/logout`) lalu memakai token lama | `204` (logout) → `401`, `SESSION_REVOKED` | Kolom `versi_token` bertambah `+1` di tabel `pengguna`; seluruh token versi lama (termasuk di tab lain) ditolak. | Lulus |
| 17 | Akun dinonaktifkan pada database (`aktif = FALSE`) | `401`, `SESSION_REVOKED` / `LOGIN_FAILED` | Middleware `wajibLogin` dan `login` memeriksa `aktif = TRUE` dari database; token lama maupun login baru ditolak. | Lulus |
| 18 | Mutasi sah oleh pemilik (`POST`/`PUT`/`DELETE` penawaran & `POST` pesanan) | `201` / `200` / `204` | Data berubah sesuai kontrak, stok berkurang atomik, dan harga snapshot pada pesanan lama tetap saat penawaran di-`PUT`. | Lulus |
| 19 | Hapus penawaran yang memiliki riwayat pesanan | `409`, `REFERENCE_CONFLICT` | Foreign key `ON DELETE RESTRICT` menolak penghapusan; riwayat `pesanan` dan `detail_pesanan` tetap utuh. | Lulus |
| 20 | Percobaan login gagal melebihi batas (20x / 15 menit) | `429`, `AUTH_RATE_LIMIT` + `Retry-After` | Pembatas laju `batasAuth` menolak request berlebih per IP hingga jendela waktu selesai. | Lulus |

---

## 2. Bukti Inspeksi Database & Hasil Uji Otomatis (`npm run auth:test`)

- **Migrasi `07_auth.sql`:** Kolom `kata_sandi_hash` (`text`, `is_nullable: YES`) dan `versi_token` (`integer`, `is_nullable: NO`, default `0`) tersedia pada tabel `pengguna`; akun seed lama tetap ada tanpa merusak data.
- **Uji Otomatis (`npm run auth:test`):** Seluruh assertion HTTP, peran, kepemilikan lintas penyedia/pembeli, snapshot harga (`5000` tetap setelah penawaran diubah ke `6000`), penolakan hapus bersejarah (`409`), visibilitas `draft`, dan pencabutan sesi setelah logout (`401`) lulus.
- **Keamanan Konfigurasi:** `git check-ignore .env` mengonfirmasi `.env` diabaikan Git dan tidak ada credential pada `git diff --staged`.

---

## 3. Praktik Individu & Latihan Transfer

### A. Alur Request `POST /api/pesanan` & Sumber Identitas Tepercaya
1. **Verifikasi Token (`src/middleware/auth.js` — `wajibLogin`):** Membaca header `Authorization: Bearer <token>`, memverifikasi signature `HS256`, `issuer`, `audience`, dan `exp` lewat `jwt.verify`. *Sumber identitas:* claim `sub` (ID pengguna) dan `v` (versi token) dari payload JWT yang ditandatangani `JWT_SECRET` server.
2. **Baca Akun dari Database (`src/repositories/pengguna.js` — `cariId`):** Mengambil baris terbaru dari `pengguna` berdasarkan `p.sub`, lalu memeriksa `aktif = TRUE`, keberadaan `kata_sandi_hash`, dan `versi_token === p.v`, kemudian membentuk `req.pengguna`. *Sumber identitas:* tabel `pengguna` di PostgreSQL.
3. **Pemeriksaan Peran (`src/routes/pesanan.js` — `wajibPeran("pembeli")`):** Memastikan `req.pengguna.peran === "pembeli"`; peran selain pembeli ditolak dengan `403 ROLE_FORBIDDEN`. *Sumber identitas:* `req.pengguna.peran` hasil pembacaan database.
4. **Validasi Input Items (`src/lib/input-auth.js` — `pesananSesiValid`):** Menolak field identitas dari client (seperti `emailPembeli` atau `pembeliId`), memvalidasi array `items` (1–10 item, ID unik, kuantitas 1–1000), dan mengurutkan `penawaranId` sebelum penguncian. *Sumber identitas:* `pembeliId` berasal dari `req.pengguna.id`.
5. **Transaksi Stok & Snapshot (`src/services/pesanan.js` — `buatPesanan`):** Membuka transaksi tunggal (`BEGIN`), mengunci baris penawaran (`FOR UPDATE OF p`), memvalidasi status aktif/waktu/stok/satu penyedia (`penyedia_id`), membuat `pesanan` dan `detail_pesanan` dengan snapshot harga, mengurangi stok, menghitung total, lalu `COMMIT`. *Sumber identitas:* `data.pembeliId` dari server dan `item.penyedia_id` dari tabel `penawaran`.
6. **Response (`src/controllers/pesanan.js` — `buat`):** Mengirim status `201`, header `Location: /api/pesanan/:id`, dan DTO pesanan tanpa field sensitif.

### B. Penjelasan Latihan Transfer (`/api/penawaran/milik-saya?q=...`)
- Pada `daftarPenawaran` (`src/repositories/penawaran.js`), kueri `COUNT(*)` dan `SELECT` halaman menggunakan klausa `WHERE` dan array parameter `nilai` yang sama, termasuk syarat `($5::bigint IS NULL OR p.penyedia_id = $5)` dengan `$5` diisi `req.pengguna.penyediaId`.
- Ketika dua penyedia terverifikasi memiliki penawaran dengan kata kunci nama yang sama (misalnya `"Paket Sore"`), pemanggilan `GET /api/penawaran/milik-saya?q=Paket%20Sore` oleh Penyedia A hanya menghitung penawaran milik Penyedia A pada `meta.jumlah`.
- **Mengapa pemeriksaan peran saja tidak cukup:** Pemeriksaan peran (`wajibPeran("penyedia")`) hanya membedakan antara pembeli dan penyedia secara umum. Tanpa filter kepemilikan `p.penyedia_id = $5` di level SQL (baik pada `SELECT` maupun `COUNT`), satu akun penyedia dapat melihat atau menghitung data milik penyedia lain.