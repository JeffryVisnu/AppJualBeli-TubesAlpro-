# 🛒 Aplikasi Jual Beli Toko "SenyuminAja"

Aplikasi berbasis **CLI (terminal)** untuk mengelola barang dan transaksi sebuah toko, ditulis dengan **Go**. Dibuat sebagai Tugas Besar mata kuliah **Algoritma Pemrograman (Alpro)**.

## ✨ Fitur

- **Modal awal toko**: modal berkurang saat menambah barang, dan dicatat sebagai hutang jika modal habis
- **Data barang**: lihat, tambah, edit, hapus (dengan validasi nama unik, harga jual > harga beli, stok > 0)
- **Data transaksi**: tambah transaksi berdasarkan ID atau nama barang, edit, hapus
- **Pengurutan data** (ascending/descending):
  - Barang: ID, harga beli, harga jual, stok
  - Transaksi: ID, jumlah terjual, harga jual
- **Pencarian data**: barang berdasarkan ID atau nama, transaksi berdasarkan ID
- **Tampil data**: daftar barang, barang terlaris, daftar transaksi

## 🧠 Konsep yang Diterapkan

- Array statis dan tipe bentukan (`struct`)
- Prosedur dan fungsi dengan parameter pointer
- Algoritma pengurutan (*insertion sort* dan *selection sort*)
- Algoritma pencarian (*sequential* & *binary search*)

## 🚀 Menjalankan

```bash
go run AppJualBeli.go
```

Atau build terlebih dahulu:

```bash
go build -o AppJualBeli AppJualBeli.go
./AppJualBeli
```
