# ARCHITECTURE: Aplikasi Web Pencatatan Stok Sembako

Dokumen ini menjelaskan rancangan teknis berdasarkan `PRD.md`. Fitur yang dikerjakan hanya fitur MVP di PRD bagian 4.1. Bagian bertanda `[...]` belum diputuskan dan tidak boleh diisi dengan tebakan.

## 1. Gambaran Umum

Satu proyek TanStack Start yang berisi tampilan (React dengan Redact) dan sisi server. API dibuat dengan Hono dan dipasang di dalam proyek yang sama. Data disimpan di PostgreSQL (Supabase) lewat Drizzle. Login ditangani Better Auth. Nama aplikasi dibaca dari pengaturan di database, bukan ditulis tetap di kode.

```
Browser (React / Redact)
   |  React Query (queries + mutations)
   v
Routes TanStack Start  --->  Hono API (/api/*)  --->  Drizzle  --->  PostgreSQL (Supabase)
   ^                              |
   |                              +--> Better Auth (sesi login)
   +--- context root: session + queryClient
```

Seluruh aplikasi di-host di Vercel (paket gratis).

## 2. Tech-Stack

| Lapisan | Teknologi |
|---|---|
| Kerangka aplikasi | TanStack React Start |
| Mesin tampilan | TanStack Redact |
| Form dan validasi | TanStack React Form + Valibot |
| Tabel | TanStack React Table |
| Data fetching | TanStack React Query |
| Grafik (bukan MVP) | TanStack Charts |
| Styling | Tailwind CSS + daisyUI |
| Ikon | lucide-react |
| Autentikasi | Better Auth |
| API | Hono (di dalam proyek Start) |
| ORM dan migrasi | Drizzle |
| Database | PostgreSQL di Supabase (hanya sebagai database) |
| Hosting | Vercel |

Catatan:
- Redact masih versi 0. Ikuti panduan setup Redact untuk TanStack Start di https://tanstack.com/redact/latest. Situs tersebut menyebut dependensi server perlu dibundel agar memakai runtime yang sama dengan aplikasi. Jika ada pustaka yang tidak cocok, laporkan ke Project Owner.
- Supabase **tidak** dipakai untuk login. Login memakai Better Auth.

## 3. Struktur Folder (Usulan)

Komponen memakai pola atomic dengan nama semantik. Struktur di bawah sudah disetujui Project Owner.

```
src/
  routes/                 # halaman (TanStack Start). Hanya menyusun tampilan,
                          # data diambil lewat folder queries
  queries/                # SATU-SATUNYA pintu akses data untuk routes
    products.ts           # query + mutation barang
    stock-entries.ts      # barang masuk
    sales.ts              # transaksi kasir
    customers.ts          # pembeli
    debts.ts              # utang dan pembayaran utang
    users.ts              # akun kasir (hanya admin)
    settings.ts           # pengaturan aplikasi (hanya admin yang mengubah)
  components/
    atoms/                # tombol, ikon, badge, input dasar, skeleton
    molecules/            # label + field, page-header, header-button, empty-state
    organisms/            # form barang, data-table, keranjang kasir, modal
    templates/            # kerangka halaman
  server/
    api/                  # aplikasi Hono (route per fitur)
    db/
      schema/             # definisi tabel Drizzle
      migrations/         # hasil migrasi
      seed/               # skrip pembuat akun admin pertama
    auth/                 # konfigurasi Better Auth
  validators/             # skema Valibot (dipakai form dan API)
  lib/                    # util umum (format rupiah, tanggal, kekuatan password)
```

## 4. Alur Data

1. **Router root** dibuat dengan `createRootRouteWithContext`. Context-nya berisi dua hal: **session** (data login) dan **queryClient** (pengelola cache React Query). Semua halaman mengakses keduanya dari context ini.
2. **Routes tidak memanggil server langsung.** Routes hanya memakai fungsi dari folder `queries` (query untuk membaca, mutation untuk menyimpan/ubah/hapus).
3. **Folder `queries`** memanggil Hono API. Setelah mutation berhasil, cache terkait di-invalidate agar daftar ikut diperbarui.
4. **Hono API** memeriksa sesi login, memvalidasi input dengan skema Valibot, lalu memanggil Drizzle.
5. **Skema Valibot yang sama** dipakai di form (sisi browser) dan di API (sisi server) agar aturan validasi tidak berbeda.

## 5. Model Data (Usulan)

Tabel akun dan sesi dikelola oleh Better Auth, termasuk username, password (disimpan aman), peran (admin atau kasir), dan status (aktif atau nonaktif). Tabel aplikasi:

| Tabel | Isi utama |
|---|---|
| products (barang) | nama, satuan (kg, butir, rak, pcs, karung), harga jual, stok saat ini. Tiap ukuran karung adalah barang terpisah, begitu pula rak dan butir. Tidak ada konversi stok antar barang. Harga beli tidak dicatat. |
| stock_entries (barang masuk) | product, jumlah, tanggal, dicatat oleh |
| customers (pembeli) | nama, nomor telepon (opsional) |
| sales (transaksi) | tanggal, total, status bayar (lunas/utang), customer (wajib jika utang), dicatat oleh |
| sale_items (isi transaksi) | sale, product, jumlah, harga saat transaksi |
| debt_payments (pembayaran utang) | customer, jumlah dibayar, tanggal, dicatat oleh |
| settings (pengaturan) | nama aplikasi (nilai awal: Kasiar), batas jumlah akun kasir (nilai awal: 1). Hanya satu baris. |

Keputusan yang disarankan:
- Simpan uang sebagai **bilangan bulat dalam rupiah**, bukan angka desimal, agar tidak ada selisih pembulatan.
- Harga per barang disalin ke `sale_items` saat transaksi, supaya perubahan harga di kemudian hari tidak mengubah riwayat.
- Sisa utang **dihitung** dari total transaksi berstatus utang dikurangi total `debt_payments`, bukan disimpan sebagai angka terpisah.

## 6. Aturan Bisnis di Sisi Server

Aturan berikut harus ditegakkan di Hono API (bukan hanya di form):

- Barang masuk disimpan: stok bertambah sejumlah barang yang masuk.
- Transaksi disimpan: stok tiap barang berkurang sejumlah yang dibeli.
- Perubahan stok dan pencatatan transaksi/barang masuk dilakukan dalam **satu transaksi database**, sehingga tidak ada kondisi setengah tersimpan.
- Jumlah harus lebih dari nol.
- Penjualan yang melebihi stok (termasuk stok nol) **ditolak** oleh API (tidak boleh dilanjutkan) dan memicu **peringatan** ke kasir. API mengembalikan informasi stok yang tersedia agar form bisa menampilkan peringatan.
- Hanya admin yang boleh membuat, mengubah, dan menonaktifkan akun kasir.
- Akun nonaktif ditolak saat login (sesi yang sedang aktif juga dicabut). Akun tidak dihapus agar riwayat transaksi tetap utuh.
- Batas jumlah kasir hanya menghitung akun kasir **aktif**. Pembuatan akun kasir baru dan pengaktifan kembali akun nonaktif ditolak jika batas sudah tercapai. [Perilaku saat batas diturunkan di bawah jumlah akun aktif yang ada: belum ditentukan. Agent wajib bertanya kepada Project Owner saat mengerjakan bagian ini]
- Hanya admin yang boleh mengubah pengaturan (nama aplikasi dan batas jumlah kasir).
- Password baru atau yang diubah (akun kasir dan seed) ditolak jika tingkatnya Lemah. Pemeriksaan diulang di server.
- Pembayaran utang tidak boleh melebihi sisa utang.
- Transaksi berstatus utang wajib punya pembeli.
- Semua endpoint selain login memerlukan sesi yang valid.

## 7. Autentikasi

- Better Auth mengelola akun dan sesi dengan login **username dan password**. Ikuti dokumentasi resmi Better Auth untuk dukungan username.
- Tidak ada pendaftaran mandiri. Akun kasir dibuat, diubah, dan dinonaktifkan oleh **admin** (pemilik toko).
- Akun admin pertama dibuat lewat **seed**: skrip database yang dijalankan sekali oleh developer. Username dan password awal admin tidak ditulis di repositori, tetapi dibaca dari environment variables. Seed juga mengisi pengaturan awal: nama aplikasi Kasiar dan batas kasir 1.
- Sesi dibaca di root router dan dibagikan lewat context.
- Kekuatan password dinilai oleh fungsi murni di `lib/` yang dipakai bersama oleh form (indikator dan popover), server (menolak password Lemah), dan seed. Aturannya ada di PRD bagian 5 (Aturan password). Form login tidak memeriksanya.
- Halaman selain login memerlukan sesi. Pengguna tanpa sesi diarahkan ke halaman login.
- Dua peran: **admin** dan **kasir**. Menu dan endpoint **Akun Kasir** hanya untuk admin, diperiksa di sisi server. Admin juga boleh memakai fitur kasir dan dapat mengaktifkan kembali akun yang nonaktif. Kasir tidak bisa mengganti password sendiri, hanya admin yang bisa mengubahnya.

## 8. Komponen UI Bersama

| Komponen | Perilaku |
|---|---|
| Modal | Satu komponen. Di HP muncul dari bawah (bottom), di desktop di tengah (middle). |
| Modal konfirmasi | Memakai modal yang sama, selalu di tengah di semua ukuran layar. Dipakai untuk konfirmasi aksi dan peringatan stok. Menampilkan ikon sesuai kondisi (lihat 8.2). |
| Form fields | Satu set kolom isian yang dipakai ulang di semua form. Jenis: teks, password, angka, rupiah, nomor telepon, pilihan, dan tanggal. |
| Indikator kekuatan password | Bagian dari kolom password: bar bertingkat dan teks Lemah, Sedang, atau Kuat, berwarna token tema. Lihat 8.3. |
| Popover syarat password | Daftar syarat melayang di atas isian, merah jika belum terpenuhi dan hijau jika terpenuhi. Lihat 8.3. |
| Data-table | Satu komponen daftar untuk semua halaman: tabel di desktop, kartu di HP, pencarian dan halaman di URL. Lihat 8.4. |
| Form tambah/edit | Satu form untuk tambah dan edit. Kosong saat tambah, terisi saat edit. |
| page-header | Judul halaman yang seragam. |
| header-button | Tombol aksi utama halaman di dalam page-header (misalnya Tambah Barang, Catat Barang Masuk, Tambah Kasir, Simpan di Pengaturan). |
| Dark mode | Didukung lewat daisyUI, dengan toggle ringkas di navbar dan di sidebar. |
| Layout | Responsive (HP dan komputer). Navbar di atas dan sidebar untuk navigasi. Menu Akun Kasir dan Pengaturan hanya tampil untuk admin. |
| Peringatan stok | Ditampilkan di halaman Kasir saat jumlah melebihi stok, memakai modal konfirmasi (di tengah layar) berisi nama barang dan stok yang tersedia. Karena penjualan diblokir, hanya ada tombol untuk menutup. |
| Empty-state | Komponen reusable untuk daftar atau tabel kosong: ikon (lucide-react), judul, penjelasan singkat, dan tombol langkah berikutnya bila ada. |
| Loading-state | Skeleton (komponen skeleton daisyUI) untuk tabel, daftar, dan form saat data dimuat, dipicu oleh status pending React Query. |

### 8.1 Tema daisyUI

Warna dan gaya memakai dua tema daisyUI berikut, ditempatkan di file CSS utama Tailwind. Tema **light** menjadi default, tema **dark** dipakai untuk mode gelap (dan mengikuti preferensi sistem lewat `prefersdark`). Toggle di navbar dan sidebar mengalihkan antara keduanya. Jangan mengubah nilai warna atau menambah tema lain tanpa persetujuan Project Owner.

```css
@plugin "daisyui/theme" {
  name: "light";
  default: true;
  color-scheme: light;
  --color-base-100: oklch(100% 0 0);
  --color-base-200: oklch(98.5% 0.002 247);
  --color-base-300: oklch(93% 0.006 250);
  --color-base-content: oklch(27% 0.03 257);
  --color-primary: oklch(54% 0.21 262);
  --color-primary-content: oklch(98% 0.01 262);
  --color-secondary: oklch(55% 0.03 257);
  --color-secondary-content: oklch(98% 0.005 257);
  --color-accent: oklch(62% 0.17 255);
  --color-accent-content: oklch(98% 0.01 255);
  --color-neutral: oklch(37% 0.03 257);
  --color-neutral-content: oklch(98% 0.005 257);
  --color-info: oklch(62% 0.19 245);
  --color-info-content: oklch(98% 0.01 245);
  --color-success: oklch(64% 0.17 155);
  --color-success-content: oklch(98% 0.02 155);
  --color-warning: oklch(80% 0.16 80);
  --color-warning-content: oklch(28% 0.07 80);
  --color-error: oklch(60% 0.22 25);
  --color-error-content: oklch(98% 0.01 25);
  --radius-selector: 0.5rem;
  --radius-field: 0.5rem;
  --radius-box: 0.75rem;
  --size-selector: 0.25rem;
  --size-field: 0.25rem;
  --border: 1px;
  --depth: 0;
  --noise: 0;
}

@plugin "daisyui/theme" {
  name: "dark";
  prefersdark: true;
  color-scheme: dark;
  --color-base-100: oklch(22% 0.015 257);
  --color-base-200: oklch(17% 0.015 257);
  --color-base-300: oklch(29% 0.02 257);
  --color-base-content: oklch(92% 0.01 257);
  --color-primary: oklch(68% 0.19 262);
  --color-primary-content: oklch(98% 0.01 262);
  --color-secondary: oklch(70% 0.03 257);
  --color-secondary-content: oklch(98% 0.005 257);
  --color-accent: oklch(74% 0.16 255);
  --color-accent-content: oklch(15% 0.04 255);
  --color-neutral: oklch(45% 0.03 257);
  --color-neutral-content: oklch(95% 0.005 257);
  --color-info: oklch(72% 0.16 245);
  --color-info-content: oklch(18% 0.03 245);
  --color-success: oklch(72% 0.16 155);
  --color-success-content: oklch(18% 0.04 155);
  --color-warning: oklch(82% 0.16 80);
  --color-warning-content: oklch(22% 0.07 80);
  --color-error: oklch(70% 0.2 25);
  --color-error-content: oklch(98% 0.01 25);
  --radius-selector: 0.5rem;
  --radius-field: 0.5rem;
  --radius-box: 0.75rem;
  --size-selector: 0.25rem;
  --size-field: 0.25rem;
  --border: 1px;
  --depth: 0;
  --noise: 0;
}
```

### 8.2 Ikon Modal Konfirmasi

Modal konfirmasi menampilkan ikon di bagian atas yang menyesuaikan kondisi. Kondisi dikirim lewat satu properti (variant) pada komponen modal konfirmasi, tidak ditulis ulang di tiap halaman. Warna ikon mengikuti warna tema.

| Kondisi | Contoh pemakaian | Ikon (lucide-react) | Warna tema |
|---|---|---|---|
| Peringatan | Stok tidak cukup, menonaktifkan akun | Segitiga peringatan (TriangleAlert) | warning |
| Bahaya | Menghapus data | Tempat sampah (Trash2) | error |
| Informasi | Pesan netral | Info | info |
| Konfirmasi biasa | Pertanyaan "lanjutkan?" | Tanda tanya (CircleHelp) | primary |

Nama ikon mengikuti versi lucide-react yang terpasang. Jika nama berubah, pilih ikon yang setara.

### 8.3 Indikator dan Popover Password

Kolom password (di form akun kasir) menampilkan indikator kekuatan dan popover syarat. Aturan lengkapnya ada di PRD bagian 5 (Aturan password). Penilaian dilakukan oleh satu fungsi murni di `lib/` (menerima password dan username, mengembalikan tingkat Lemah, Sedang, atau Kuat serta status tiap syarat). Fungsi yang sama dipakai oleh form, server, dan seed.

**Indikator kekuatan:** bar bertingkat dan teks **Lemah**, **Sedang**, atau **Kuat**, berwarna token tema (error, warning, success). Tampil saat pengguna mulai mengetik.

**Popover syarat:** daftar melayang di atas isian, muncul saat isian difokuskan dan tertutup saat fokus pindah. Tiap syarat memakai ikon dan teks (tidak hanya warna): merah dengan ikon silang jika belum terpenuhi, hijau dengan ikon centang jika terpenuhi.

| Label di popover | Jenis |
|---|---|
| Minimal 8 karakter | Wajib |
| Tidak sama dengan atau mengandung username | Wajib |
| Kombinasi huruf besar dan huruf kecil | Disarankan |
| Mengandung angka | Disarankan |
| Mengandung simbol | Disarankan |
| 12 karakter atau lebih | Disarankan |

Form login tidak menampilkan indikator maupun popover.

### 8.4 Data-Table Reusable

Satu komponen `DataTable` (organism) dipakai oleh **semua halaman daftar**. Dibangun di atas TanStack React Table. Halaman hanya mendefinisikan **kolom** (di file `columns.tsx` pada folder fitur itu) dan **sumber data** (dari folder `queries`). Jangan membuat tabel sendiri per halaman.

| Bagian | Fungsi |
|---|---|
| `DataTable` | Mode server-side (pembagian halaman dan pencarian dikerjakan server). Tampil sebagai **tabel di desktop** dan **kartu di HP**. |
| `DataTablePagination` | Kontrol halaman: sebelumnya, berikutnya, nomor halaman, dan total data. |
| `DataTableSearch` | Kolom pencarian dengan jeda ketik (debounce) agar server tidak dipanggil di setiap ketukan. |
| `DataTableToolbar` | Wadah di atas daftar: pencarian, filter (bila ada), dan aksi tambahan. |
| `DataTableStates` | Skeleton saat memuat, empty-state saat kosong, dan tampilan error dengan tombol coba lagi. |
| `cells` | Sel siap pakai: rupiah, tanggal, badge status (aktif atau nonaktif, Lunas atau Utang), angka dengan satuan, dan aksi baris. |

**Aturan:**
- **Server-side:** server mengembalikan satu halaman data beserta total. Ukuran halaman **20 baris**.
- **State di URL:** pencarian (`q`), `halaman`, dan filter lain (misalnya `status`) disimpan sebagai parameter alamat dan divalidasi dengan skema Valibot lewat `validateSearch` TanStack Router. Nilainya bertahan saat halaman disegarkan. Mengubah pencarian atau filter mengembalikan ke halaman 1.
- **Data lewat `queries`:** komponen tidak memanggil server. Setelah mutation berhasil, daftar dimuat ulang.
- **Tampilan HP:** tiap baris menjadi kartu. Definisi kolom menandai kolom mana yang menjadi judul kartu dan nilai utama, detail lain tampil kecil di bawahnya, aksi di pojok kartu.
- **Keadaan:** memuat memakai skeleton (varian baris tabel di desktop dan kartu di HP). Kosong memakai empty-state dengan dua pesan berbeda: belum ada data (dengan tombol tambah bila relevan) dan hasil pencarian kosong. Gagal memakai tampilan error.
- Hanya token tema daisyUI, tanpa warna tetap.

**Parameter URL per halaman:**

| Halaman | Parameter |
|---|---|
| Akun Kasir | `q`, `halaman`, `status` (aktif, nonaktif, semua) |
| Barang | `q`, `halaman` |
| Riwayat Barang Masuk | `q` (nama barang), `halaman` |
| Riwayat Transaksi | `halaman` |
| Utang | `q` (nama pembeli), `halaman`, `status` (belum lunas sebagai bawaan, atau semua), `pembeli` (pembeli yang sedang dibuka) |

Filter lain hanya ditambah jika diminta Project Owner.

## 9. Konfigurasi dan Lingkungan

Variabel lingkungan (environment variables) yang dibutuhkan, diisi lewat pengaturan Vercel dan file lokal yang **tidak** masuk repositori:
- URL koneksi database Supabase (PostgreSQL)
- Kunci rahasia dan alamat dasar untuk Better Auth

Nama variabel pasti mengikuti dokumentasi Drizzle dan Better Auth. Rahasia tidak boleh ditulis di kode atau dokumen.

## 10. Deployment

- Hosting di Vercel (paket gratis). Ketentuan paket gratis Vercel untuk pemakaian komersial perlu dicek Project Owner sebelum dipakai di toko.
- Database di Supabase (paket gratis). Cek kuota dan kebijakan proyek tidak aktif di situs resmi Supabase.
- Migrasi database dijalankan lewat Drizzle sebelum rilis.

## 11. Di Luar Cakupan MVP

Cetak struk, pengingat WhatsApp, peringatan stok menipis, laporan dan grafik (TanStack Charts), hak akses lebih rinci selain admin dan kasir, barcode, data pemasok. Lihat PRD bagian 4.2.

## 12. Pertanyaan Terbuka

- [ ] Perilaku saat batas jumlah kasir diturunkan di bawah jumlah akun aktif yang ada
- [ ] Kecocokan seluruh pustaka dengan Redact (diuji saat setup)
