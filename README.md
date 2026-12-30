Developed by Sabila Mardhatillah (23367048)

# SisaBaik — Platform Penyelamatan Makanan Sisa

SisaBaik adalah platform berbasis web *full-stack* yang menghubungkan usaha penyedia makanan yang memiliki stok berlebih yang masih layak konsumsi dengan konsumen yang membutuhkan. Platform ini bertujuan mengurangi sampah makanan (*food waste*) sekaligus memulihkan nilai ekonomi stok usaha.

---

## Akun Uji Coba

| Peran | Email | Password |
|---|---|---|
| Penyedia | `rina.baru@example.test` | `password123456789` |
| Pembeli | `sabila.new@example.test` | `password123456789` |
| Penyedia | `sabila@gmail.com` | `password123456789` |
| Pembeli | `mardha@gmail.com` | `password123456789` |

Akun ini hanya untuk pengembangan dan **harus dihapus atau diganti** sebelum dipakai sungguhan.

## Pengujian & Deployment — Chapter 11 (Minggu 12)

### Arsitektur Satu Origin & Lingkungan
- **Pengembangan (`npm run dev` di root + `npm --prefix frontend run dev`):** Vite berjalan di `http://127.0.0.1:5173/#/` dengan proxy `/api` ke Express (`http://127.0.0.1:3000`).
- **Build & Jalankan Lokal Satu Origin (`npm run build` lalu `npm run start:local`):** Express menyajikan `frontend/dist` sekaligus `/api` pada `http://127.0.0.1:3000/#/` menggunakan `.env` lokal (`PGSSL=disable`, `TRUST_PROXY_HOPS=0`).
- **Cloud Publik (Render Free + Neon Free):** Express menyajikan `frontend/dist` dan `/api` melalui HTTPS pada origin layanan Render (`HOST=0.0.0.0`, `TRUST_PROXY_HOPS=1`, `NODE_ENV=production`, `PGSSL=require`) terhubung ke database Neon.
- **URL Publik Teruji:** *(isi URL HTTPS layanan Render Anda)*.

### Inisialisasi Cloud & Peninjauan Usaha
- Database Neon baru yang kosong diinisialisasi dari perangkat pengelola menggunakan `.env.cloud` (`CLOUD_CONFIRM_DATABASE` sesuai database tujuan) lewat `npm run db:init:cloud` (menjalankan `11_schema_cloud.sql` dan `12_alur_transaksi.sql` tanpa seed).
- Pengguna mendaftar mandiri lewat halaman **Daftar**; penyedia baru berstatus `menunggu` hingga ditinjau pengelola lewat `npm run penyedia:verifikasi:cloud <email>` dan diperiksa melalui tombol **Periksa status** pada **Profil usaha**.

### Perintah Pengujian & Verifikasi
- `npm run deploy:test http://127.0.0.1:3000` atau `npm run deploy:test https://NAMA-LAYANAN-ANDA.onrender.com`.
- `npm run workflow:test` untuk regresi alur transaksi pada PostgreSQL lokal.
- Dokumentasi hasil uji, performa/aksesibilitas, log tersamar, dan refleksi disimpan pada `docs/minggu12/`.


### Definisi Metrik & Batasan Fitur
- Metrik dashboard dihitung di server per akun (`pembeli_id` / `penyedia_id`) dari seluruh riwayat: belanja/pendapatan dan penghematan/diskon dihitung pada pesanan yang selesai, tercatat diambil (`diambil_pada` terisi), serta berstatus pembayaran `dibayar` atau `gratis`; `penghematanBiayaPenjual` bernilai `null` karena biaya modal/pembuangan tidak dicatat.
- **Batasan:** Sesi token di memori hilang saat refresh, belum ada payment gateway/reset sandi/verifikasi email/idempotency key/realtime, tidak ada dashboard admin publik, `penghematanBiayaPenjual` bernilai `null`, serta layanan gratis Render/Neon memiliki batas idle/sleep dan kuota paket gratis.