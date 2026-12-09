# Issue: Complaint Pesanan Kurir di Marketplace

## Ringkasan

Saat ini konsumen dapat mengirim complaint dalam waktu satu jam setelah kurir menandai pesanan telah diterima. Complaint tersebut diteruskan ke WhatsApp toko, tetapi transaksi marketplace masih terlihat sebagai proses kurir/selesai dan tidak mempunyai status operasional yang menandakan bahwa toko harus menindaklanjutinya.

Implementasi berikut membuat complaint menjadi status transaksi yang dapat dilihat dan ditangani oleh toko melalui Marketplace Dashboard.

## Struktur repository

| Repository | Peran | Termasuk scope |
| --- | --- | --- |
| `core.loyalty.system` | Backend loyalty dan proxy ke Marketplace Core | Ya |
| `client.loyalty.system` | Frontend customer loyalty | Tidak |
| `cms.loyalty.system` | Frontend manajemen loyalty | Tidak |
| `backend-mediacartz` | Backend marketplace / `MARKETPLACE_CORE` | Ya |
| `frontend-mediacartz-react` | Frontend marketplace untuk `backend-mediacartz` | Ya |

Tidak ada perubahan UI yang diperlukan pada `client.loyalty.system`: tombol/form complaint sudah mengirim request ke Core Loyalty. Tidak ada perubahan pada CMS Loyalty dalam issue ini.

## Tujuan

1. Saat konsumen membuat complaint, status utama transaksi berubah menjadi `complaint`.
2. Toko dapat mengenali complaint pada daftar transaksi retail.
3. Pada `/dashboard/retail/transaksi`, transaksi berstatus `complaint` mempunyai aksi **Complaint Terima** dan **Complaint Tolak**.
4. Keputusan toko tersimpan, dapat diaudit, dan tidak mengubah saldo/refund/poin secara otomatis.

## Kondisi saat ini

Alur yang sudah ada:

1. Client Loyalty memanggil `PUT /member/transaction/complain` di Core Loyalty.
2. Core Loyalty memvalidasi kepemilikan transaksi berdasarkan email member, lalu meneruskan request ke `PUT /transaction/number/:transaction_number/complain` di Marketplace Core.
3. Marketplace Core menjalankan `TransactionService.markRetailCourierComplain`.
4. Implementasi saat ini hanya mengisi `customer_receive_confirmation_status = complained`, waktu complaint, dan catatan complaint. Nilai `transaction_approve_status` tetap `courier_process`; akibatnya daftar operasional tidak mempunyai status complaint yang jelas.

File yang sudah terkait dengan alur tersebut:

- `core.loyalty.system/start/routes/member.js`
- `core.loyalty.system/app/Controllers/Http/TransactionController.js`
- `backend-mediacartz/start/routes/client.js`
- `backend-mediacartz/app/Controllers/Http/TransactionController.js`
- `backend-mediacartz/app/Services/TransactionService.js`
- `frontend-mediacartz-react/src/dashboard/pages/Retail/Transaksi.js`
- `frontend-mediacartz-react/src/dashboard/pages/Retail/modal/modal.detailTransaksi.js`

## Keputusan desain

### Status utama transaksi

Tambahkan nilai approval status baru: `complaint`.

- Identifier yang direkomendasikan: `11` (setelah status yang sudah ada sampai `scheduled = 10`).
- Saat complaint dibuat, isi `transaction_approve_status = 11`.
- Tetap simpan `customer_receive_confirmation_status = complained` sebagai jejak proses konfirmasi penerimaan oleh pelanggan.
- Jangan masukkan transaksi `complaint` ke proses auto-complete pengiriman.

### Keputusan complaint oleh toko

Tambahkan data keputusan complaint yang terpisah dari status utama transaksi:

| Field | Nilai | Kegunaan |
| --- | --- | --- |
| `complaint_resolution_status` | `pending`, `accepted`, `rejected` | Hasil keputusan toko |
| `complaint_resolution_note` | teks/null | Catatan toko ketika menerima/menolak |
| `complaint_resolved_datetime` | datetime/null | Waktu keputusan dibuat |
| `complaint_resolved_by_user_id` | integer/null | Pengguna dashboard yang mengambil keputusan |

Ketika complaint baru dibuat, resolution bernilai `pending`. Tombol **Terima** dan **Tolak** hanya tersedia ketika bernilai `pending`.

Status utama transaksi tetap `complaint` setelah toko menerima atau menolak complaint. Dashboard menampilkan hasil resolusi sebagai badge tambahan, misalnya `Complaint — Diterima` atau `Complaint — Ditolak`. Dengan pola ini, complaint tidak otomatis dianggap selesai sebagai transaksi, tidak otomatis memicu refund, dan tidak salah dipetakan menjadi `approved`, `completed`, atau `rejected` transaksi.

> Tindak lanjut finansial (refund, pengiriman ulang, pembatalan, atau pengembalian poin) berada di luar scope issue ini. Bila diperlukan, buat issue terpisah yang mendefinisikan konsekuensi setiap keputusan complaint.

## Rencana perubahan per repository

### 1. `core.loyalty.system`

Peran Core Loyalty tetap sebagai proxy dan penjaga otorisasi member.

#### File yang dimodifikasi

| File | Perubahan |
| --- | --- |
| `app/Controllers/Http/TransactionController.js` | Pastikan method `complain` meneruskan `complain_note`, menangani respons status `complaint`, dan mengembalikan error Marketplace dalam format API Core yang konsisten. Jangan mengubah status lokal karena Core bukan pemilik data transaksi marketplace. |
| `start/routes/member.js` | Route existing `PUT /member/transaction/complain` tetap digunakan. Tambahkan validator hanya bila validasi catatan complaint belum tersedia. |
| `API_DOCUMENT.md` | Dokumentasikan respons complaint yang kini berisi status `complaint` dan data resolusi complaint. |

#### File opsional yang dibuat

| File | Kapan diperlukan |
| --- | --- |
| `app/Validators/MemberTransactionComplain.js` | Buat jika belum ada validator request khusus. Minimal validasi `transaction_number` dan batas panjang `complain_note`. |

#### Aturan otorisasi

- Member hanya boleh membuat complaint untuk transaksi yang dimilikinya; pertahankan validasi `ProductReviewEligibility.findMemberTransaction`.
- Core hanya meneruskan complaint dalam jendela satu jam yang diputuskan Marketplace Core.
- Core tidak boleh menyediakan endpoint keputusan toko; keputusan tersebut adalah wewenang Marketplace Dashboard/Marketplace Core.

### 2. `backend-mediacartz`

Marketplace Core adalah pemilik status transaksi, data complaint, serta audit keputusan toko.

#### Migration dan model

| File | Perubahan |
| --- | --- |
| **Buat** migration baru di `database/migrations/` | Tambahkan empat kolom resolution complaint pada tabel `transaction`: `complaint_resolution_status`, `complaint_resolution_note`, `complaint_resolved_datetime`, dan `complaint_resolved_by_user_id`. Beri index pada `complaint_resolution_status` bila daftar transaksi akan memfilter complaint. Jangan mengubah migration lama. |
| `app/Models/Transaction.js` | Pastikan kolom baru dapat dibaca/disimpan sesuai pola model yang sudah ada. |
| `app/Helpers/Utility.js` | Tambahkan `{ status_id: 11, status_name: 'complaint' }` pada `getApprovalStatus`. Periksa seluruh pemakaian daftar status agar status baru tidak dianggap tidak valid. |

#### Membuat complaint

| File | Perubahan |
| --- | --- |
| `app/Services/TransactionService.js` | Ubah `markRetailCourierComplain` agar: memvalidasi transaksi memang telah delivered dan masih dalam jendela complaint; mengubah `transaction_approve_status` ke `complaint`; menetapkan `customer_receive_confirmation_status = complained`; menyimpan catatan, waktu, dan resolution awal `pending`; serta menulis riwayat status transaksi/audit dengan helper yang sudah digunakan aplikasi. Operasi harus idempotent: complaint berulang tidak membuat riwayat atau notifikasi ganda. |
| `app/Controllers/Http/TransactionController.js` | Method `putCustomerComplain` mengembalikan transaksi terbaru termasuk status complaint dan metadata resolusi. |
| `start/routes/client.js` | Pertahankan route existing `PUT /transaction/number/:transaction_number/complain`. Pastikan middleware pencarian transaksi dan otorisasi yang berlaku tidak dapat dilewati. |

#### Aksi toko: Terima dan Tolak

Tambahkan endpoint dashboard marketplace, mengikuti pola route dan middleware admin/retail yang sudah dipakai untuk aksi transaksi lain.

Rekomendasi endpoint:

| Method | Endpoint | Fungsi |
| --- | --- | --- |
| `PUT` | `/transaction/:transaction_id/complaint/accept` | Menerima complaint pending |
| `PUT` | `/transaction/:transaction_id/complaint/reject` | Menolak complaint pending |

Kedua endpoint harus:

1. Memastikan pengguna dashboard memiliki akses ke toko pemilik transaksi.
2. Menerima `complaint_resolution_note` (opsional untuk terima, wajib atau sangat dianjurkan untuk tolak sesuai kebijakan produk).
3. Hanya mengizinkan status utama `complaint` dan resolution `pending`.
4. Mengisi metadata keputusan dan menulis audit/history.
5. Menolak request kedua setelah sudah diterima/ditolak dengan respons konflik yang jelas.
6. Tidak otomatis melakukan refund, pembatalan pembayaran, pengembalian stok, atau pengiriman point.

File yang kemungkinan dimodifikasi/dibuat:

| File | Perubahan |
| --- | --- |
| `app/Controllers/Http/TransactionController.js` | Tambahkan handler keputusan complaint atau gunakan controller khusus bila pola project lebih sesuai. |
| `app/Services/TransactionService.js` | Buat method terpusat seperti `resolveRetailCourierComplaint` agar validasi status, locking, audit, dan update konsisten. |
| `start/routes/` (file route dashboard transaksi yang relevan) | Daftarkan endpoint accept/reject beserta middleware auth dan pembatasan akses toko. Jangan letakkan endpoint dashboard pada `start/routes/client.js`. |
| `app/Validators/` | Buat validator request resolusi complaint bila project menggunakan validator untuk route admin. |
| `app/Middleware/` | Gunakan middleware scope toko existing; buat baru hanya bila middleware existing tidak dapat membatasi transaksi ke toko pengguna. |

#### Daftar dan detail transaksi

Pastikan endpoint list/detail yang dipakai dashboard menyertakan:

- `transaction_approve_status_name = complaint`;
- `customer_receive_confirmation_status`;
- seluruh field resolusi complaint;
- catatan complaint pelanggan dan waktu complaint.

Tambahkan filter status `complaint` jika filter approval status dashboard menggunakan whitelist atau enum statis.

### 3. `frontend-mediacartz-react`

#### File yang dimodifikasi

| File | Perubahan |
| --- | --- |
| `src/dashboard/pages/Retail/Transaksi.js` | Tampilkan label/badge `Complaint` di daftar transaksi. Pada kolom aksi, tampilkan tombol **Terima** dan **Tolak** hanya untuk transaksi dengan status `complaint` dan resolution `pending`. Setelah aksi sukses, refresh data tabel. |
| `src/dashboard/pages/Retail/modal/modal.detailTransaksi.js` | Tampilkan panel complaint berisi catatan konsumen, waktu complaint, status resolusi, catatan toko, dan pengguna/waktu pengambil keputusan bila tersedia. |
| File service/API request dashboard yang dipakai halaman transaksi | Tambahkan method untuk endpoint accept dan reject complaint, mengikuti konfigurasi base URL dan token dashboard yang sudah ada. |
| Komponen status/utility dashboard bila ada | Tambahkan mapping warna dan label `complaint`; jangan gunakan label `rejected` untuk complaint yang ditolak toko. |

#### Perilaku UI

1. Klik **Terima** meminta konfirmasi dan opsi catatan toko, kemudian memanggil endpoint accept.
2. Klik **Tolak** meminta konfirmasi dan catatan alasan toko sesuai aturan validator.
3. Selama request berjalan, tombol aksi dinonaktifkan untuk mencegah keputusan ganda.
4. Sesudah berhasil, modal/tabel menampilkan hasil resolusi dan tidak lagi menampilkan tombol aksi.
5. Jika backend menolak aksi karena sudah diproses pengguna lain, tampilkan pesan lalu refresh transaksi.

## Data dan alur target

```text
Konsumen complaint
  -> Client Loyalty: PUT /member/transaction/complain
  -> Core Loyalty: validasi kepemilikan + proxy
  -> Marketplace Core: status transaksi = complaint, resolution = pending, audit tercatat
  -> Marketplace Dashboard: tampilkan Complaint + tombol Terima/Tolak
  -> Marketplace Core: simpan accepted/rejected + catatan + pengguna + waktu
  -> Marketplace Dashboard: refresh dan tampilkan hasil resolusi
```

## Skenario yang harus diuji

Pengimplementasi cukup menyiapkan pengujian sesuai pola repository masing-masing. Minimal verifikasi skenario berikut:

1. Konsumen dapat membuat complaint untuk transaksi kurir yang sudah delivered dan masih berada dalam jendela satu jam.
2. Complaint di luar jendela waktu, transaksi bukan milik member, transaksi belum delivered, dan transaksi yang sudah final ditolak dengan pesan yang tepat.
3. Complaint berhasil mengubah status utama transaksi menjadi `complaint`, mengisi metadata complaint, dan membuat audit/history satu kali.
4. Request complaint ulang tidak menduplikasi history atau mengubah keputusan complaint yang sudah ada.
5. Transaksi `complaint` tidak di-auto-complete oleh worker pengiriman.
6. Pengguna dashboard toko yang berhak melihat transaksi complaint dan dapat menerima/menolak complaint pending.
7. Pengguna dari toko lain tidak dapat melihat atau memutuskan complaint tersebut.
8. Terima/tolak menyimpan hasil, catatan, pengguna, dan waktu; aksi kedua ditolak.
9. Daftar dan detail `/dashboard/retail/transaksi` menampilkan status dan hasil resolusi dengan benar setelah refresh.
10. Tidak ada refund, perubahan saldo, pengembalian stok, atau perubahan point otomatis hanya karena complaint diterima/ditolak.

## Kriteria selesai

- Complaint customer terlihat sebagai status `complaint` pada transaksi Marketplace.
- Toko dapat mengambil satu keputusan Terima atau Tolak dari dashboard retail.
- Keputusan dapat ditelusuri melalui data transaksi/audit.
- Scope toko dan kepemilikan member tetap terproteksi di backend.
- Complaint tidak lagi tersamarkan sebagai `courier_process` dan tidak otomatis diselesaikan oleh worker delivery.
