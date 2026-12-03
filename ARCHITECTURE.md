# ARCHITECTURE: Aplikasi Web Administrasi Guru

*Dokumen ini menjelaskan susunan teknis aplikasi. Sumber kebenaran fitur ada di `PRD.md`. Jika ada yang bertentangan, ikuti `PRD.md`. Bagian bertanda `[...]` belum diputuskan: jangan mengarang, tanyakan ke Project Owner.*

## 1. Gambaran Umum

Aplikasi web satu proyek yang terdiri dari tampilan (frontend), API (backend), dan database. Perkiraan pengguna sekitar 20 orang (termasuk siswa), jadi arsitektur sengaja dibuat sederhana dan bisa berjalan di layanan gratis.

```
Browser (HP / laptop)
   │
   ▼
TanStack Start (Router SSR + Redact)  ──►  Hono API  ──►  Drizzle  ──►  PostgreSQL (Supabase)
   │                                          │
   └── Better Auth (login & sesi) ◄───────────┘
```

> **Hono berjalan di dalam TanStack Start.** Frontend dan API berada dalam satu proyek dan satu deployment di Vercel. Cara pemasangan teknisnya ditentukan AI Builder, dengan syarat tidak ada server terpisah.

## 2. Tech-Stack

| Lapisan | Teknologi |
| --- | --- |
| Dasar aplikasi | TanStack Start + TanStack Redact |
| Routing dan SSR | TanStack Router (mode SSR) + TanStack React Router SSR Query |
| Data dari server | TanStack React Query |
| Form | TanStack React Form |
| Tabel | TanStack React Table |
| State bersama | TanStack React Store |
| Grafik | TanStack Charts |
| API | Hono |
| Validasi | Zod + @hono/zod-validator |
| Akses database | Drizzle |
| Database | PostgreSQL (Supabase, free tier) |
| Login | Better Auth |
| Tampilan | Tailwind CSS + DaisyUI |
| Ikon | Lucide |
| Hosting | Vercel (free tier) |

Aturan: tidak ada layanan berbayar tanpa persetujuan Project Owner.

## 3. Lapisan Aplikasi

### 3.1 Frontend
- Halaman dirender di server (SSR) lalu dilanjutkan di browser.
- Data diambil lewat React Query. Data awal halaman disiapkan di server lewat integrasi Router SSR Query.
- Form memakai React Form, tabel memakai React Table (dibungkus komponen Data table).
- Seluruh UI memakai komponen reusable (lihat bagian 7), bukan versi tersendiri di tiap halaman.

### 3.2 Backend (API)
- Hono menyediakan endpoint untuk semua operasi data.
- Setiap endpoint memeriksa: (1) apakah pengguna sudah login, (2) apakah perannya berhak, (3) apakah data yang diminta miliknya (misalnya guru hanya data kelas yang ia ampu).
- Setiap data masuk divalidasi dengan Zod sebelum diproses.
- Pembatasan akses **wajib** dilakukan di server. Menyembunyikan menu di layar saja tidak cukup.

### 3.3 Database
- PostgreSQL dengan Drizzle sebagai penghubung (ORM).
- Perubahan struktur tabel dilakukan lewat migrasi Drizzle, bukan diubah manual.
- Supabase hanya dipakai sebagai tempat PostgreSQL, **bukan** Supabase Auth.

## 4. Autentikasi dan Hak Akses

- Login ditangani **Better Auth**.
- Tabel `users` pada ERD **digabung** dengan tabel pengguna Better Auth. Hanya ada satu sistem akun. NIP dan peran menjadi kolom tambahan di tabel itu. Kata sandi dikelola Better Auth.
- **Tidak ada pendaftaran mandiri.** Akun Guru dan Siswa dibuat oleh Admin. Kata sandi dibuat lewat fitur **Generate** di sisi server (acak, memenuhi aturan kata sandi), ditampilkan ke Admin satu kali dengan tombol Salin, lalu disimpan terenkripsi lewat Better Auth. Reset kata sandi dilakukan Admin dengan generate ulang. `[Usulan, perlu konfirmasi]`
- Peran akun: admin, kepala_sekolah, guru, dan **siswa**. Admin dan Kepala Sekolah adalah dua peran terpisah.
- **Ganti kata sandi:** semua pengguna boleh mengganti kata sandi sendiri (`/ganti-kata-sandi`). Kata sandi hasil generate **wajib diganti saat login pertama**, juga setelah generate ulang dan untuk akun Admin dari seed `[Usulan]`. Statusnya disimpan sebagai kolom tambahan di tabel pengguna Better Auth.
- **Login:** staf (guru, kepala sekolah, admin) memakai email dan kata sandi. Siswa memakai **NISN** dan kata sandi. Akun siswa dihubungkan ke tabel `siswa` lewat NISN. Cara teknis agar siswa bisa login dengan NISN (bukan email) ditentukan AI Builder, tetap memakai Better Auth. `[Usulan: satu kolom isian Email atau NISN di halaman Masuk]`
- Akun Admin **pertama** dibuat lewat **seed** (skrip sekali jalan yang mengisi data awal). Setelah itu, akun Admin lain dan Kepala Sekolah dibuat oleh Admin. Email dan kata sandi awal untuk seed diambil dari pengaturan lingkungan, bukan ditulis di kode, dan kata sandinya harus memenuhi aturan kata sandi. `[Usulan, perlu konfirmasi]`
- **Wali Kelas** bukan peran akun. Statusnya ditentukan dari kolom wali kelas di tabel `kelas`.

### Matriks Hak Akses

| Peran | Hak |
| --- | --- |
| Guru | Mengelola jurnal, presensi, dan nilai untuk kelas dan mata pelajaran yang ia ampu |
| Wali Kelas | Guru, ditambah **hanya membaca** rekap lintas mata pelajaran untuk kelas perwaliannya |
| Kepala Sekolah | **Hanya membaca** semua data dan memantau kelengkapan administrasi guru |
| Admin | Mengelola data dasar, membuat akun Guru dan Siswa, serta men-generate kata sandinya. Boleh juga **melihat** jurnal, presensi, dan nilai. |
| Siswa | Hanya membaca nilai dan absensi miliknya sendiri |

## 5. Alur Data dan Routing

### 5.1 Router Context
Data bersama disediakan sekali di akar aplikasi lewat `createRootRouteWithContext`:
- **Session**: siapa yang login dan perannya.
- **queryClient**: pengelola data React Query.

Session diambil satu kali saat halaman dibuka lalu diteruskan lewat context. Jangan mengambil ulang di tiap halaman.

### 5.2 Penjagaan Halaman
- Belum login → arahkan ke halaman Masuk.
- Peran tidak berhak → tampilkan halaman tanpa akses.
- Status wajib ganti kata sandi aktif → arahkan ke halaman Ganti Kata Sandi. Halaman lain tidak bisa dibuka sampai selesai. Status ini dibawa lewat session di context.
- Menu dan tombol membaca peran dari context agar sesuai peran.

### 5.3 Status Halaman di URL
- Pencarian, urutan, nomor halaman, dan filter disimpan di URL (search params).
- Setiap halaman yang punya pencarian, filter, atau pembagian halaman memakai `validateSearch` dengan Zod.
- Nilai tidak valid diganti nilai bawaan, bukan error.

### 5.4 Alur Simpan Data
1. Pengguna mengisi form lalu menekan Simpan.
2. Data divalidasi di layar, lalu dikirim ke API dan divalidasi lagi di server dengan Zod.
3. Jika berhasil: tampil toast berhasil, data React Query yang terkait diperbarui, lalu pengguna kembali ke **halaman sebelumnya** dengan pencarian, filter, dan nomor halaman yang sama.
4. Jika gagal: tetap di form, tampil toast gagal, isian tidak dihapus.
5. Pengecualian: setelah Ganti Kata Sandi yang wajib saat login pertama, pengguna masuk ke Dashboard.

### 5.5 React Query sebagai Jembatan Data

- **Pintu tunggal data:** semua komunikasi antara layar dan API lewat TanStack React Query. *Query* dipakai untuk **membaca** data, *mutation* untuk **menyimpan, mengubah, dan menghapus** data.
- **Tanpa panggilan langsung:** komponen dan halaman tidak memanggil API sendiri. Semuanya lewat query dan mutation yang ditulis di folder `queries/` milik fitur itu.
- **Kunci query (query key):** disusun dari nama fitur, jenis data, dan parameter (termasuk pencarian, urutan, halaman, dan filter dari URL), ditulis sekali per fitur. Tujuannya agar data yang berbeda tidak saling menimpa.
- **Data awal di server (SSR):** data halaman disiapkan di server lewat queryClient dari router context, sehingga halaman langsung tampil berisi data.
- **Mutation berhasil:** (1) segarkan query yang terkait, (2) tampilkan toast berhasil, (3) kembali ke halaman sebelumnya sesuai aturan setelah Simpan.
- **Mutation gagal:** tampilkan toast gagal, tetap di form, isian tidak dihapus.
- **Status tampilan:** sedang memuat → Loading state (skeleton). Data kosong → Empty state. Saat mutation berjalan → tombol Simpan dinonaktifkan agar tidak terkirim dua kali.
- **Error akses:** jawaban server "belum login" mengarahkan ke `/masuk`. Jawaban "tidak berhak" menampilkan halaman tanpa akses.

### 5.6 Routes Pengaturan

Nilai yang bisa berbeda antar sekolah disimpan sebagai pengaturan di database, bukan ditulis tetap di kode.

| Route | Pengguna | Isi |
| --- | --- | --- |
| `/pengaturan` | Semua peran | Menu pengaturan. Hanya menampilkan menu yang boleh dibuka oleh perannya |
| `/pengaturan/akun` | Semua peran | Profil (nama, email atau NISN, peran; hanya dibaca), tombol menuju `/ganti-kata-sandi`, dan Theme toggle |
| `/pengaturan/sekolah` | Admin | Nama sekolah dan jenjang pendidikan |
| `/pengaturan/tahun-ajaran` | Admin | Tambah, ubah, hapus tahun ajaran dan semester, serta tandai satu yang **aktif** (hanya boleh satu) |
| `/pengaturan/penilaian` | Admin | Rentang nilai (terendah dan tertinggi), batas ketuntasan, dan aturan nilai remedial (menggantikan nilai awal, atau dibatasi nilai maksimal) |
| `/pengaturan/presensi` | Admin | Apakah status Sakit dihitung hadir, dan apakah status Izin dihitung hadir |
| `/pengaturan/pengguna` | Admin | Daftar akun, membuat akun (Guru, Siswa, Kepala Sekolah, Admin), generate dan generate ulang kata sandi |
| `/pengaturan/kategori-penilaian` | Guru (termasuk Wali Kelas) | Kelola kategori penilaian dan bobot persen untuk tiap kelas dan mata pelajaran yang diampu. Total bobot wajib 100 persen |

- Wali Kelas memakai menu yang sama dengan Guru. Kepala Sekolah dan Siswa hanya melihat `/pengaturan/akun`.
- Route yang bukan hak pengguna menampilkan halaman tanpa akses. Server juga memeriksa peran di setiap endpoint pengaturan.
- Pengaturan Admin disimpan di tabel `pengaturan_sekolah` (satu baris). Tahun ajaran memakai tabel `tahun_ajaran`.
- **Tidak ada nilai bawaan.** Rentang nilai, batas ketuntasan, aturan remedial, dan aturan Sakit/Izin dikosongkan sampai Admin mengisinya. Fitur yang bergantung pada pengaturan itu menampilkan empty state dengan tautan ke halaman pengaturan yang tepat.
- Fitur Guru tidak bisa dipakai sebelum ada tahun ajaran yang aktif.

## 6. Model Data

Daftar lengkap tabel dan hubungan ada di `PRD.md` bagian 6. Ringkasan prinsipnya:

- `pengampu_mapel` adalah pusat relasi (guru + kelas + mata pelajaran + tahun ajaran). Jadwal, jurnal, dan kategori penilaian merujuk ke sini.
- `siswa` dan `kelas` dipisah lewat `anggota_kelas` agar arsip nilai dan absensi tahun lalu tetap utuh saat kenaikan kelas.
- `presensi_siswa` menempel pada `jurnal_mengajar`.
- Rantai nilai: `pengampu_mapel` → `kategori_penilaian` → `asesmen` → `nilai_siswa`.
- Bobot semua `kategori_penilaian` dalam satu penugasan mengajar harus berjumlah 100 persen.
- Presensi pada tanggal yang sama diperbarui, bukan digandakan.

### Tahap Pengerjaan Tabel

| Tahap | Tabel |
| --- | --- |
| MVP | users, tahun_ajaran, kelas, mata_pelajaran, siswa, anggota_kelas, pengampu_mapel, jadwal_mengajar, jurnal_mengajar, presensi_siswa, kategori_penilaian, asesmen, nilai_siswa, pengaturan_sekolah |
| Tahap 2 | catatan_sikap |
| Tahap 3 | perangkat_ajar |

Buat hanya tabel MVP. Kolom `perangkat_ajar_id` pada jurnal dibiarkan kosong sampai Tahap 3.

## 7. Komponen UI Reusable

Dibuat lebih dulu, dipakai di semua halaman.

| Komponen | Perilaku |
| --- | --- |
| Modal | HP: dari bawah. Desktop: di tengah |
| use-confirm | Dari Modal, selalu di tengah. Ikon, warna, teks menyesuaikan kondisi (hapus, peringatan, konfirmasi biasa) |
| Toast | HP: tengah atas. Desktop: pojok kanan atas |
| Page header + header button | Judul halaman dan tombol aksi |
| Data table | Pencarian, urutan, halaman. Otomatis memakai empty state dan loading state |
| Empty state | Ikon dan pesan saat data kosong |
| Loading state | Skeleton saat memuat |
| Form fields | Kolom isian seragam dengan label dan pesan error |
| Password strength indicator | Batang kekuatan: Lemah, Sedang, Kuat, warna mengikuti tema |
| Password requirements popover | Syarat belum terpenuhi: ikon bulat kosong. Sudah terpenuhi: ikon bulat bercentang hijau |
| Theme toggle | Ganti tema terang atau gelap |

### Aturan Kata Sandi
Minimal 8 karakter, huruf besar, huruf kecil, angka, dan simbol. Aturan yang sama dipakai oleh popover, indicator, dan pemeriksaan di server (Zod).

## 8. Tema Tampilan

- Dua tema DaisyUI: terang (bawaan) dan gelap (otomatis mengikuti perangkat, bisa diganti manual).
- Warna utama biru. Status: hijau, kuning, merah, biru muda.
- Pakai file `theme.css` (dilampirkan bersama dokumen ini) apa adanya. Semua warna komponen mengambil dari warna tema, bukan ditulis langsung.

## 9. Struktur Folder

> `[Usulan. Proyek sudah ada di git, jadi sesuaikan dengan struktur yang sudah ada dan jangan memindahkan file tanpa izin. Prinsip pemisahannya yang wajib dijaga.]`

Prinsip: folder dikelompokkan menurut **fungsi** (halaman, fitur, komponen umum, server), dan fitur dikelompokkan menurut **bahasa bisnisnya** (jurnal, presensi, nilai), bukan menurut jenis file.

```
.
├── PRD.md, ARCHITECTURE.md, AGENTS.md
├── drizzle/                       Migrasi database (dibuat oleh Drizzle)
└── src/
    ├── routes/                    HALAMAN. Tipis: penjagaan akses, validateSearch, memanggil fitur
    │   ├── __root                 Akar aplikasi dan router context
    │   ├── masuk                  /masuk
    │   ├── ganti-kata-sandi       /ganti-kata-sandi
    │   ├── api/                   Pintu masuk Hono (/api/*)
    │   └── _app/                  Layout setelah login (menu dan penjagaan sesi)
    │       ├── dasbor
    │       ├── jadwal-mengajar
    │       ├── jurnal-mengajar
    │       ├── presensi
    │       ├── nilai
    │       ├── kelas-perwalian
    │       ├── data-dasar/        kelas, siswa, mata-pelajaran, penugasan-mengajar
    │       └── pengaturan/        akun, sekolah, tahun-ajaran, penilaian,
    │                              presensi, pengguna, kategori-penilaian
    │
    ├── features/                  TAMPILAN per fitur (hanya sisi layar)
    │   ├── auth/                  login, ganti kata sandi
    │   ├── dashboard/
    │   ├── master-data/           kelas, siswa, mata pelajaran, penugasan mengajar
    │   ├── schedule/
    │   ├── journal/
    │   ├── attendance/
    │   ├── assessment/            nilai, kategori penilaian
    │   ├── settings/              sekolah, tahun ajaran, penilaian, presensi
    │   ├── user-management/       daftar akun, generate kata sandi
    │   └── export/                tombol dan alur unduh PDF/Excel
    │       └── (tiap fitur berisi: components/ dan queries/; queries/ berisi query dan mutation)
    │
    ├── components/                KOMPONEN UMUM (tidak tahu apa-apa soal fitur)
    │   ├── ui/                    modal, toast, data-table, empty-state, loading-state, page-header
    │   ├── form/                  form-fields, password-strength-indicator, password-requirements-popover
    │   ├── feedback/              confirm-dialog (dipakai use-confirm)
    │   └── layout/                kerangka halaman, menu, theme-toggle
    │
    ├── hooks/                     Hook umum: use-confirm, dan sejenisnya
    ├── lib/                       Fungsi bantu: format tanggal, format persen, query client
    │
    ├── shared/                    DIPAKAI LAYAR DAN SERVER
    │   ├── schemas/               Aturan Zod per fitur (satu sumber kebenaran)
    │   ├── constants/             Daftar peran, status presensi, dan sejenisnya
    │   └── types/
    │
    ├── server/                    SISI SERVER
    │   ├── app                    Hono utama (dipasang di routes/api)
    │   ├── auth/                  Konfigurasi Better Auth, status wajib ganti kata sandi
    │   ├── middleware/            Cek login dan cek peran
    │   ├── modules/               Satu folder per fitur: handler (routes) dan service (aturan bisnis)
    │   │   ├── master-data/  schedule/  journal/  attendance/
    │   │   ├── assessment/   settings/  user-management/  export/
    │   └── db/
    │       ├── schema/            Skema Drizzle per kelompok tabel
    │       ├── seed               Akun Admin pertama
    │       └── client             Koneksi database
    │
    └── styles/                    theme.css dan CSS utama
```

### Hubungan Antar Folder

| Folder | Boleh memakai | Tidak boleh memakai |
| --- | --- | --- |
| `routes/` | `features/`, `components/`, `hooks/`, `lib/`, `shared/` | `server/` (kecuali pintu masuk Hono di `routes/api`) |
| `features/` | `components/`, `hooks/`, `lib/`, `shared/` | `server/`, `routes/`, fitur lain |
| `components/` | `hooks/`, `lib/` | `features/`, `server/` |
| `server/` | `shared/` | `features/`, `components/`, `routes/` |
| `shared/` | Tidak bergantung pada folder lain | Semua folder lain |

- Jika dua fitur butuh hal yang sama, pindahkan ke `components/`, `lib/`, atau `shared/`. Jangan saling impor antar fitur.
- Aturan bisnis (rumus persentase kehadiran, pembobotan nilai, pengecekan total bobot 100 persen) ada di `server/modules/*/service`, bukan di komponen layar.
- Pengecekan peran ada di `server/middleware`, bukan hanya di menu.

### Aturan Penamaan

- Nama variabel, fungsi, dan komponen: bahasa **Inggris**.
- Komentar kode: bahasa **Indonesia**.
- Nama routes (halaman dan API): bahasa **Indonesia**, huruf kecil, dipisah tanda hubung. Contoh: `/masuk`, `/dasbor`, `/jurnal-mengajar`, `/presensi`, `/nilai`, `/api/jurnal-mengajar`.
- Nama tabel dan kolom database: mengikuti `PRD.md` bagian 6 (Indonesia).
- Nama file dan folder kode: huruf kecil dipisah tanda hubung (kebab-case), bahasa Inggris. Pengecualian: file di `routes/` mengikuti nama route (Indonesia) dan aturan file-based routing TanStack.
- Satu komponen per file.
- Jangan membuat folder untuk fitur Tahap 2 dan 3.

## 10. Deployment

- Hosting: Vercel (free tier).
- Database: PostgreSQL di Supabase (free tier).
- Rahasia (kunci database, kunci Better Auth) disimpan sebagai pengaturan lingkungan di Vercel, **tidak** ditulis di dalam proyek.
- Batas paket gratis bisa berubah, cek halaman resmi layanan.

## 11. Ekspor Dokumen

- Ekspor PDF dan Excel (jurnal mengajar, rekap absensi, daftar nilai) dibuat langsung oleh aplikasi memakai pustaka gratis.
- `[Pustaka ekspor dipilih AI Builder, harus gratis]`

## 12. Di Luar Cakupan (jangan dibangun)

Tahap 2 dan 3 pada `PRD.md`: catatan sikap, kalender akademik, bank materi ajar, perangkat ajar (CP, ATP, Modul Ajar, Prota, Prosem), bank soal, analisis butir soal, dan supervisi digital lanjutan.

## 13. Hal yang Belum Diputuskan

- `[Siapa yang mengisi jadwal mengajar: Admin atau Guru]`
- `[Aturan pemetaan jumlah syarat kata sandi ke tingkat Lemah, Sedang, Kuat]`
