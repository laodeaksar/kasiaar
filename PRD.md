# PRD: Aplikasi Web Pencatatan Stok Sembako

*Dokumen spesifikasi fungsional untuk AI Coding Builder (Cursor, Bolt.new, Lovable). Bagian bertanda `[...]` belum diinformasikan dan perlu dilengkapi oleh Project Owner. Jangan mengarang isinya.*

Dokumen terkait: `ARCHITECTURE.md` (rancangan teknis) dan `AGENTS.md` (aturan kerja untuk AI Agent).

## 1. Ringkasan Produk

Aplikasi web sederhana untuk toko sembako yang membantu mencatat **barang masuk**, melayani **penjualan di kasir**, dan mencatat **utang pembeli**.

**Masalah yang diselesaikan:** pencatatan barang masuk dan utang pembeli sering terlupa, sehingga stok tidak akurat dan utang sulit ditagih.

**Nama aplikasi:** Kasiar (nilai awal). Admin dapat mengubah nama ini lewat menu Pengaturan.

**Perangkat utama:** HP dan komputer. Tampilan **responsive** (menyesuaikan ukuran layar).

## 2. Target Pengguna

- **Kasir** (pengguna utama): memakai aplikasi setiap hari untuk mencatat barang masuk, transaksi penjualan, dan utang.
- **Admin**: pemilik toko. Membuat, mengubah, dan menonaktifkan akun kasir. Akun admin dibuat lewat *seed* (skrip penyiapan data awal yang dijalankan developer), bukan lewat aplikasi. Admin juga dapat mengakses semua fitur kasir.
- **Jumlah kasir:** 1 (nilai awal). Admin dapat mengubah batas jumlah kasir lewat menu Pengaturan. Batas hanya menghitung akun kasir **aktif**, akun nonaktif tidak dihitung. [Belum ditentukan: apa yang terjadi jika batas diturunkan di bawah jumlah akun aktif yang ada. AI Builder wajib bertanya kepada Project Owner saat mengerjakan bagian ini]

## 3. User Flow

### 3.1 Masuk ke Aplikasi
1. Kasir membuka aplikasi lewat browser.
2. Pengguna masuk (login) dengan **username dan password** akun masing-masing. Akun tidak bisa didaftarkan sendiri, hanya dibuat oleh admin.
3. Kasir diarahkan ke halaman utama berisi tiga menu: **Barang Masuk**, **Kasir**, **Utang**. Admin melihat dua menu tambahan: **Akun Kasir** dan **Pengaturan**.

### 3.2 Mencatat Barang Masuk
1. Kasir memilih menu **Barang Masuk**.
2. Kasir memilih barang dari daftar, atau menambah barang baru jika belum ada.
3. Kasir mengisi jumlah barang yang masuk dan tanggal masuk.
4. Kasir menekan **Simpan**. Stok barang bertambah otomatis.

### 3.3 Melayani Penjualan (Kasir Sederhana)
1. Kasir memilih menu **Kasir**.
2. Kasir menambahkan barang yang dibeli beserta jumlahnya. Jika jumlah melebihi stok (termasuk saat stok nol), aplikasi menampilkan **peringatan** dalam bentuk modal konfirmasi (modal di tengah layar). Penjualan barang tersebut **tidak boleh dilanjutkan** (diblokir) sampai jumlahnya disesuaikan dengan stok.
3. Aplikasi menghitung total harga secara otomatis.
4. Kasir memilih cara bayar: **Lunas** atau **Utang**.
5. Jika **Lunas**, transaksi disimpan dan stok berkurang otomatis.
6. Jika **Utang**, kasir memilih atau menambah nama pembeli, lalu transaksi disimpan sebagai utang. Stok tetap berkurang.

### 3.4 Mencatat dan Melunasi Utang
1. Kasir memilih menu **Utang**.
2. Kasir melihat daftar pembeli yang berutang beserta sisa utangnya.
3. Kasir memilih seorang pembeli untuk melihat rincian utangnya.
4. Saat pembeli membayar, kasir mencatat jumlah pembayaran. Sisa utang berkurang otomatis.
5. Jika sisa utang nol, status pembeli menjadi **Lunas**.

### 3.5 Admin Mengelola Akun Kasir
1. Admin login, lalu memilih menu **Akun Kasir**.
2. Admin melihat daftar akun kasir.
3. Admin menambah akun baru dengan mengisi username dan password.
4. Admin mengubah akun yang sudah ada (misalnya mengganti username atau password).
5. Admin dapat **menonaktifkan** akun kasir (misalnya kasir yang sudah tidak bekerja). Akun nonaktif tidak bisa login, dan riwayat transaksinya tetap tersimpan. Akun tidak dihapus dan dapat **diaktifkan kembali** oleh admin.
6. Kasir memakai username dan password tersebut untuk login.

Akun admin pertama dibuat lewat *seed*. Kasir **tidak bisa** mengganti password sendiri. Password kasir hanya bisa diubah oleh admin.

### 3.6 Admin Mengatur Aplikasi
1. Admin memilih menu **Pengaturan**.
2. Admin mengubah **nama aplikasi** (nilai awal: Kasiar).
3. Admin mengubah **batas jumlah akun kasir** (nilai awal: 1).
4. Admin menekan **Simpan**. Perubahan langsung berlaku.

## 4. Fitur

### 4.1 Fitur MVP (Wajib Ada di Rilis Pertama)

AI Builder diminta mengerjakan **hanya** fitur di bagian ini terlebih dahulu.

**A. Masuk dan Keluar Akun**
- Pengguna (kasir dan admin) bisa login dan logout memakai username dan password.

**B. Data Barang**
- Tambah, lihat, ubah, dan hapus barang (istilah teknisnya CRUD, yaitu empat operasi dasar pada data).
- Data per barang: nama barang, satuan, harga jual, dan stok saat ini. Harga beli **tidak dicatat dan tidak ditampilkan** di versi pertama.
- Satuan yang tersedia:
  - **kg**: untuk barang yang dibeli eceran.
  - **butir**: untuk telur eceran.
  - **rak**: untuk telur.
  - **pcs**.
  - **karung**: untuk beras, dengan ukuran 50 kg, 25 kg, 10 kg, dan 5 kg per karung.
- Setiap ukuran karung dicatat sebagai **barang terpisah** (misalnya satu barang untuk karung 50 kg, satu untuk 25 kg, dan seterusnya), masing-masing dengan stok sendiri.
- **Rak** dan **butir** adalah barang yang berbeda dengan stok sendiri. Tidak ada konversi stok otomatis antar barang, termasuk rak ke butir dan karung ke kg.

**C. Catat Barang Masuk**
- Form untuk mencatat barang masuk: barang, jumlah, tanggal.
- Riwayat barang masuk bisa dilihat dalam bentuk daftar.
- Stok bertambah otomatis setelah disimpan.

**D. Kasir Sederhana**
- Pilih barang dan jumlah, total dihitung otomatis.
- Pilihan pembayaran: Lunas atau Utang.
- Stok berkurang otomatis setelah transaksi disimpan.
- Riwayat transaksi bisa dilihat dalam bentuk daftar.

**E. Catat Utang**
- Daftar pembeli yang berutang dan total sisa utang masing-masing.
- Rincian utang per pembeli (tanggal dan barang yang diutang).
- Catat pembayaran utang (bisa dicicil).
- Data per pembeli: nama dan nomor telepon (**opsional**, boleh dikosongkan).

**F. Kelola Akun Kasir (khusus admin)**
- Admin membuat akun kasir baru (username dan password), selama jumlah kasir aktif belum mencapai batas.
- Admin mengubah akun kasir.
- Password harus memenuhi aturan password di bagian 5 (password Lemah ditolak).
- Admin menonaktifkan akun kasir (bukan menghapus) dan dapat mengaktifkannya kembali, selama batas jumlah kasir aktif belum tercapai.
- Kasir tidak memiliki menu ini dan tidak bisa mengganti password sendiri.

**G. Pengaturan (khusus admin)**
- Mengubah nama aplikasi (nilai awal: Kasiar).
- Mengubah batas jumlah akun kasir (nilai awal: 1).
- Kasir tidak memiliki menu ini.

### 4.2 Fitur Masa Depan (JANGAN Dikerjakan Sekarang)

- Cetak atau kirim struk penjualan.
- Pengingat penagihan utang lewat WhatsApp.
- Peringatan otomatis saat stok hampir habis.
- Laporan harian atau bulanan (penjualan, laba, stok), termasuk grafik.
- Pengaturan hak akses yang lebih rinci selain pembagian admin dan kasir.
- Pindai barcode.
- Pencatatan data pemasok (supplier).
- [Fitur lain dari Project Owner]

## 5. Panduan Logika Aplikasi

**Penyimpanan data (database)**

Aplikasi menyimpan data dalam beberapa tabel (tabel adalah lembar data seperti Excel):
- **Barang**: nama, satuan, harga jual, stok saat ini.
- **Barang Masuk**: barang yang masuk, jumlah, tanggal, dicatat oleh siapa.
- **Transaksi**: tanggal, total harga, status bayar (Lunas atau Utang), pembeli (jika utang), dicatat oleh siapa.
- **Isi Transaksi**: barang, jumlah, dan harga per barang pada transaksi tertentu.
- **Pembeli**: nama dan nomor telepon (opsional).
- **Pembayaran Utang**: pembeli, jumlah dibayar, tanggal.
- **Pengguna**: username, password (disimpan secara aman, tidak dalam bentuk teks biasa), peran (admin atau kasir), dan status (aktif atau nonaktif).
- **Pengaturan**: nama aplikasi dan batas jumlah akun kasir. Nilai awal (Kasiar dan 1) diisi saat *seed*.

**Aturan perhitungan**
- Saat **Barang Masuk** disimpan: stok barang yang dipilih **bertambah** sejumlah barang yang masuk.
- Saat **Transaksi** disimpan: stok setiap barang **berkurang** sejumlah barang yang dibeli.
- Total transaksi = jumlah dari (harga barang × jumlah) untuk semua barang di transaksi.
- Sisa utang pembeli = total transaksi berstatus Utang dikurangi total pembayaran utang pembeli tersebut.
- Jika sisa utang mencapai nol, tampilkan status **Lunas**.

**Aturan validasi (pengecekan input)**
- Jumlah barang tidak boleh nol atau negatif.
- Jika jumlah yang dijual melebihi stok yang tersedia (termasuk saat stok nol), tampilkan **peringatan** dalam bentuk modal konfirmasi kepada kasir (berisi nama barang dan stok yang tersedia), dan **blokir** penjualannya (tidak boleh dilanjutkan).
- Hanya admin yang boleh membuat, mengubah, dan menonaktifkan akun kasir.
- Akun yang nonaktif tidak bisa login.
- Akun kasir baru tidak bisa dibuat, dan akun nonaktif tidak bisa diaktifkan kembali, jika jumlah kasir aktif sudah mencapai batas.
- Username tidak boleh kembar.
- Pembayaran utang tidak boleh melebihi sisa utang.
- Transaksi berstatus Utang wajib memiliki nama pembeli.

**Aturan password**
- Berlaku saat admin membuat akun kasir, saat admin mengubah password kasir, dan untuk password admin di *seed*. Form login **tidak** memeriksa kekuatan password.
- **Syarat wajib:** minimal 8 karakter, dan tidak sama dengan atau mengandung username.
- **Syarat disarankan:** kombinasi huruf besar dan huruf kecil, mengandung angka, mengandung simbol (misalnya ! @ #), dan panjang 12 karakter atau lebih.
- **Tingkat kekuatan:** **Lemah** jika ada syarat wajib yang belum terpenuhi. **Sedang** jika syarat wajib terpenuhi dan kurang dari 3 syarat disarankan terpenuhi. **Kuat** jika syarat wajib terpenuhi dan minimal 3 syarat disarankan terpenuhi.
- Password **Lemah ditolak**. Pemeriksaan dilakukan di layar dan diulang di server.

**Tampilan**
- Antarmuka sederhana, tombol besar, dan minim langkah agar cepat dipakai di kasir. Warna dan gaya mengikuti tema daisyUI terang dan gelap yang sudah ditetapkan (dominan biru, sudut membulat). Detail tema ada di `ARCHITECTURE.md` bagian 8.1.
- Teks aplikasi dalam Bahasa Indonesia.
- Tampilan **responsive**: nyaman dipakai di HP maupun komputer. Navigasi memakai navbar dan sidebar.
- Mendukung mode gelap (dark mode) dengan tombol pengalih yang ringkas, tersedia di navbar dan di sidebar.
- **Empty-state** (tampilan saat data masih kosong) yang informatif: setiap daftar atau tabel yang belum berisi data menampilkan ikon, penjelasan singkat, dan petunjuk atau tombol untuk langkah berikutnya (misalnya "Belum ada barang. Tambahkan barang pertama.").
- **Loading-state** (tampilan saat data dimuat) memakai *skeleton*, yaitu bentuk abu-abu yang meniru tampilan data, agar layar tidak kosong atau melompat saat data dimuat.
- Kolom password menampilkan **indikator kekuatan** (Lemah, Sedang, Kuat) dan **popover** berisi daftar syarat di atas isian: syarat yang belum terpenuhi berwarna merah, yang sudah terpenuhi berwarna hijau.
- Daftar data tampil sebagai **tabel di komputer** dan **kartu di HP**, dengan kolom pencarian dan pembagian halaman (20 baris per halaman).

## 6. Tech-Stack dan Konvensi Pengembangan

Tech-stack ini ditetapkan oleh Project Owner dan **menggantikan** rekomendasi awal (Vercel, serta Supabase/Firebase untuk database dan login). Seluruh pustaka gratis dipakai (*open source*). Biaya hanya mungkin muncul dari tempat hosting dan database, yang harus dipilih dari paket gratis (*free tier*).

### 6.1 Tech-Stack

| Kebutuhan | Teknologi | Penjelasan sederhana |
|---|---|---|
| Kerangka aplikasi | TanStack React Start | Fondasi aplikasi: halaman, perpindahan antarhalaman (routing), dan sisi server dalam satu proyek. |
| Mesin tampilan | [TanStack Redact](https://tanstack.com/redact/latest) | Pengganti mesin React yang lebih kecil, sehingga aplikasi lebih ringan diunduh. Kode komponen React tetap sama. |
| Formulir | TanStack React Form + Valibot | Mengelola isian form. Valibot memeriksa apakah isian valid (misalnya jumlah tidak boleh negatif). |
| Tabel | TanStack React Table | Menampilkan data dalam tabel (daftar barang, riwayat, utang). |
| Pengambilan data | TanStack React Query | Mengambil dan menyimpan data ke server, serta menyimpan hasilnya sementara (cache) agar tampilan cepat. |
| Grafik | [TanStack Charts](https://tanstack.com/charts/latest/docs/overview) | Pembuat grafik. Tidak dipakai di MVP, disiapkan untuk laporan di masa depan. |
| Tampilan | Tailwind CSS + daisyUI | Pengatur gaya tampilan dan kumpulan komponen siap pakai (tombol, modal, dll). |
| Ikon | lucide-react | Kumpulan ikon untuk tombol dan menu. |
| Login | Better Auth | Mengurus akun dan proses masuk dengan username dan password (autentikasi), serta peran admin dan kasir. |
| Pintu data (API) | Hono | Penghubung antara tampilan dan database: menerima permintaan dan mengembalikan data. Dipasang di dalam proyek TanStack Start yang sama. |
| Penghubung database | Drizzle | Menyusun struktur tabel dan membaca/menulis data dengan aman. |
| Database | PostgreSQL (lewat Supabase) | Tempat semua data stok, transaksi, dan utang disimpan. |
| Hosting | Vercel (paket gratis) | Membuat aplikasi bisa diakses lewat alamat web. |

**Hal yang perlu diperhatikan:**

- **Redact**: sesuai situs resminya, Redact mendukung TanStack Start. Redact masih versi 0 dan bekerja tanpa pembagian waktu render (time slicing) seperti React biasa. AI Builder diminta mengikuti panduan setup Redact untuk TanStack Start dan memberi tahu Project Owner jika ada pustaka yang tidak cocok.
- **Charts**: TanStack Charts sudah memiliki API stabil sejak versi 1.0. Dipakai hanya jika fitur laporan dikerjakan.
- **Supabase** dipakai hanya sebagai tempat database PostgreSQL. Login tetap memakai Better Auth, bukan fitur login bawaan Supabase. Batasan paket gratisnya (misalnya kuota dan kebijakan proyek yang lama tidak aktif) perlu dicek di situs resmi Supabase.
- **Vercel**: ketentuan paket gratis Vercel, termasuk apakah boleh dipakai untuk usaha (komersial), perlu dicek di situs resmi Vercel sebelum aplikasi dipakai di toko.

### 6.2 Konvensi Pengembangan

**Alur data**

- React Query menjadi jembatan antara tampilan dan server. Semua pengambilan data (query) dan perubahan data (mutation, yaitu simpan, ubah, hapus) lewat React Query.
- Halaman (routes) tidak memanggil server langsung. Halaman mengakses query dan mutation hanya lewat satu folder `queries`.
- Data sesi login dan pengelola data React Query (queryClient) dibagikan ke seluruh halaman lewat `createRootRouteWithContext` (pintu utama yang menyediakan data bersama untuk semua halaman).

**Komponen yang dipakai ulang**

- **Modal reusable**: satu komponen modal. Di HP muncul dari bawah layar (bottom), di desktop muncul di tengah (middle).
- **Konfirmasi** (misalnya hapus data dan peringatan stok): memakai modal yang sama, selalu di tengah layar, baik di HP maupun desktop. Setiap konfirmasi menampilkan **ikon sesuai kondisinya** (peringatan, bahaya, informasi, atau konfirmasi biasa), dengan warna yang mengikuti tema.
- **Form fields reusable**: satu set kolom isian yang dipakai ulang di semua form (teks, password, angka, rupiah, nomor telepon, pilihan, dan tanggal). Kolom password memiliki indikator kekuatan dan popover syarat (lihat Aturan password di bagian 5).
- **Satu form untuk Tambah dan Edit**: form yang sama dipakai untuk keduanya. Kosong saat tambah, terisi data lama saat edit.
- **page-header dan header-button**: komponen judul halaman yang seragam. Setiap halaman memiliki header-button untuk aksi utama halaman itu (misalnya Tambah Barang, Catat Barang Masuk, Tambah Kasir, atau Simpan di Pengaturan).
- **Dark mode**: aplikasi mendukung tampilan gelap dengan tombol pengalih (toggle) yang ringkas (compact), diletakkan di navbar dan di sidebar.
- **Layout responsive**: navbar di atas dan sidebar untuk navigasi, menyesuaikan ukuran layar HP dan komputer.
- **Empty-state**: komponen reusable berisi ikon (lucide-react), judul, penjelasan singkat, dan tombol aksi bila relevan.
- **Loading-state**: komponen skeleton (daisyUI) yang dipakai ulang untuk tabel, daftar, dan form.
- **Data-table reusable**: satu komponen daftar untuk semua halaman (akun kasir, barang, riwayat barang masuk, riwayat transaksi, utang). Tampil sebagai tabel di komputer dan kartu di HP, dengan pencarian dan pembagian halaman. Pencarian dan halaman tersimpan di alamat halaman (URL) sehingga tetap ada saat halaman disegarkan. Setiap daftar hanya menentukan kolomnya sendiri.

**Struktur folder**

- Komponen disusun dengan pola *atomic* dan diberi nama sesuai fungsinya (semantic): komponen kecil (atoms, misalnya tombol), gabungan kecil (molecules, misalnya label + kolom isian), dan bagian besar (organisms, misalnya form barang atau tabel). Struktur folder mengikuti `ARCHITECTURE.md` bagian 3.

## 7. Hal yang Masih Perlu Dilengkapi

- [ ] Apa yang terjadi jika batas jumlah kasir diturunkan di bawah jumlah akun aktif yang ada

## 8. Catatan untuk AI Coding Builder

- Kerjakan **hanya fitur MVP** di bagian 4.1, urut dari Login, Akun Kasir dan Pengaturan, Data Barang, Barang Masuk, Kasir, lalu Utang.
- Ikuti aturan perhitungan dan validasi di bagian 5.
- Gunakan hanya tech-stack dan layanan gratis di bagian 6.
- Jangan mengarang data atau aturan pada bagian bertanda `[...]`. Tanyakan kepada Project Owner terlebih dahulu.
