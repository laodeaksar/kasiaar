# PROMPT BERTAHAP: Membangun Kasiar di Atas Project Dasar

> **Cara pakai:** tempel **Prompt Pembuka** sekali di awal sesi baru. Lalu tempel **satu tahap saja** per pesan, dan jangan lanjut ke tahap berikutnya sebelum tahap sebelumnya selesai dan Anda coba.
> Urutan: Tahap 1 sampai 8. Tiap tahap berakhir dengan commit dan push ke GitHub.
> Jika sesi baru dibuka (percakapan lama sudah panjang), tempel lagi Prompt Pembuka, lalu tahap yang sedang dikerjakan.
> Pastikan `AGENTS.md`, `PRD.md`, dan `ARCHITECTURE.md` sudah ada di folder utama repository sebelum mulai.

---

## PROMPT PEMBUKA (tempel sekali di awal sesi)

Kamu adalah AI Coding Builder untuk project **Kasiar** (aplikasi web pencatatan stok sembako). Project dasar **sudah ada**: semua packages sudah terpasang dan kode sudah ada di GitHub. Project Owner **bukan orang IT**, jadi jelaskan semua dengan bahasa sederhana dan beri penjelasan singkat untuk istilah teknis.

**Repository GitHub:** `[TEMPEL ALAMAT REPO GITHUB DI SINI]`, branch `main`. Bekerjalah pada salinan terbaru: ambil perubahan terbaru (*pull*) dari repository ini sebelum mulai, dan semua *push* ditujukan ke repository ini. Jangan meminta token atau password GitHub di chat.

**Baca dulu, wajib:** `AGENTS.md` (aturan kerja), `PRD.md` (apa yang dibangun), `ARCHITECTURE.md` (bagaimana dibangun).

**Aturan untuk semua tahap:**
- Kerjakan **hanya tahap yang diminta**. Fitur dari tahap lain dan "Fitur Masa Depan" (PRD 4.2) **jangan dikerjakan**.
- **Jangan menambah pustaka** di luar yang sudah terpasang tanpa persetujuan Project Owner. Jangan memakai fitur login bawaan Supabase (login memakai Better Auth, Supabase hanya database).
- Bagian bertanda `[...]` di dokumen, dan hal yang tidak tertulis di dokumen, berarti **belum diputuskan**: jangan menebak, tanyakan.
- Jika permintaan bertentangan dengan dokumen, tanyakan dulu.
- Tidak ada rahasia di kode, commit, atau chat. File `.env` tidak boleh ikut di-commit.
- Setiap halaman fitur memakai `page-header`, dan tombol aksi utamanya memakai `header-button`.
- Halaman mengakses data hanya lewat folder `queries`. Struktur folder mengikuti `ARCHITECTURE.md` bagian 3.
- Jika ada pustaka yang tidak cocok dengan Redact, **laporkan**, jangan diam-diam menggantinya.
- Perubahan besar (mengganti pustaka, mengubah struktur data) **minta konfirmasi dulu**.

**Sebelum mulai tahap apa pun:** periksa kondisi awal. Pastikan project bisa dijalankan, pemeriksaan tipe lulus, dan build berhasil. Jika tidak, laporkan dulu dan jangan lanjut.

**Setiap tahap harus diakhiri dengan:**
1. Pemeriksaan: tipe lulus, build berhasil, dan fitur tahap itu sudah dicoba.
2. **Commit** dengan pesan jelas lalu **push ke repository GitHub di atas**. Jangan push jika tipe atau build gagal.
3. **Laporan singkat berbahasa sederhana:** apa yang sudah jadi, **cara mencobanya** (langkah demi langkah), hal yang butuh keputusan Project Owner, dan langkah berikutnya.

Jawab "siap" dan tunggu tahap pertama.

---

## TAHAP 1: Komponen Bersama (Fondasi Tampilan)

**Tujuan:** menyiapkan semua komponen dan fungsi bersama, **belum ada fitur dan belum ada database**.

**Baca:** `ARCHITECTURE.md` bagian 3 (struktur folder), 4 (alur data), 8 (komponen UI bersama, 8.1 tema, 8.2 ikon modal konfirmasi, 8.3 password, 8.4 data-table). Serta `PRD.md` bagian 5 (Tampilan) dan 6.2 (konvensi).

**Kerjakan:**
1. **`lib/`:** format rupiah, tanggal, dan angka, serta **fungsi `password-strength`** (fungsi murni: menerima password dan username, mengembalikan tingkat Lemah, Sedang, atau Kuat beserta status tiap syarat sesuai PRD bagian 5), serta pemanggil API dasar dengan bentuk error seragam (pesan umum dan pesan per isian). Atur **bawaan QueryClient** di router dan `createRootRouteWithContext` (context berisi `queryClient`; `session` diisi di Tahap 2).
2. **Tema daisyUI** persis sesuai `ARCHITECTURE.md` bagian 8.1 (periksa dulu apakah sudah ada di CSS utama; jangan menimpa jika sudah sama). **Toggle dark mode** yang ringkas di navbar **dan** di sidebar.
3. **Layout responsive:** navbar di atas dan sidebar untuk navigasi, nyaman di HP dan desktop. Isi menu cukup kerangka dulu.
4. **`Modal` reusable:** di HP muncul dari bawah, di desktop di tengah. **`Confirm`** memakai modal yang sama, **selalu di tengah**, dengan **ikon dan warna sesuai kondisi** (peringatan, bahaya, informasi, konfirmasi biasa) lewat satu properti, sesuai bagian 8.2.
5. **Form fields reusable** yang tersambung ke TanStack React Form + Valibot: teks, password, angka, rupiah, nomor telepon, pilihan, dan tanggal. Kolom **password** memiliki **indikator kekuatan** dan **popover daftar syarat** (merah jika belum terpenuhi, hijau jika terpenuhi) sesuai `ARCHITECTURE.md` bagian 8.3. Pesan error memakai Bahasa Indonesia dari skema Valibot. Siapkan pola **satu form untuk tambah dan edit** (kosong saat tambah, terisi saat edit).
6. **`page-header` dan `header-button`.**
7. **`empty-state`** (ikon lucide-react, judul, penjelasan singkat, tombol langkah berikutnya bila ada) dan **skeleton** (komponen skeleton daisyUI, varian baris tabel, kartu, dan form).
8. **`DataTable` reusable** dengan TanStack React Table sesuai `ARCHITECTURE.md` bagian 8.4: `DataTable` (mode server-side; tabel di desktop, kartu di HP), `DataTablePagination` (20 baris per halaman), `DataTableSearch` (dengan jeda ketik), `DataTableToolbar`, `DataTableStates` (skeleton, empty-state, dan error), dan `cells` (rupiah, tanggal, badge status, angka dengan satuan, aksi baris). Pencarian, halaman, dan filter dibaca dari parameter URL yang divalidasi dengan Valibot (`validateSearch`).
9. **Halaman uji sementara** `/uji-komponen` (hanya aktif saat pengembangan) untuk melihat semua komponen di mode terang dan gelap, HP dan desktop (termasuk `DataTable` dengan data tiruan dalam keadaan memuat, kosong, error, dan berisi). Akan dihapus di Tahap 8.

**Jangan:** membuat tabel database, login, atau halaman fitur.

**Selesai jika:** semua komponen tampil benar di halaman uji, di mode terang dan gelap, di lebar HP dan desktop. Tidak ada warna tetap (hanya token daisyUI). Modal muncul dari bawah di HP dan di tengah di desktop, `Confirm` selalu di tengah dan ikonnya berganti sesuai kondisi. Toggle dark mode ada di navbar dan sidebar. Indikator password menampilkan Lemah, Sedang, atau Kuat, dan popover syarat berubah merah atau hijau saat mengetik. `DataTable` tampil sebagai tabel di desktop dan kartu di HP, lengkap dengan skeleton, empty-state, dan tampilan error.

---

## TAHAP 2: Database, Login, dan Peran

**Tujuan:** database lengkap, login username dan password, serta peran admin dan kasir.

**Baca:** `ARCHITECTURE.md` bagian 4, 5 (model data), 6, 7 (autentikasi), 9 (konfigurasi). Serta `PRD.md` bagian 2, 3.1, dan 5.

**Kerjakan:**
1. **Minta Project Owner** alamat koneksi database Supabase (PostgreSQL) dan cara mengisinya ke `.env`. Jangan meminta ditempel di chat.
2. **Skema Drizzle** sesuai `ARCHITECTURE.md` bagian 5: barang, barang masuk, pembeli, transaksi, isi transaksi, pembayaran utang, pengaturan, dan tabel milik Better Auth (pengguna dengan username, peran admin atau kasir, dan status aktif atau nonaktif). Uang **bilangan bulat rupiah**. **Stok tidak boleh negatif** (pengaman di database). Satuan hanya kg, butir, rak, pcs, karung. **Tidak ada kolom harga beli.** Nomor telepon pembeli opsional.
3. **Migrasi pertama** dan jalankan ke database pengembangan.
4. **Better Auth:** login username + password. Tidak ada pendaftaran mandiri. Akun nonaktif **ditolak saat login** dan sesi yang sedang aktif dicabut. Kasir tidak bisa mengganti password sendiri.
5. **`seed`:** membuat akun admin (username dan password dari environment variables) dan pengaturan awal (nama aplikasi **Kasiar**, batas jumlah kasir **1**). Jangan mencetak password di log. Password admin diperiksa aturan password yang sama (tidak boleh Lemah).
6. **Session ke router context:** diisi di `beforeLoad` root. Halaman selain login mengalihkan ke login jika tidak ada sesi. Route khusus admin menolak selain admin.
7. **Hono** dipasang di dalam proyek Start (permintaan `/api/*`), dengan middleware **wajib login** dan **wajib admin**. Pengecekan peran dilakukan **di server**.
8. **Halaman login** dengan form reusable, pesan error Indonesia, dan **logout**. Form login **tidak** memeriksa kekuatan password. Nama aplikasi **dibaca dari pengaturan**, tidak ditulis tetap di kode.

**Jangan:** halaman barang, barang masuk, kasir, utang, akun kasir, dan pengaturan (tahap berikutnya).

**Selesai jika:** admin bisa login dan logout. Login salah menampilkan pesan Indonesia. Membuka halaman terlindungi tanpa login diarahkan ke login. Pengecekan peran terbukti di server. Tidak ada rahasia di kode. Catatan: peran kasir baru bisa diuji di Tahap 3.

---

## TAHAP 3: Admin (Akun Kasir dan Pengaturan)

**Tujuan:** admin mengelola akun kasir dan pengaturan aplikasi.

**Baca:** `PRD.md` bagian 3.5, 3.6, 4.1 (F dan G), 5 (validasi). `ARCHITECTURE.md` bagian 6 dan 7.

**Kerjakan:**
1. **Akun Kasir:** daftar akun memakai `DataTable` (parameter URL `q`, `halaman`, dan filter `status`: aktif, nonaktif, atau semua; kolom di `columns.tsx`) dengan status aktif atau nonaktif, tambah akun (username, password), ubah akun (username atau password), **nonaktifkan** (memakai `Confirm`) dan **aktifkan kembali**. Username tidak boleh kembar. Pembuatan akun baru dan pengaktifan kembali **ditolak jika jumlah kasir aktif sudah mencapai batas** (akun nonaktif tidak dihitung). Kolom password memakai indikator kekuatan dan popover syarat, dan **password Lemah ditolak** di layar dan di server, juga saat mengubah password kasir.
2. **Pengaturan:** ubah **nama aplikasi** dan **batas jumlah akun kasir**. Perubahan nama langsung terlihat di navbar dan halaman login.
3. **Belum diputuskan:** apa yang terjadi jika batas diturunkan di bawah jumlah akun aktif yang ada. **Berhenti dan tanyakan Project Owner sebelum mengerjakan bagian ini.**
4. Menu **Akun Kasir** dan **Pengaturan** hanya tampil untuk admin, dan **ditolak di server** untuk kasir.
5. Per fitur: query dan mutation lewat folder `queries`, skema Valibot, satu form untuk tambah dan edit di dalam `Modal`, `empty-state`, skeleton, dan `header-button`. Tampilkan toast atau pesan sukses setelah menyimpan.

**Jangan:** barang, barang masuk, kasir, dan utang.

**Selesai jika:** admin membuat akun kasir lalu **login sebagai kasir** berhasil. Kasir tidak bisa membuka halaman admin (diuji di server, bukan hanya menu tersembunyi). Akun nonaktif tidak bisa login dan bisa diaktifkan kembali. Batas jumlah kasir aktif ditegakkan. Password Lemah ditolak di layar dan di server.

---

## TAHAP 4: Data Barang

**Tujuan:** mengelola daftar barang.

**Baca:** `PRD.md` bagian 4.1 (B) dan 5. `ARCHITECTURE.md` bagian 5 dan 6.

**Kerjakan:**
1. **Daftar barang** memakai `DataTable` (tabel di desktop, kartu di HP; parameter URL `q` dan `halaman`) berisi nama, satuan, harga jual, dan stok saat ini.
2. **Tambah, ubah, dan hapus barang** (satu form untuk tambah dan edit di dalam `Modal`; hapus memakai `Confirm` ikon bahaya). Data per barang: nama, satuan (kg, butir, rak, pcs, karung), dan harga jual. **Harga beli tidak dicatat dan tidak ditampilkan.**
3. Setiap ukuran karung (50, 25, 10, 5 kg) adalah **barang terpisah**. Rak dan butir juga barang terpisah. **Tidak ada konversi stok otomatis.**
4. Skema Valibot, query, dan mutation lewat folder `queries`. Bisa dipakai kasir maupun admin.

**Belum diputuskan (tanyakan Project Owner sebelum mengerjakan):** (a) bagaimana stok awal barang baru diisi, dan (b) apa yang terjadi jika barang yang sudah punya riwayat transaksi atau barang masuk dihapus.

**Jangan:** barang masuk, kasir, dan utang.

**Selesai jika:** barang bisa ditambah, dilihat, diubah, dan dihapus sesuai keputusan Project Owner. Tidak ada kolom atau tampilan harga beli. Stok tidak bisa diubah menjadi negatif.

---

## TAHAP 5: Barang Masuk

**Tujuan:** mencatat barang masuk yang menambah stok. Ini masalah utama Project Owner (sering lupa mencatat).

**Baca:** `PRD.md` bagian 3.2, 4.1 (C), 5. `ARCHITECTURE.md` bagian 5 dan 6.

**Kerjakan:**
1. **Form barang masuk:** pilih barang, jumlah, dan tanggal (isi bawaan hari ini). Jika barang belum ada, pengguna bisa menambah barang baru dari form ini (memakai form barang dari Tahap 4).
2. **Simpan atomik:** catatan barang masuk dan penambahan stok berhasil bersamaan atau batal bersamaan. Server memvalidasi ulang (jumlah lebih dari nol).
3. Setelah tersimpan: pesan sukses, form kembali ke nilai awal, dan data barang serta stok dimuat ulang.
4. **Daftar riwayat barang masuk** memakai `DataTable` (parameter URL `q` untuk nama barang dan `halaman`), terbaru dulu.

**Belum diputuskan (tanyakan Project Owner sebelum mengerjakan):** apakah jumlah boleh berupa angka desimal (misalnya untuk kg eceran) atau hanya bilangan bulat.

**Jangan:** kasir dan utang.

**Selesai jika:** mencatat barang masuk menambah stok di daftar barang. Gagal di tengah jalan tidak meninggalkan stok setengah berubah. Jumlah nol atau negatif ditolak di layar dan di server.

---

## TAHAP 6: Kasir (Penjualan)

**Tujuan:** melayani penjualan, mengurangi stok, dan mencatat utang bila pembayaran dipilih Utang.

**Baca:** `PRD.md` bagian 3.3, 4.1 (D), 5. `ARCHITECTURE.md` bagian 5, 6, 8 (modal konfirmasi dan peringatan stok).

**Kerjakan:**
1. **Halaman kasir:** pilih barang dan jumlah, keranjang disimpan di state browser (tanpa pustaka baru), total dihitung otomatis. Item bisa dihapus dari keranjang.
2. **Cara bayar:** **Lunas** atau **Utang**. Jika Utang, **nama pembeli wajib** (pilih yang sudah ada atau tambah baru, nomor telepon opsional).
3. **Peringatan stok:** jika jumlah melebihi stok (termasuk stok nol), tampilkan **modal `Confirm` ikon peringatan** berisi nama barang dan stok yang tersedia, dengan hanya tombol untuk menutup. Penjualan barang itu **diblokir** sampai jumlah disesuaikan. API juga menolaknya.
4. **Simpan transaksi atomik** di server: periksa stok **semua** barang cukup, simpan transaksi dan isinya, kurangi stok. **Harga selalu diambil dari database**, bukan dari kiriman layar, dan harga saat transaksi disimpan di isi transaksi.
5. Setelah sukses: keranjang dikosongkan, pesan sukses tampil, dan data barang dimuat ulang.
6. **Riwayat transaksi** memakai `DataTable` (parameter URL `halaman`), terbaru dulu.

**Jangan:** pelunasan utang (Tahap 7) dan fitur masa depan (struk, barcode, dan lainnya).

**Selesai jika:** penjualan Lunas dan penjualan Utang tersimpan benar, stok berkurang, dan stok tidak pernah negatif. Mengirim harga palsu dari luar tidak berpengaruh. Gagal di tengah jalan tidak menyisakan data setengah jadi. Transaksi tidak tersimpan dua kali saat tombol ditekan berulang.

---

## TAHAP 7: Utang dan Pelunasan

**Tujuan:** melihat utang per pembeli dan mencatat pembayaran.

**Baca:** `PRD.md` bagian 3.4, 4.1 (E), 5. `ARCHITECTURE.md` bagian 5 dan 6.

**Kerjakan:**
1. **Daftar utang** memakai `DataTable` (parameter URL `q` untuk nama pembeli, `halaman`, dan filter `status`: belum lunas sebagai bawaan, atau semua): pembeli yang berutang beserta total sisa utangnya. Sisa utang **dihitung dari catatan** (transaksi utang dikurangi pembayaran), bukan diketik.
2. **Rincian per pembeli** (parameter URL `pembeli`): tanggal dan barang yang diutang, serta riwayat pembayarannya.
3. **Catat pembayaran** (boleh dicicil) dengan field rupiah. **Tidak boleh melebihi sisa utang**, ditolak di layar dan di server. Simpan atomik. Sisa 0 berarti status **Lunas**.
4. Pesan sukses, skema Valibot, query dan mutation lewat folder `queries`, `empty-state`, dan skeleton.

**Jangan:** pengingat WhatsApp, dan fitur masa depan lain.

**Selesai jika:** utang dari Tahap 6 muncul atas nama pembeli yang benar. Pembayaran mengurangi sisa dan menjadi Lunas saat 0. Pembayaran yang melebihi sisa ditolak.

---

## TAHAP 8: Pemeriksaan Akhir dan Persiapan Penayangan

**Tujuan:** merapikan, menguji menyeluruh, dan menyiapkan penayangan.

**Baca:** seluruh `PRD.md`, `ARCHITECTURE.md` bagian 7, 9, 10, dan seluruh `AGENTS.md`.

**Kerjakan:**
1. Hapus atau nonaktifkan halaman `/uji-komponen` di produksi.
2. **Uji alur lengkap** dan laporkan hasilnya satu per satu: seed membuat admin, admin membuat kasir, kasir login, tambah barang, catat barang masuk, jual (Lunas dan Utang), peringatan stok, bayar utang, nonaktifkan dan aktifkan kembali akun, serta penolakan password Lemah.
3. Periksa semua halaman di **mode terang dan gelap**, **HP dan desktop**, serta kondisi memuat, kosong, dan error. Pastikan pencarian, filter, dan halaman di setiap daftar bertahan saat halaman disegarkan.
4. **Keamanan:** peran dicek di server, tidak ada rahasia di kode atau riwayat commit, `.env` tidak ikut commit, akun nonaktif tidak bisa masuk.
5. Periksa seluruh aturan di `AGENTS.md` (Aturan Bisnis dan Konvensi Kode) dan perbaiki yang belum terpenuhi.
6. Perbarui `README.md`: cara menjalankan, cara mengisi `.env`, dan cara membuat akun admin lewat seed.
7. **Persiapan Vercel:** daftar environment variables yang harus diisi, alamat koneksi database Supabase yang cocok untuk serverless (pooler), wilayah server dan database yang berdekatan (dekat Indonesia), dan langkah menghubungkan GitHub ke Vercel. **Jangan menayangkan sendiri.** Ingatkan Project Owner soal ketentuan komersial paket gratis Vercel dan batas paket gratis Supabase.

**Jangan:** menambah fitur baru.

**Selesai jika:** semua uji alur lulus, build produksi berhasil, aturan `AGENTS.md` terpenuhi, dan semua sudah di-push ke GitHub.

---

## PROMPT TAMBAHAN: Data-Table Reusable (pakai jika Tahap 1 sudah dikerjakan sebelum data-table ditambahkan)

Dokumen sudah diperbarui: `ARCHITECTURE.md` bagian 8.4 (Data-Table Reusable), `PRD.md`, dan `AGENTS.md`. Ambil perubahan terbaru (*pull*) lalu baca ulang ketiganya.

**Tujuan:** menambahkan `DataTable` reusable yang dipakai semua halaman daftar.

**Kerjakan:**
1. Periksa dulu apakah sudah ada komponen tabel atau daftar di project. Jika ada, **ubah yang ada**, jangan membuat duplikat.
2. Bangun komponen di `components/organisms/data-table/` sesuai bagian 8.4: `DataTable` (mode server-side; tabel di desktop, kartu di HP), `DataTablePagination` (20 baris per halaman), `DataTableSearch` (dengan jeda ketik), `DataTableToolbar`, `DataTableStates` (skeleton, empty-state dengan dua pesan yaitu belum ada data dan hasil pencarian kosong, serta tampilan error dengan tombol coba lagi), dan `cells` (rupiah, tanggal, badge status, angka dengan satuan, aksi baris).
3. Pencarian (`q`), `halaman`, dan filter dibaca dari parameter URL yang divalidasi dengan Valibot lewat `validateSearch`. Mengubah pencarian atau filter mengembalikan ke halaman 1.
4. Komponen tidak memanggil server. Data datang dari folder `queries`, dan setelah mutation berhasil daftar dimuat ulang.
5. Tambahkan contoh `DataTable` dengan data tiruan di halaman `/uji-komponen` (jika masih ada) dalam keadaan memuat, kosong, error, dan berisi.
6. **Jika halaman daftar dari tahap lain sudah dibuat** (Akun Kasir, Barang, Riwayat Barang Masuk, Riwayat Transaksi, Utang), ubah agar memakai `DataTable` dengan parameter URL sesuai tabel di bagian 8.4. Kolom didefinisikan di `columns.tsx` tiap fitur.

**Jangan:** menambah fitur baru, menambah pustaka, atau mengubah aturan bisnis.

**Selesai jika:** `DataTable` tampil sebagai tabel di desktop dan kartu di HP, di mode terang dan gelap, tanpa warna tetap. Pencarian, filter, dan halaman bertahan saat halaman disegarkan. Skeleton, empty-state, dan error tampil benar. Tidak ada tabel buatan sendiri yang tersisa di halaman daftar.

Akhiri dengan pemeriksaan tipe dan build, commit, push, dan laporan singkat berbahasa sederhana (apa yang jadi, cara mencobanya, hal yang butuh keputusan).

---

## PROMPT PERBAIKAN (pakai bila ada masalah)

Ada masalah di aplikasi. Jelaskan dengan bahasa sederhana.

- **Yang saya lakukan:** [langkah yang dicoba]
- **Yang saya harapkan:** [hasil yang diharapkan]
- **Yang terjadi:** [hasil sebenarnya, tempel pesan error jika ada]
- **Di perangkat:** [HP atau desktop, mode terang atau gelap]

Cari **penyebab sebenarnya** dulu dan jelaskan sebelum mengubah kode. Perbaiki **hanya masalah ini**, jangan menyentuh bagian lain. Pastikan aturan di `AGENTS.md` tetap terpenuhi, lalu jalankan pemeriksaan tipe dan build, commit, dan push. Laporkan apa yang diubah dan cara mencobanya.
