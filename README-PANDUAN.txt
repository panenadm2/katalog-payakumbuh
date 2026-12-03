# Katalog Tanamo — GitHub Pages

## Isi folder
- `index.html`: halaman katalog utama (berbasis desain index-v5).
- `hero-products.json`: daftar 5 produk untuk Termurah, Terlaris, dan Terbaru.
- `images/hero/`: 15 foto hero dan satu gambar cadangan.

## Cara mengganti produk hero
1. Buka `hero-products.json` di GitHub, lalu klik Edit.
2. Ganti `nama` dan `harga` pada slot yang ingin diperbarui.
3. Jangan mengubah nilai `gambar` jika ingin memakai foto pada slot yang sama.
4. Commit changes. GitHub Pages akan memperbarui situs.

## Cara mengganti foto
- Upload foto produk baru ke `images/hero/`.
- Gunakan nama file sesuai slot, misalnya `termurah-1.webp`.
- Jika file dengan nama itu sudah ada, pilih Replace/Overwrite saat mengunggah.
- Rekomendasi: foto persegi (1:1), format WebP/JPG, sekitar 500–800 px.
- Urutan gambar harus sama dengan urutan produk di JSON.

## Catatan data contoh
Daftar produk pada JSON ini adalah contoh awal yang dipilih dari katalog yang sudah ada. Label Terlaris dan Terbaru belum berdasarkan laporan penjualan atau tanggal barang masuk. Silakan ganti sesuai data aktual toko.

## Deploy
Upload seluruh isi folder ini ke root repository GitHub Pages (index.html harus berada di root). Jangan hanya mengunggah index.html; file JSON dan folder images juga diperlukan.
