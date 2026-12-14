# Smart UMKM Assistant

Aplikasi web sederhana untuk membantu pengelolaan usaha UMKM.

## Fitur
- Dashboard ringkasan penjualan, pengeluaran, laba sederhana, dan stok
- Manajemen produk
- Manajemen persediaan dan riwayat stok
- Transaksi penjualan dan struk pembayaran
- Pencatatan pengeluaran
- Laporan keuangan dan ekspor CSV
- Smart Business Assistant berbasis aturan dan data lokal

## Cara menjalankan
Buka `index.html` di browser.

## Publikasi dengan GitHub Pages
1. Buat repository baru di GitHub, misalnya `smart-umkm-assistant`.
2. Pilih repository **Public**.
3. Unggah `index.html` dan `README.md` ke bagian utama (root) repository.
4. Buka **Settings → Pages**.
5. Pada **Build and deployment**, pilih **Deploy from a branch**.
6. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
7. Tunggu proses publikasi. URL situs akan muncul pada bagian GitHub Pages.

## Catatan
Data aplikasi disimpan di `localStorage` browser/perangkat yang digunakan. Data tidak otomatis tersinkronisasi antarperangkat atau antar pengguna. Fitur asisten pada versi ini menggunakan aturan lokal, bukan layanan AI online.
