# Issue — Sesuaikan core dan frontend customer untuk GoSend per company

## Latar belakang

Implementasi pada `backend-mediacartz` memindahkan credential GoSend ke company. Endpoint marketplace `GET /transaction/shipping/gosend/cost` kini membutuhkan `store_id`; backend memakai ID toko tersebut untuk menentukan company dan credential GoSend yang aktif. Bila company belum memiliki konfigurasi GoSend aktif, estimasi harus gagal secara terkontrol.

Integrasi di `core.loyalty.system` dan `client.loyalty.system` saat ini masih mengirim `origin`, `destination`, dan `paymentType` saja. Akibatnya estimasi jarak/ongkir gagal, quote dapat menolak semua toko kandidat, dan halaman detail produk dapat menampilkan jarak tidak tersedia. Issue ini menghubungkan kontrak tersebut sampai ke layar customer.

## Cakupan

- **Ubah:** `core.loyalty.system` (backend/proxy loyalty) dan `client.loyalty.system` (frontend customer).
- **Periksa kontrak:** `backend-mediacartz`, khusus endpoint estimasi dan daftar metode pengiriman. Jika perlu perubahan di backend untuk menjaga kontrak aman dan respons yang jelas, catat dan implementasikan sebagai bagian integrasi ini.
- Tidak ada pengaturan credential GoSend di kedua repo loyalty. Credential tetap dikelola di company pada `backend-mediacartz`/`frontend-mediacartz-react`.

## Kontrak yang harus diikuti

Request estimasi ke marketplace:

```http
GET /transaction/shipping/gosend/cost?store_id=<id_toko>&origin=<lat,lng>&destination=<lat,lng>&paymentType=<angka>
```

`store_id` harus berasal dari toko yang benar-benar sedang dievaluasi atau dipilih. `company_id` dari browser tidak boleh dipakai untuk memilih credential. Core harus memvalidasi ID toko sebelum meneruskan request. Backend marketplace harus tetap menentukan company dari `store_id`, menolak toko tanpa company/konfigurasi aktif, dan idealnya memeriksa bahwa koordinat `origin` sesuai toko tersebut agar ID toko A tidak dapat dipasangkan dengan koordinat toko B. Pertahankan struktur respons estimasi yang dipakai caller (`data`, `distance_km`, `max_distance_km`, dan error yang dapat dibaca).

## Pekerjaan `core.loyalty.system`

### 1. Pemilihan dan validasi toko saat quote

Di `app/Services/MarketplaceFulfillmentService.js`, ubah `getGoSendDistance(origin, destination, paymentType)` agar menerima `storeId` secara eksplisit dan meneruskannya sebagai `store_id` ke marketplace. Dua pemanggil saat ini sudah memiliki `storeId`:

- `selectStore()`: kirim ID dari **masing-masing** toko kandidat, bukan ID satu toko untuk seluruh kandidat. Estimasi jarak setiap kandidat harus memakai akun partner company pemilik kandidat tersebut.
- `validateSelectedStore()`: kirim ID toko yang sedang divalidasi lagi pada commit, sehingga hasil quote dan pemeriksaan commit memakai company yang sama.

Tolak atau lewati toko dengan ID tidak valid sebelum request upstream. Bedakan respons “GoSend tidak dikonfigurasi untuk company” dari gangguan jaringan provider: toko itu tidak memenuhi syarat pengiriman, bukan kegagalan umum seluruh marketplace. Jangan mengubah kegagalan konfigurasi menjadi jarak `0`, harga `0`, atau fallback ke akun platform. Saat semua kandidat tidak memenuhi syarat, kembalikan pesan checkout yang masuk akal. Pertahankan aturan stok, radius, urutan pemilihan toko, serta validasi ulang sebelum commit.

### 2. Proxy estimasi untuk customer

Di `app/Controllers/Http/ShippingController.js`, baca dan validasi `store_id` dari query pada `gosendCost()`, lalu teruskan bersama koordinat dan `paymentType` ke marketplace. Respons gagal konfigurasi harus diteruskan sebagai error yang dapat ditampilkan frontend; jangan mengubahnya menjadi respons sukses kosong. Pertahankan autentikasi route `GET /member/transaction/shipping/gosend/cost` di `start/routes/member.js`.

Periksa apakah route master `app/Controllers/Http/MasterController.js` (`GET /member/master/delivery`, proxy `list/ms_delivery`) masih menampilkan `GOSEND` untuk company tanpa konfigurasi. Karena master delivery global tidak mengetahui company checkout, jangan menyaringnya secara global tanpa konteks. Penyaringan akhir tetap dilakukan pada toko/company yang dipilih dan validasi server saat quote/commit. Bila tersedia endpoint daftar delivery per company dari marketplace, core boleh memakainya untuk tampilan yang lebih tepat, tetapi jangan mengubah kontrak master secara tidak kompatibel.

### 3. Dokumentasi kontrak

Perbarui bagian checkout/ongkir pada `API_DOCUMENT.md` agar contoh request GoSend menyertakan `store_id`, menjelaskan asal ID toko, serta perilaku saat konfigurasi company belum aktif. Dokumentasikan bahwa `store_id` berbeda untuk tiap kandidat pada quote lintas toko.

## Pekerjaan `client.loyalty.system`

### 1. Halaman Order

Di `src/pages/Order/index.jsx`, tambahkan `store_id` pada request `API.GOSEND_SHIPPING_COST` dari `Store?.store_id` atau sumber toko checkout yang sudah tervalidasi. Data ini telah dipakai menjelang commit (`Store?.store_id || carts[0]?.store_id`), tetapi validasi perlu dilakukan **sebelum** request estimasi. Jika ID toko belum tersedia, kosongkan opsi ongkir GoSend dan tampilkan pesan data toko belum siap; jangan mengirim request tanpa ID atau mengambil ID toko lain dari keranjang tanpa memastikan seluruh item memang berasal dari toko tersebut.

Saat estimasi gagal karena GoSend company belum aktif, sembunyikan/nonaktifkan layanan GoSend yang tidak dapat dihitung dan jelaskan bahwa pengiriman belum tersedia untuk toko tersebut. Jangan menganggap nilai ongkir lama masih berlaku setelah toko, alamat, atau pembayaran berubah. Pertahankan alur pickup dan metode lain.

### 2. Halaman ProductDetail

Di `src/pages/ProductDetail/index.jsx`, data toko hasil `normalizeStoreStocks()` dan `mergeStoreStocks()` saat ini memuat slug/nama/koordinat tetapi tidak menyimpan `store_id`. Bawa `store_id` dari sumber `menu.store`, entri stok toko, maupun fallback store ke objek hasil normalisasi dan gabungan. Jangan menebak ID dari slug atau nama. Jika payload sumber belum berisi `store_id`, telusuri endpoint sumber data produk dan tambahkan ID tersebut di respons core/marketplace yang sesuai, atau lakukan resolusi toko yang sah sebelum estimasi.

Setiap request jarak pada `loadShippingCoverage()` harus mengirim `store_id` milik toko yang sedang diproses dalam `stores.map()`. Untuk toko yang tidak punya ID, tandai jarak sebagai tidak tersedia dan jangan memanggil API. Pastikan penggabungan beberapa entri stok toko yang sama tidak membuang ID atau mencampur ID dua toko yang kebetulan punya nama sama. Status tombol tambah ke keranjang mengikuti hasil estimasi toko terkait saja.

### 3. Lapisan API

`src/utils/api.js` sudah mendefinisikan `GOSEND_SHIPPING_COST` sebagai route core. URL tidak perlu berubah jika proxy tetap sama. Periksa helper request yang menyusun query GET agar `store_id` pada `reqBody` benar-benar dikirim sebagai query parameter; bila perlu ubah helper tersebut tanpa mengubah request endpoint lain.

## Perkiraan file yang diubah atau dibuat

| Repo | File | Tindakan |
| --- | --- | --- |
| `core.loyalty.system` | `app/Services/MarketplaceFulfillmentService.js` | Ubah signature estimasi dan dua pemanggil quote/commit. |
| `core.loyalty.system` | `app/Controllers/Http/ShippingController.js` | Validasi dan teruskan `store_id`, serta error upstream. |
| `core.loyalty.system` | `app/Controllers/Http/MasterController.js` | Periksa saja; ubah bila ada cara aman menampilkan ketersediaan per company. |
| `core.loyalty.system` | `API_DOCUMENT.md` | Perbarui kontrak dan contoh request. |
| `client.loyalty.system` | `src/pages/Order/index.jsx` | Kirim ID toko yang aktif saat estimasi, tangani kondisi belum aktif. |
| `client.loyalty.system` | `src/pages/ProductDetail/index.jsx` | Pertahankan ID toko saat normalisasi dan kirim per request toko. |
| `client.loyalty.system` | `src/utils/api.js` dan helper pemanggilan `Api` | Periksa perilaku GET/query; ubah hanya bila diperlukan. |
| `backend-mediacartz` | `app/Controllers/Http/TransactionController.js`, `app/Validators/ShippingCostGosend.js` | Periksa validasi ID toko, kecocokan `origin` dengan toko, dan bentuk error; perbaiki bila belum memadai. |

Tambahkan file test pada lokasi test masing-masing repo bila diperlukan untuk membuktikan skenario di bawah. Tidak perlu membuat abstraksi baru bila perubahan lokal pada file yang ada sudah cukup.

## Urutan implementasi

1. Pastikan respons toko dan produk benar-benar menyediakan `store_id` stabil; perbaiki sumber data bila tidak ada.
2. Sesuaikan proxy core dan `MarketplaceFulfillmentService` dengan kontrak `store_id`.
3. Sesuaikan Order dan ProductDetail agar mengirim ID toko yang benar dan menangani konfigurasi GoSend tidak aktif.
4. Periksa perlindungan endpoint marketplace terhadap ID toko/koordinat yang tidak cocok; perbarui dokumentasi.
5. Uji alur lengkap quote → pilih ongkir → commit serta tampilan produk untuk beberapa company.

## Skenario pengujian dan kriteria selesai

- Estimasi toko A memakai `store_id` A; estimasi toko B memakai `store_id` B. Respons GoSend dan ongkir tidak tertukar antarcompany.
- Quote beberapa kandidat toko tetap memilih kandidat yang memenuhi stok dan radius; commit memvalidasi ulang toko yang sama.
- Company dengan GoSend aktif dapat melihat harga dan menyelesaikan checkout. Company tanpa konfigurasi tidak ditawari ongkir GoSend yang dapat dipilih dan menerima pesan yang jelas.
- Halaman ProductDetail menilai jarak setiap toko memakai ID toko yang sesuai; data tanpa ID tidak menghasilkan estimasi keliru.
- Perubahan toko, alamat, atau metode pembayaran memicu perhitungan ulang dan tidak mempertahankan ongkir lama.
- ID toko palsu, tidak ada, atau dipasangkan dengan `origin` toko lain ditolak; credential company dan secret tidak muncul pada respons/log customer.
- Pickup, metode pengiriman lain, serta transaksi yang tidak memakai GoSend tetap berjalan.
- Tidak ada lagi pemanggilan endpoint estimasi GoSend dari core atau client yang lupa menyertakan `store_id`.
