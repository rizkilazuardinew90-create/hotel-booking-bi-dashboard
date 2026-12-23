# 🏨 Hotel Booking Business Intelligence Dashboard (Jan–Jun 2025)

Proyek portofolio *end-to-end* Business Intelligence yang mengolah data transaksi pemesanan hotel mentah menjadi dashboard interaktif bergaya **Midnight Tech** di **Tableau Public**. Proyek ini mencakup proses ETL, pembersihan data, pemodelan **Star Schema**, audit anomali tanggal, hingga perumusan rekomendasi bisnis.

🔗 **Interactive Dashboard:** [Lihat di Tableau Public]([https://public.tableau.com/views/DashboardHotelOverview/DashboardHotelBookingOverview?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link])

![Hotel Booking BI Dashboard](assets/hotel_booking_dashboard.png)

---

## 📌 Ringkasan Eksekutif & Temuan Teknis (ETL Highlight)
* **Periode Data Riil:** Semester 1 (1 Januari – 30 Juni 2025)
* **Total Pendapatan:** ~Rp114,6 Miliar
* **Total Pemesanan Unik:** 3.279 *booking* (10.585 baris kamar)
* **Rata-rata Durasi Menginap:** ~7,3 malam

> **Audit Data & Perbaikan Bug Tanggal:**
> Pada versi dashboard awal, grafik menunjukkan anomali penurunan pendapatan drastis di bulan Juli–Desember (~Rp1 Miliar/bulan). Setelah dilakukan audit ETL menggunakan Python (Pandas), ditemukan bahwa hal tersebut disebabkan oleh **mixed date format** (`MM/DD/YYYY` tertukar dengan `DD/MM/YYYY`). Setelah diperbaiki menggunakan `pd.to_datetime(..., format='mixed', dayfirst=True)`, terungkap bahwa dataset sebenarnya mencakup penuh Semester 1 (Jan–Jun 2025) dengan tren pendapatan sehat dan stabil di kisaran **Rp17,8B–Rp21,8B per bulan** (puncak tertinggi di bulan Mei sebesar Rp21,76B).

---

## 🏗️ Arsitektur Data (Star Schema)
Data mentah yang terdiri dari 5 file dibersihkan (spasi, *typo*, duplikat, dan nilai kosong) lalu dimodelkan ke dalam skema **Star Schema** (100% *clean & validated*):
* **`Fact_Booking.csv`**: Menyimpan metrik transaksi (`booking_id`, `jumlah_malam`, `jumlah_tamu`, `total_bayar`).
* **`Dim_Tamu.csv`**: Informasi pelanggan dan kota asal tamu.
* **`Dim_Kamar.csv`**: Master tipe kamar (`Family`, `Standard`, `Deluxe`, `Suite`) dan tarif.
* **`Dim_Metode.csv`**: Daftar metode pembayaran (`Cash`, `Transfer`, `Credit Card`, `E-Wallet`, `QRIS`).
* **`Dim_Waktu.csv`**: Dimensi kalender (`tanggal_booking`, bulan, dan klasifikasi `Weekday`/`Weekend`).

---

## 💡 Key Business Insights
1. **Dominasi Weekday (Arus Tamu Stabil):**
   Sebanyak **70,4%** transaksi (7.452 *line-item* kamar / **Rp80,99B**) terjadi di *Weekday*, sementara *Weekend* menyumbang **29,6%** (3.133 *line-item* / **Rp33,62B**). Rata-rata durasi menginap hampir identik (**7,33 malam** di *Weekday* vs **7,24 malam** di *Weekend*), menandakan tingkat hunian mengalir merata sepanjang minggu.
2. **Pola Kamar Seragam di Semua Kota:**
   Di keempat kota asal tamu, urutan preferensi kamar selalu sama: **Family** tertinggi, disusul **Standard**, lalu **Deluxe**, dan **Suite**. Pasar utama terkonsentrasi di **Bandung** (3.177 kamar), **Jakarta** (3.078 kamar), dan **Bekasi** (2.921 kamar), sedangkan **Surabaya** (1.409 kamar) masih di bawah separuhnya.
3. **Metode Pembayaran Independen terhadap Kelas Kamar:**
   Baik tamu *Standard* maupun *Suite*, proporsi pembayarannya sangat seragam: **Cash** selalu mendominasi di kisaran **31,5%–32,0%**, sementara metode non-tunai (Transfer, Credit Card, E-Wallet, QRIS) terbagi merata masing-masing di **15,9%–17,8%**.

---

## 🚀 Rekomendasi Bisnis
1. **Optimalisasi *Yield* & *Long-Stay*:** Karena durasi menginap konsisten tinggi (~7,3 malam) baik di *Weekday* maupun *Weekend*, hindari diskon besar di hari kerja dan fokuskan pada **paket *long-stay* 7 malam** serta *up-selling* otomatis dari **Standard ke Deluxe** saat *check-in*.
2. **Fokus Iklan *Geo-Targeting*:** Alokasikan ~85% anggaran iklan digital ke koridor **Bandung, Jakarta, dan Bekasi** dengan materi promosi utama tipe kamar **Family**.
3. **Dorong Migrasi ke Pembayaran Non-Tunai:** Terapkan insentif kecil (seperti *voucher* F&B atau *cashback*) khusus transaksi **QRIS & E-Wallet** di meja resepsionis untuk mempercepat *check-in* dan menekan risiko pengelolaan uang tunai.

---

## 🛠️ Tools & Tech Stack
* **Data Cleaning & ETL:** Python (Pandas), Google Colab
* **Data Modeling:** Star Schema (1 Fact, 4 Dimensions)
* **Data Visualization:** Tableau Public (Tema *Midnight Tech*)