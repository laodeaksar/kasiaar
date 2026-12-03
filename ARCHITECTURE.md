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
| MVP | users, tahun_ajaran, kelas, mata_pelajaran, siswa, anggota_kelas, pengampu_mapel, jadwal_mengajar, jurnal_mengajar, presensi_siswa, kategori_penilaian, asesmen, nilai_siswa |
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

## 9. Usulan Struktur Folder

> `[Usulan, boleh disesuaikan AI Builder selama pemisahannya tetap jelas]`

```
/                     Akar proyek
├── PRD.md, ARCHITECTURE.md, AGENTS.md
├── src/
│   ├── routes/       Halaman dan penjagaan akses (TanStack Router)
│   ├── components/   Komponen reusable (bagian 7)
│   ├── features/     Pengelompokan per fitur: jurnal, presensi, nilai, data dasar, dashboard
│   ├── server/       API Hono, konfigurasi Better Auth
│   ├── db/           Skema Drizzle dan migrasi
│   ├── schemas/      Aturan Zod yang dipakai bersama layar dan server
│   └── styles/       File tema (theme.css)
```

Prinsip: aturan validasi Zod ditulis **sekali** di `schemas/` lalu dipakai di layar dan di server.

### Aturan Penamaan

- Nama variabel, fungsi, dan komponen: bahasa **Inggris**.
- Komentar kode: bahasa **Indonesia**.
- Nama routes (halaman dan API): bahasa **Indonesia**, huruf kecil, dipisah tanda hubung. Contoh: `/masuk`, `/dasbor`, `/jurnal-mengajar`, `/presensi`, `/nilai`, `/api/jurnal-mengajar`.
- Nama tabel dan kolom database: mengikuti `PRD.md` bagian 6 (Indonesia).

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

- `[Aturan nilai remedial]`
- `[Apakah Sakit dan Izin dihitung hadir]`
- `[Bobot nilai formatif dan sumatif, rentang nilai, batas ketuntasan]`
