# Portofolio Data Cleaning & Business Analysis (Python)
**Oleh: Ramadhan-Analytics**

Repositori ini berisi kumpulan studi kasus pengolahan data mentah menjadi laporan Excel bersih, visualisasi grafik, dan rekomendasi bisnis menggunakan **Python (Pandas, Matplotlib)**.

---

### 1. Integrasi Data Transaksi & Tier Member Klinik Kecantikan
* **Masalah Klien:** Data kasir dan database member terpisah di 2 file CSV berbeda, terdapat transaksi duplikat, penulisan kategori tidak seragam, serta sel harga kosong.
* **Tindakan:** Pembersihan teks & format tanggal, penggabungan multi-tabel (`Left Join`), serta perhitungan pendapatan bersih setelah diskon.
* **Temuan & Saran Bisnis (Insight):** Member **Silver** menyumbang pendapatan terbesar (**Rp 1.600.000**), melampaui Gold (**Rp 1.525.000**) dan Non-Member (**Rp 300.000**). Disarankan membuat program promo *upgrade* otomatis dari Silver ke Gold dan memberikan voucher pendaftaran member bagi tamu umum.

### 2. Pembersihan & Audit Database Katalog Mobil (11.914 Baris)
* **Masalah Klien:** Database berisi 11.914 baris memiliki 715 baris duplikat, penamaan kolom tidak standar, dan ratusan spesifikasi mesin kosong.
* **Tindakan:** Standarisasi nama kolom (`snake_case`), penghapusan duplikat menjadi **11.199 data unik**, serta pengisian nilai kosong menggunakan nilai median.
* **Temuan & Saran Bisnis (Insight):** Merek **Chevrolet (1.083 unit)** dan **Ford (825 unit)** mendominasi stok katalog, sehingga tim pemasaran dapat memprioritaskan kampanye iklan pada dua merek dengan ketersediaan stok tertinggi tersebut.

### 3. Audit Penjualan & Tren Kategori Brand Fashion
* **Masalah Klien:** Format tanggal transaksi campuran, nominal harga masih berformat teks, dan terdapat nilai kuantitas negatif.
* **Tindakan:** Konversi tanggal ke standar ISO, pembersihan karakter mata uang, dan visualisasi pendapatan per kategori.
* **Temuan & Saran Bisnis (Insight):** Kategori **Jaket** menghasilkan pendapatan tertinggi (**Rp 1.400.000**) meskipun volume terjualnya lebih sedikit dibanding Kaos—menunjukkan margin produk Jaket sangat potensial untuk didorong lewat paket *bundling*.

### 4. Pembersihan & Rekapitulasi Penjualan Toko Buku
* **Masalah Klien:** Terdapat baris transaksi duplikat, harga kosong, dan penulisan kategori yang tidak konsisten.
* **Tindakan:** Penghapusan duplikat, pengisian data kosong sesuai referensi harga, serta perhitungan total omzet per judul dan kategori.
* **Temuan & Saran Bisnis (Insight):** Kategori **Pengembangan Diri** mencatat perputaran omzet tercepat yang dipimpin oleh judul *Filosofi Teras* dan *Atomic Habits*.

---
📩 **Tertarik menggunakan jasa pembersihan & analisis data?** Hubungi saya melalui profil Fastwork / Projects.co.id untuk diskusi kebutuhan data Anda.
