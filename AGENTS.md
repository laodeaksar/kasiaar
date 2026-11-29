# AGENTS.md

Petunjuk untuk AI Agent (Cursor, Bolt.new, Lovable, Claude Code, dll) yang mengerjakan aplikasi pencatatan stok sembako. Pemilik proyek (Project Owner) **bukan programmer**, jadi jelaskan hasil kerja dengan bahasa sederhana.

## Dokumen Wajib Dibaca

1. `PRD.md`: apa yang dibangun dan aturan bisnisnya.
2. `ARCHITECTURE.md`: bagaimana dibangun.

Jika dokumen bertentangan, `PRD.md` menang untuk soal fungsi, `ARCHITECTURE.md` menang untuk soal teknis.

## Aturan Utama

1. **Kerjakan hanya fitur MVP** (PRD bagian 4.1), urut: Login, Akun Kasir dan Pengaturan (admin), Data Barang, Barang Masuk, Kasir, Utang. Jangan menambah fitur dari bagian 4.2 (fitur masa depan).
2. **Jangan mengarang.** Bagian bertanda `[...]` di dokumen berarti belum diputuskan. Berhenti dan tanyakan ke Project Owner, jangan menebak hal yang tidak tertulis di dokumen.
3. **Hanya layanan gratis.** Jangan menambah layanan atau paket berbayar. Jika perlu layanan baru, tanyakan dulu.
4. **Jangan mengganti tech-stack** tanpa persetujuan Project Owner.
5. **Jangan menulis rahasia** (kunci, kata sandi, URL database) di kode atau repositori. Pakai environment variables.

## Tech-Stack

TanStack React Start, TanStack Redact, TanStack React Form + Valibot, TanStack React Table, TanStack React Query, TanStack Charts (hanya jika ada laporan), Tailwind CSS + daisyUI, lucide-react, Better Auth, Hono (di dalam proyek Start), Drizzle, PostgreSQL di Supabase (hanya database, bukan login), hosting Vercel.

Catatan Redact: masih versi 0. Ikuti panduan setup resminya untuk TanStack Start. Jika ada pustaka yang bermasalah dengan Redact, hentikan dan laporkan, jangan diam-diam mengganti Redact.

## Konvensi Kode

**Alur data**
- Semua pengambilan dan perubahan data memakai React Query.
- Routes **tidak** memanggil server langsung. Routes hanya mengakses data lewat folder `queries`.
- Session dan queryClient dibagikan lewat `createRootRouteWithContext`.
- Skema Valibot yang sama dipakai di form dan di API.

**Komponen**
- Modal reusable: di HP muncul dari bawah, di desktop di tengah.
- Dialog konfirmasi (termasuk peringatan stok): memakai modal yang sama, selalu di tengah, dengan ikon sesuai kondisi (peringatan, bahaya, informasi, atau konfirmasi biasa) sesuai `ARCHITECTURE.md` bagian 8.2.
- Form fields reusable: jangan membuat input baru jika sudah ada yang bisa dipakai ulang.
- Satu form untuk tambah dan edit. Jangan membuat dua form terpisah.
- Gunakan `page-header` dan `header-button` untuk setiap halaman. header-button berisi aksi utama halaman itu.
- Dukung dark mode dengan toggle ringkas di navbar dan di sidebar.
- Setiap daftar atau tabel wajib punya empty-state yang informatif: ikon, penjelasan singkat, dan tombol langkah berikutnya bila ada.
- Semua daftar memakai satu `DataTable` reusable (`ARCHITECTURE.md` bagian 8.4): tabel di desktop, kartu di HP, pencarian dan halaman tersimpan di URL. Jangan membuat tabel sendiri per halaman. Tiap fitur hanya mendefinisikan `columns.tsx`.
- Setiap data yang dimuat wajib punya loading-state berupa skeleton, bukan layar kosong atau teks "Loading".

**Struktur folder**
- Ikuti struktur folder di `ARCHITECTURE.md` bagian 3 (sudah disetujui Project Owner). Komponen disusun atomic dan bernama semantik (atoms, molecules, organisms).

## Aturan Bisnis yang Tidak Boleh Dilanggar

- Barang masuk menambah stok. Penjualan mengurangi stok.
- Perubahan stok dan pencatatan transaksi dilakukan dalam satu transaksi database.
- Uang disimpan sebagai bilangan bulat rupiah.
- Jumlah harus lebih dari nol. Penjualan melebihi stok ditolak.
- Transaksi utang wajib punya pembeli. Pembayaran utang tidak boleh melebihi sisa utang.
- Sisa utang dihitung dari transaksi utang dikurangi pembayaran, bukan disimpan terpisah.
- Semua aturan ditegakkan di API, bukan hanya di form.
- Semua endpoint selain login memerlukan sesi valid.
- Login memakai username dan password. Tidak ada pendaftaran mandiri. Hanya admin (pemilik toko) yang boleh membuat, mengubah, dan menonaktifkan akun kasir, diperiksa di API. Akun tidak dihapus dan bisa diaktifkan kembali oleh admin. Kasir tidak bisa mengganti password sendiri. Admin juga boleh memakai fitur kasir. Akun admin pertama dibuat lewat seed dengan kredensial awal dari environment variables.
- Satuan barang hanya: kg (eceran), butir (telur eceran), rak (telur), pcs, dan karung (beras 50, 25, 10, 5 kg). Tiap ukuran karung adalah barang terpisah. Rak dan butir adalah barang yang berbeda. Jangan menambah satuan lain dan jangan membuat konversi stok otomatis antar satuan (rak ke butir, karung ke kg).
- Penjualan yang melebihi stok (termasuk stok nol) harus menampilkan peringatan dalam bentuk modal konfirmasi (komponen confirm, di tengah layar) dan **diblokir**, tidak boleh dilanjutkan.
- Nomor telepon pembeli dicatat dan bersifat opsional.
- Password harus memenuhi aturan di PRD bagian 5 (Aturan password). Password Lemah ditolak di layar dan di server, dan form login tidak memeriksanya. Kolom password menampilkan indikator kekuatan dan popover syarat (ARCHITECTURE.md bagian 8.3).
- Harga beli tidak dicatat dan tidak ditampilkan.
- Nama aplikasi (nilai awal: Kasiar) dan batas jumlah akun kasir (nilai awal: 1) disimpan di pengaturan database, dan hanya admin yang boleh mengubahnya. Jangan menulis nama aplikasi tetap di kode, baca dari pengaturan.
- Batas jumlah kasir hanya menghitung akun kasir aktif. Pembuatan akun kasir baru dan pengaktifan kembali akun nonaktif ditolak jika batas tercapai. Perilaku saat batas diturunkan di bawah jumlah akun aktif belum diputuskan, tanyakan Project Owner.

## Cara Bekerja

1. Kerjakan satu fitur sampai berfungsi sebelum pindah ke fitur berikutnya.
2. Sebelum mulai, sebutkan singkat apa yang akan dikerjakan.
3. Jalankan aplikasi dan uji alur utamanya sebelum menyatakan selesai.
4. Setelah selesai, laporkan dalam bahasa sederhana: apa yang jadi, cara mencobanya, dan apa yang belum.
5. Jika menemukan hal di dokumen yang kurang jelas atau bertentangan, tanyakan, jangan menebak.

## Tampilan

- Bahasa antarmuka: Bahasa Indonesia.
- Sederhana, tombol besar, minim langkah, nyaman dipakai kasir di HP maupun komputer.
- Layout responsive dengan navbar dan sidebar. Menu Akun Kasir dan Pengaturan hanya tampil untuk admin.
- Format uang dalam rupiah.
- Pakai tema daisyUI light dan dark persis seperti di `ARCHITECTURE.md` bagian 8.1. Jangan mengubah warna atau menambah tema lain.

## Di Luar Cakupan

Cetak struk, pengingat WhatsApp, peringatan stok menipis, laporan dan grafik, hak akses lebih rinci selain admin dan kasir, barcode, data pemasok.
