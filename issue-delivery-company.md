# Issue — Konfigurasi GoSend per company di marketplace

## Konteks dan tujuan

Saat ini `backend-mediacartz` membaca credential GoSend dari `.env`. Akibatnya request estimasi dan booking dari semua company memakai akun partner yang sama. Tujuan perubahan ini adalah agar setiap company dapat mengaktifkan GoSend dengan akun partner sendiri, sehingga pemakaian dan tagihan GoSend tercatat pada akun company tersebut. Pengelola company mengaturnya melalui aksi **Delivery** di `/dashboard/company` pada `frontend-mediacartz-react`.

**Cakupan implementasi:** `backend-mediacartz` dan `frontend-mediacartz-react`. Dokumen issue ini disimpan di `core.loyalty.system`; implementasi tidak mengubah backend loyalty, frontend loyalty, atau CMS loyalty.

## Temuan codebase dan keputusan desain

- Master metode pengiriman sudah ada pada `ms_delivery`; seeder `database/seeds/MsDeliverySeeder.js` memuat identifier `GOSEND`. Gunakan master ini sebagai daftar pilihan, tanpa membuat master GoSend baru.
- `GOSEND_WEBHOOK_AUTH_HEADER_VALUE` hanya dipakai oleh `GosendWebhookService.js` untuk autentikasi callback. Estimasi dan booking memakai `GOSEND_CLIENT_ID` serta `GOSEND_PASS_KEY` dari `.env` di `TransactionController.js`, `GosendDeliveryMethod.js`, dan `GosendBookingService.js`. **Memindahkan nilai webhook saja tidak memindahkan tagihan.** Ketiga credential tersebut harus melekat pada company dan dipakai pada seluruh panggilan GoSend.
- `GOSEND_WEBHOOK_AUTH_HEADER_NAME`, environment, base URL, timeout, dan batas jarak boleh tetap menjadi pengaturan platform selama nilainya sama untuk semua company. Bila partner memberi environment atau URL berbeda per company, perluas konfigurasi company secara eksplisit sebelum go-live.
- Pola pengelolaan milik company dapat mengacu pada `company_payment_gateway` dan `CompanyPaymentGatewayController.js`, tetapi tabel serta service delivery harus terpisah.
- Sumber company untuk order retail harus ditentukan secara konsisten dari relasi order/toko yang sudah ada. Jangan menerima `company_id` bebas dari browser untuk memilih credential saat estimasi, booking, retry, atau callback.

## Kontrak data yang diusulkan

Tambahkan tabel `company_ms_delivery` (atau nama mengikuti konvensi migrasi proyek) dengan `company_id`, `ms_delivery_id`, `is_active`, `client_id`, `pass_key`, `webhook_auth_header_value`, timestamp, serta unique key `(company_id, ms_delivery_id)`. Credential sensitif harus dienkripsi saat disimpan menggunakan pola credential payment gateway yang telah ada atau mekanisme rahasia setara; jangan tampilkan lagi nilainya dalam API GET, log, maupun error. Respons GET hanya memberi status `configured`, status aktif, dan nilai tersamar yang memang diperlukan UI. Endpoint simpan menerima nilai rahasia baru; nilai kosong pada edit berarti mempertahankan nilai lama, sedangkan penghapusan harus lewat aksi eksplisit.

Untuk webhook, satu secret per company harus dapat dicocokkan secara aman. Simpan fingerprint/HMAC terindeks untuk pencarian kandidat lalu bandingkan secret secara aman; tetapkan unique constraint pada fingerprint agar secret yang sama tidak dipakai dua company. Rotasi secret perlu prosedur yang jelas: secret baru aktif setelah konfigurasi GoSend partner diperbarui; bila perlu masa transisi, desain dukungan dua secret sementara dengan tanggal kedaluwarsa. Jangan mengandalkan payload yang belum diautentikasi sebagai satu-satunya bukti company.

Simpan juga identitas konfigurasi/company yang dipakai saat booking pada data transaksi atau metadata shipping. Ini diperlukan agar callback order lama tetap divalidasi terhadap akun yang benar setelah toko berpindah company atau credential diganti. Jika credential partner yang lama sudah dicabut, callback lama harus ditangani menurut kebijakan rotasi yang terdokumentasi.

## API backend

Di namespace route client yang sudah memakai middleware kepemilikan company, sediakan operasi berikut (nama final boleh mengikuti konvensi proyek):

| Operasi | Fungsi |
| --- | --- |
| `GET /company/:company_id/delivery` | Daftar metode dari `ms_delivery`, status konfigurasi dan aktivasi company, tanpa secret. |
| `PUT /company/:company_id/delivery/GOSEND` | Buat/perbarui credential GoSend dan status aktif; validasi field dan kepemilikan company. |
| `DELETE /company/:company_id/delivery/GOSEND` | Nonaktifkan/hapus konfigurasi sesuai kebijakan data historis; jangan merusak order yang sedang berjalan. |

Gunakan `FindOwnCompanyIds` dan `FindCompany:required,checkCompanies` seperti route payment gateway. Validasi server harus menolak identifier tak didukung, credential belum lengkap saat aktivasi, secret duplikat, dan akses ke company lain. Jika metode lain tampil dalam popup, beri status “belum tersedia untuk konfigurasi” kecuali memang punya implementasi backend yang dapat dipakai. Jangan menjanjikan aktivasi metode yang belum didukung.

Pada `GET /list/ms_delivery` dan alur checkout, pastikan metode GoSend hanya ditawarkan untuk company yang aktif dan lengkap konfigurasinya. Jika endpoint master dipakai untuk konteks lain, buat endpoint ketersediaan delivery per company alih-alih mengubah respons globalnya secara membabi buta. Server tetap wajib memvalidasi lagi saat membuat order, menghitung ongkir, booking otomatis, dan retry manual; jangan mengandalkan filter UI.

## Alur GoSend yang harus berubah

1. **Estimasi ongkir:** tentukan company dari konteks toko/order yang sah, ambil `client_id` dan `pass_key` company aktif, lalu panggil API GoSend. Endpoint `GET /transaction/shipping/gosend/cost` saat ini menerima koordinat tanpa konteks company yang tampak pada dokumentasi; ubah kontraknya agar company dapat ditentukan dan diotorisasi sebelum request provider. Bila tidak ada company atau konfigurasi lengkap, kembalikan error terkontrol tanpa fallback diam-diam ke `.env`.
2. **Pembuatan order dan booking:** `FindShippingCost`/`GosendDeliveryMethod`, `GosendBookingService`, proses post-payment, dan retry manual harus memakai credential company yang sama dengan order. Simpan snapshot identitas konfigurasi yang dipakai ketika booking dibuat. Pastikan berbagai jalur booking tidak membuat akun partner berbeda untuk order yang sama.
3. **Webhook:** route `/webhook/gosend` tetap memakai nama header yang dikonfigurasi platform, tetapi nilainya divalidasi terhadap secret company. Setelah autentikasi, cocokkan identitas company dengan transaksi berdasarkan order number/store order ID. Tolak callback yang secret-nya valid untuk company A tetapi menunjuk order company B. Jangan mencatat header rahasia dalam `gosend_webhook_log`, log umum, atau respons. Pertahankan idempotensi dan mapping status yang sudah ada.
4. **Migrasi:** jangan menyalin credential global ke semua company karena itu tetap menghasilkan satu akun tagihan bersama. Tentukan company yang benar-benar memiliki akun partner, isi credential masing-masing melalui migrasi operasional yang aman, lalu aktifkan GoSend per company. Selama transisi, perusahaan tanpa konfigurasi tidak boleh menggunakan credential platform. Hapus pembacaan `GOSEND_CLIENT_ID`, `GOSEND_PASS_KEY`, dan `GOSEND_WEBHOOK_AUTH_HEADER_VALUE` global setelah alur baru siap; perbarui `.env.example` serta dokumentasi deploy.

## UI `/dashboard/company`

Tambahkan aksi **Delivery** pada menu `More` tiap baris company. Ketika diklik, buka modal yang menampilkan metode delivery tersedia dan status konfigurasi untuk company terpilih. Pada pilihan **GoSend**, tampilkan field `Client ID`, `Pass Key`, dan `WEBHOOK_AUTH_HEADER_VALUE`, status aktif, tombol simpan, serta cara nonaktifkan. Field secret berupa password; pada edit, jangan isi kembali nilai asli. Tampilkan status “sudah dikonfigurasi” dari API. Beri validasi input, loading, pesan sukses/gagal, dan refresh data setelah perubahan. Tampilkan informasi singkat bahwa credential ini harus berasal dari akun GoSend partner milik company serta callback URL platform yang perlu didaftarkan ke partner.

## Perkiraan file implementasi

### `backend-mediacartz`

**Buat:** migrasi tabel `company_ms_delivery`; model relasi company-delivery; service konfigurasi/credential GoSend per company; controller API delivery company; validator input bila mengikuti pola validator proyek. Tambahkan test pada lokasi test yang sesuai.

**Ubah:**

- `start/routes/client.js` dan, bila perlu untuk admin, `start/routes/admin.js`;
- `app/Models/Company.js`, `app/Models/MsDelivery.js` untuk relasi;
- `app/Services/DeliveryMethod/methods/GosendDeliveryMethod.js`;
- `app/Services/DeliveryMethod/GosendBookingService.js`;
- `app/Services/DeliveryMethod/GosendWebhookService.js`;
- `app/Middleware/VerifyGosendWebhookAuth.js`;
- `app/Controllers/Http/TransactionController.js` untuk estimasi dan retry;
- middleware penentuan ongkir/checkout yang memanggil `GosendDeliveryMethod` (telusuri `FindShippingCost` dan `DeliveryMethodService.js`);
- `app/Services/Notification/RetailPostPaymentService.js` dan `app/Services/MarketplaceDeliveryOrderService.js` bila jalurnya perlu meneruskan identitas konfigurasi;
- `app/Controllers/Http/CompanyPaymentGatewayController.js` **hanya sebagai rujukan pola**, bukan tempat menyimpan delivery;
- `.env.example`, `docs/gosend-routes.md`, dan dokumentasi operasional terkait.

Periksa semua pembacaan `GOSEND_CLIENT_ID`, `GOSEND_PASS_KEY`, dan `GOSEND_WEBHOOK_AUTH_HEADER_VALUE` dengan pencarian menyeluruh sebelum selesai; jangan sisakan jalur request provider yang memakai credential global.

### `frontend-mediacartz-react`

**Buat:** `src/dashboard/pages/company/modal/modal.delivery.js` (atau nama sesuai konvensi komponen).

**Ubah:** `src/dashboard/pages/company/index.js` untuk aksi, state, dan modal; `src/dashboard/pages/company/modal/index.js` untuk ekspor; `src/service/api/company/index.js` untuk pemanggilan API. Gunakan `src/dashboard/pages/company/modal/modal.payment_gateway.js` sebagai rujukan pola UI dan penanganan request. Perhatikan kemungkinan variasi kapitalisasi path `Company`/`company` saat bekerja lintas OS; gunakan path yang benar-benar diimpor oleh route.

## Urutan kerja yang disarankan

1. Pastikan relasi transaksi → toko → company serta semua jalur pemanggilan GoSend; tetapkan kontrak API dan model penyimpanan credential.
2. Bangun migrasi, service konfigurasi, serta endpoint dengan otorisasi.
3. Ubah estimasi, booking, retry, dan webhook agar memakai company yang sama; siapkan data identitas booking historis.
4. Buat modal Delivery dan hubungkan dengan API; terapkan filter ketersediaan saat checkout.
5. Migrasikan credential company yang tersedia, perbarui konfigurasi partner/webhook, lalu hapus penggunaan credential global dan perbarui dokumentasi.

## Skenario pengujian dan kriteria selesai

- Company A dan B memiliki credential berbeda: estimasi serta booking masing-masing memakai akun yang benar; company tanpa konfigurasi tidak dapat memilih atau memesan GoSend.
- Secret webhook A hanya menerima callback order A; secret B tidak bisa mengubah order A. Secret salah/kosong/duplikat ditolak tanpa kebocoran nilainya.
- Booking otomatis, retry manual, dan order yang dibuat sebelum rotasi tetap ditangani dengan identitas company yang benar; callback berulang tetap idempotent.
- User company hanya dapat melihat/mengubah konfigurasi company yang berhak diakses. Respons GET dan log tidak mengandung `Pass Key` atau secret webhook.
- Modal Delivery membuka company yang dipilih, menampilkan status yang benar, menyimpan perubahan, dan menangani error API. Metode yang belum didukung tidak dapat diaktifkan.
- Pengiriman non-GoSend dan payment gateway tidak mengalami regresi.
- Pencarian akhir di codebase memastikan tidak ada lagi panggilan GoSend yang mengambil tiga credential global tersebut dari `.env`.
