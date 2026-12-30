# Bukti Pengujian & Checkpoint REST API — SisaBaik (Chapter 7)

Nama: Sabila Mardhatillah
NIM: 23367048

- **Database:** `sisabaik_dev` (PostgreSQL lokal)
- **Branch:** `feature/rest-postgresql`
- **Base URL:** `http://127.0.0.1:3000`

## 1. Matriks Pengujian Endpoint, Validasi, Transaksi, dan Persistensi

| No. | Skenario | Status HTTP & Code | Efek Database & Hasil Aktual | Lulus? |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Health dan `GET /api/penawaran` | `200`, `success: true` | Koneksi database terhubung (`database: "connected"`); koleksi mengembalikan `data` array dan `meta` paginasi. | Lulus |
| 2 | ID bukan angka (`abc`) atau melebihi batas `BIGINT` | `400`, `VALIDATION_ERROR` | Ditolak di lapisan validasi; tidak ada SQL cast error ke client. | Lulus |
| 3 | ID valid tetapi tidak ada (`9223372036854775807`) | `404`, `OFFER_NOT_FOUND` | Tidak ada perubahan data maupun pembuatan resource baru. | Lulus |
| 4 | `POST /api/penawaran` valid | `201` + header `Location` | Satu baris baru tersimpan di tabel `penawaran`; `id` dan `penyediaId` bertipe string digit. | Lulus |
| 5 | Harga invalid (`hargaPenawaran > hargaNormal`) atau field asing | `400`, `VALIDATION_ERROR` | Ditolak sebelum eksekusi SQL; tidak ada `INSERT` pada tabel `penawaran`. | Lulus |
| 6 | `PUT /api/penawaran/:id` lengkap | `200`, `success: true` | Atribut editable diperbarui; `id`, `penyediaId`, dan `dibuatPada` tetap. | Lulus |
| 7 | `PUT /api/penawaran/:id` tidak lengkap | `400`, `VALIDATION_ERROR` | Ditolak karena tidak mengirim seluruh field wajib; data lama tidak berubah. | Lulus |
| 8 | Pencarian (`q`) dan filter gabungan (`kategori`, `status`, `tersedia`) | `200`, `success: true` | `COUNT` dan `SELECT` berjalan dalam snapshot `REPEATABLE READ` yang sama; hanya baris cocok yang tampil. | Lulus |
| 9 | `page` di luar hasil tetapi valid (`limit=1&page=2` saat `jumlah=1`) | `200`, `data: []` | Array `data` kosong, sedangkan `meta.jumlah` tetap menunjukkan total data yang cocok. | Lulus |
| 10 | `q` menyerupai SQL injection (`' OR 1=1 --`) | `200`, `meta.jumlah: 0` | Diproses sebagai string literal melalui placeholder parameter (`$1`), tidak memanipulasi kueri maupun tabel. | Lulus |
| 11 | `DELETE /api/penawaran/:id` tanpa riwayat pesanan | `204` (body kosong) | Baris terhapus dari `penawaran`; `GET` berikutnya mengembalikan `404`. | Lulus |
| 12 | `DELETE /api/penawaran/:id` dengan riwayat pesanan | `409`, `REFERENCE_CONFLICT` | Ditolak oleh *foreign key* / *referential integrity*; header dan `detail_pesanan` tetap utuh untuk audit. | Lulus |
| 13 | Pesanan lintas penyedia (`MIXED_PROVIDER`) | `409`, `MIXED_PROVIDER` | Transaksi di-`ROLLBACK`; stok penawaran dan jumlah pesanan tidak berubah. | Lulus |
| 14 | Pesanan stok kurang (`INSUFFICIENT_STOCK`) | `409`, `INSUFFICIENT_STOCK` | Transaksi di-`ROLLBACK`; seluruh perubahan dibatalkan dan stok tetap. | Lulus |
| 15 | `POST /api/pesanan` valid | `201` + header `Location` | Header `pesanan` dan `detail_pesanan` tersimpan atomik, `total` dan `nilaiStokTerselamatkan` terhitung, stok berkurang (dan status menjadi `habis` jika stok `0`). | Lulus |
| 16 | Perubahan harga penawaran setelah pesanan dibuat | `200`, `success: true` | `hargaSatuan` dan `subtotal` pada detail pesanan lama tetap memakai nilai snapshot saat transaksi. | Lulus |
| 17 | JSON rusak / `Content-Type` salah / payload > 20 KB | `400` / `415` / `413` | Dipetakan ke `INVALID_JSON` (`400`), `JSON_REQUIRED` (`415`), atau `PAYLOAD_TOO_LARGE` (`413`) tanpa mutasi data. | Lulus |
| 18 | Restart server (`Ctrl+C` lalu `npm run dev`) | `200` pada `GET /api/pesanan/:id` | Data pesanan dan penawaran tetap tersimpan di PostgreSQL tanpa reset skema atau seed. | Lulus |
| 19 | Konkurensi dua `POST /api/pesanan` pada stok `1` (`uji-konkurensi.js`) | Satu `201`, satu `409` (`INSUFFICIENT_STOCK` / `OFFER_UNAVAILABLE`) | `SELECT ... FOR UPDATE` mengunci baris penawaran; stok akhir `0` dan hanya satu pesanan yang berhasil. | Lulus |

---

## 2. Bukti Efek Database (Before/After, Snapshot, & Persistensi)

- **Stok & Status Sebelum/Sesudah Pesanan (`uji-api.js` & `uji-konkurensi.js`):**
  - Penawaran uji stok `2` (`hargaNormal: 10000`, `hargaPenawaran: 5000`) setelah dipesan `2` unit menghasilkan `total: 10000`, `nilaiStokTerselamatkan: 20000`, `stok: 0`, dan `status: "habis"`.
  - Penawaran uji konkurensi berstok `1` setelah menerima dua `POST` bersamaan menghasilkan satu pesanan (`201`) dan satu penolakan (`409`), dengan stok akhir `0`.
- **Snapshot Harga:** Setelah `PUT` mengubah `hargaNormal` menjadi `20000` dan `hargaPenawaran` menjadi `8000`, `GET /api/pesanan/:id` tetap mengembalikan `hargaSatuan: 5000` dan `total: 10000`.
- **Persistensi & Kebersihan Git:** Setelah restart server, data tetap terbaca dari `sisabaik_dev`; `.env` tidak terlacak Git (`git ls-files .env` kosong) dan `node_modules/` tetap diabaikan.

---

## 3. Refleksi Singkat Error & Perbaikan

- **Error yang ditemukan:** *(Isi dengan salah satu kendala/error aktual yang Anda temui saat praktikum atau pengujian, misalnya `400` / `409` / `ERR_MODULE_NOT_FOUND` / `EADDRINUSE`).*
- **Penyebab:** *(Tuliskan akar penyebab teknisnya berdasarkan log server, status HTTP, atau inspeksi SQL/data).*
- **Perbaikan:** *(Tuliskan langkah perbaikan yang dilakukan pada kode, validasi, query, atau konfigurasi).*
- **Hasil uji ulang:** *(Catat status HTTP, respons, dan kondisi database setelah skenario yang sama diulang).*